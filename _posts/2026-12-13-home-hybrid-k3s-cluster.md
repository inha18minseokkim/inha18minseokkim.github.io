---
title: 맥미니랑 갤럭시로 하이브리드 k3s 클러스터 구성하기
date: 2026-12-13
tags:
  - 인프라
  - 쿠버네티스
  - k3s
  - ArgoCD
  - Keycloak
  - 삽질
category:
  - 기술
---

[갤럭시 S10+에 리눅스 깔아서 쿠버네티스 노드로 만든 글]({% post_url 2026-12-12-galaxy-s10-k3s-node %})에 이어서, 맥미니에 올라간 k3s에 갤럭시 노드를 추가하는 작업에 관한 이야기이다. 
인텔 맥미니(amd64)랑 갤럭시(arm64)를 한 클러스터로 묶고, 그 위에 집에서 돌리는 앱이랑 Argo CD, 모니터링, 로그인까지 올린 과정을 정리해둠.

폰에 리눅스 올리는 삽질은 저 글에 이어서 작업하는 것이다. 이번에도 작업은 클로드랑 같이 했다.

## 구성도

![맥미니와 갤럭시 S10+로 구성한 홈 k3s 클러스터 구성도](/assets/images/home-hybrid-k3s-cluster.svg)

| 장비 | 역할 |
|---|---|
| 맥북 | 조작만 함. kubectl, terraform, git push |
| 맥미니 (인텔, 램 32GB) | k3s server VM, GitLab, PostgreSQL, nginx |
| 갤럭시 S10+ | k3s agent. web 파드 하나 |

맥북은 들고 다니면서 네트워크가 바뀌니까 노드로 안 넣었다. 맥미니랑 폰은 공유기에서 IP를 고정해둠.

## Docker Desktop 쿠버네티스는 못쓴다

원래는 맥미니 Docker Desktop에 들어있는 쿠버네티스를 쓰고 있었다. 혼자 놀 때는 편한데 폰을 워커 노드로 붙이려면 못쓴다. 노드가 Docker Desktop 안에 갇혀 있어서 공유기에 물린 다른 기기가 노드로 들어올 자리가 없음.

그래서 k3s로 갈아타기로 했는데 k3s는 리눅스에서만 돈다. 맥미니는 macOS를 그대로 쓰고 있으니 **Lima로 우분투 VM을 하나 띄우고 그 안에 k3s server를 설치**했다.

```
VM: Ubuntu 24.04, vCPU 3, 메모리 12GB, 디스크 50GB
k3s server v1.37.3 (amd64)  ←  맥미니 VM
k3s agent  v1.36.2 (arm64)  ←  갤럭시 S10+
```

자리를 만들려고 Docker Desktop 메모리를 31GB에서 10GB로 줄이고 빌드 캐시를 비웠더니 디스크 여유가 25GB에서 97GB가 됐다. 캐시가 그렇게 쌓여있는줄은 몰랐네..

GitLab이랑 PostgreSQL은 원래 있던 자리(Docker, Homebrew)에 그대로 뒀다. 데이터 들어있는걸 굳이 옮기다가 날려먹을 이유가 없음.

### VM도 공유기에서 IP를 받아야 한다

폰이 k3s server에 붙으려면 VM이 맥미니 안에 숨어있으면 안되고, 공유기 입장에서 별도 기기처럼 보여야 한다. Lima에서는 `socket_vmnet`으로 bridged 네트워크를 잡아주면 된다고 해서 그렇게 했다.

맥미니가 Wi-Fi라서 이게 안될수도 있다고 했는데 해보니 그냥 됐다. 유선 안 깔아도 됨(유선 작업할려면 단자함 열고 작업해야하는데 밥솥이랑 전자레인지 들어내기 힘들어서 당분간 와이파이로 할 예정..).

### Traefik은 끄고 설치

k3s는 기본으로 Traefik을 깔아주는데 80, 443을 먹는다. 나는 Argo CD 서비스가 그 포트를 쓰고 있고, 입구는 맥미니에 있던 nginx가 맡고 있어서 끄고 설치했다.

```bash
curl -sfL https://get.k3s.io | sh -s - server --disable=traefik
```

## 나머지는 terraform apply

Argo CD, Argo Workflows, Grafana 같은건 예전에 테라폼으로 짜둔게 있어서 새 클러스터에 그대로 적용했다. 클러스터를 통째로 갈아타는데 이 부분은 거의 공짜로 넘어왔음. 테라폼으로 안 해놨으면 하루에 못 끝냈을듯.

앱 배포는 GitOps로 돈다.

```
git push (GitLab main)
  ↓
GitLab CI: amd64 + arm64 이미지 빌드 → 레지스트리
  ↓
매니페스트 레포의 이미지 태그 변경
  ↓
Argo CD가 감지해서 k3s에 배포
```

## curl은 되는데 nginx는 502

다 띄우고 접속하니 nginx가 502를 뱉는다. 근데 맥미니에 ssh로 들어가서 VM IP로 `curl`을 날리면 멀쩡하게 응답이 온다;

macOS 15부터 들어간 **로컬 네트워크 보호**가 범인이었다. launchd로 뜬 nginx가 같은 네트워크의 다른 IP(VM)로 나가는걸 macOS가 막고 있었고, ssh에서 실행한 curl은 안 막혀서 더 헷갈렸음.

Lima가 VM 포트를 맥미니의 `127.0.0.1`로 포워딩해주기 때문에 nginx가 그쪽을 보게 바꿔서 해결.

```nginx
# VM IP로 직접 보내면 macOS가 막는다
upstream k3s_web { server 127.0.0.1:30081; }
```

## amd64랑 arm64를 섞어 쓰려면

### 이미지를 두 벌로

맥미니에서 빌드한 amd64 이미지는 폰에서 안 돈다. CI에서 `docker buildx`로 두 아키텍처를 같이 빌드하도록 바꿨다. 이러면 태그 하나에 두 벌이 들어가고 각 노드가 자기한테 맞는걸 알아서 받아간다.

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t <레지스트리>/web:<태그> --push .
```

### 폰에는 허락받은 파드만

노드가 추가되면 스케줄러는 파드를 아무데나 보낸다. 모니터링 같은 무거운게 폰으로 가면 곤란하니 폰에 taint를 걸고, web에만 toleration을 달았다.

### web은 노드마다 하나씩

web 2개가 전부 맥미니에 뜨면 폰을 붙인 의미가 없다. `podAntiAffinity`로 같은 노드에 두 개가 못 뜨게 했다.

```yaml
spec:
  replicas: 2
  strategy:
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 1
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchLabels:
                  app: web
              topologyKey: kubernetes.io/hostname
      tolerations:
        - key: arch
          value: arm64
          effect: NoSchedule
```

여기서 `maxSurge: 0`을 빼먹으면 배포가 멈춘다. 보통은 새 파드를 하나 더 띄운 다음에 옛날 파드를 내리는데, 노드가 2개고 노드마다 이미 web이 하나씩 있으니 **새 파드가 들어갈 자리가 없음.** 하나 내리고 하나 띄우는 순서로 바꿔줘야 된다.

API랑 배치는 맥미니에만 둔다. DB가 맥미니에 있는데 굳이 폰에서 Wi-Fi 타고 왔다갔다 할 필요가..

## 밖에서 접속하기

공유기 포트포워딩으로 80, 443만 열고 맥미니 nginx가 받는다. 앱은 DDNS 주소로 들어오고 Argo CD, Argo Workflows, Grafana 같은 관리 화면은 HTTPS로 분리했다.

### 관리 화면은 Keycloak 뒤로

포트포워딩 하기 전에 보니 Argo Workflows가 로그인 없이 열리는 상태였다. 작업을 만들 권한까지 있어서 이대로 밖에 열었으면 아무나 내 클러스터에서 아무거나 돌릴 수 있었음ㄷㄷ 화면마다 막느니 그냥 **Keycloak** 깔아서 세 개 다 OIDC 로그인으로 통일했다.

### DDNS 주소로는 인증서를 못 받는다

로그인을 붙였으니 HTTPS가 필요하다. 공유기에서 주는 무료 DDNS 주소로 Let's Encrypt 인증서를 받으려고 했는데 거절당했다. `iptime.org`는 CAA 레코드로 ipTIME 자기네 계정만 인증서를 발급받을 수 있게 막아놨다고 한다.

도메인을 사야되나 했는데 Let's Encrypt가 **IP 주소로도 인증서를 발급해준다.** 이런게 되는줄 처음 알았다..

```bash
certbot certonly --webroot -w <webroot> \
  --ip-address <공인 IP> --preferred-profile shortlived
```

대신 유효기간이 6일 정도라 자동 갱신이 필수다. 맥미니에서 12시간마다 갱신을 시도하게 해뒀다. 그리고 집 인터넷이라 공인 IP가 바뀌면 인증서랑 로그인 주소를 다 바꿔줘야 된다. ~~그냥 도메인을 사는게 맞을지도~~

## 하루 지난 상태

| 노드 | 상태 | CPU | 메모리 |
|---|---|---|---|
| macmini (amd64) | Ready | 4% | 3.3GB (28%) |
| s10-node (arm64) | Ready | 1% | 249MB (3%) |

폰은 밤새 안 죽고 붙어있었다. 메모리를 3%밖에 안 쓰고 있어서 web 하나 돌리기엔 남아도 한참 남는다.

물론 이중화라고 하기엔 민망하다. 폰이 꺼지면 맥미니의 web이 받아주지만, 맥미니가 꺼지면 DB고 nginx고 k3s server고 다 같이 죽는다. 폰 하나 더 붙인다고 해결되는게 아니라 맥미니가 하나 더 있어야..
