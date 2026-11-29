---
title: AI - PT 콘티
date: 2025-07-05
tags:
  - AI/ML
  - 케이뱅크
  - LangChain
  - RAG
category:
  - 발표자료
---
저는 케이뱅크 혁신서비스개발팀 김민석입니다.
편의서비스에서 공모주 메이트, 식품물가 알림 서비스, 비상장주식 알림 서비스, 투자홈의 상장주식 해외주식을 개발하였습니다. 7월 말에는 투자캘린더 서비스 오픈, 8월말에는 etf와 더 풍부한 정보가 포함된 투자 둘러보기 서비스 등 연말까지 월별로 투자관련 서비스가 하나 하나 오픈될 예정입니다.

### 필요성

케이뱅크 투자 서비스의 차별화는 투자서비스를 제공하지만 ‘증권사’가 아니라는 점에서 출발합니다. 실시간 시세 정보보다는, **투자가 처음이거나 초보인 고객들에게 유용한 정보를 제공**하는 것이 핵심 MVP 방향이라고 판단하였습니다.
하지만 이러한 정보를 **내부 인력이 직접 가공하기에는 인건비 부담이 크고**, 지속적으로 운영하기 어려운 구조입니다.

기존의 사례
1. 식품물가 알림 서비스 리포트 

![이미지](/assets/images/Pasted%20image%2020260227091008.png)

한국농수산식품유통공사에서 현재 데이터를 받아오고 있는 구조, 위와 같은 문서를 포함하여 데이터가 다양하였지만 행 내에서 데이터를 정형화 하는 프로세스가 없었음 > 사업담당자가 계정계포털에서 수기로 해당 데이터를 입력하여 노출하는 방식 > 지속불가능

1. 공모주 메이트, 비상장주식 알림 서비스 - 금감원 공시 자료 분석

![이미지](/assets/images/Pasted%20image%2020260227091013.png)

금융감독원에서 전자공시를 가져올 수는 있지만 일일이 특정 정보를 파싱하여 유익한 정보를 가져올 수 있지만 비즈니스 개발자 한두명이 데이터를 수집, 가공 적재하고 있는 인력 구조상 가용 자원이 없다고 판단하였습니다.
제가 인턴 ~ 1년차 시절에 몇 가지 POC를 진행하였었는데 크롤링 하여 파싱하는데 많은 품이 들고 공시를 올리는 주체마다 사람이 보기에는 비슷해보이지만 파싱하는데 많은 예외케이스(회사마다 업로드한 파일의 인코딩 방식이 다름 같은 포맷의 표인데 숨겨진 태그가 있다거나)가 있기 때문에 한명의 개발자가 지속적으로 유지보수하기에는 한계가 있다고 생각해 사용하지 않고 있습니다. 현재는 다양한 데이터 원천사로부터 데이터를 받아 좀 더 유의미한 데이터를 추려낼 수 있는 방향으로 데이터 수집 파이프라인을 고도화하고 있습니다.    
하지만 외부 데이터 피드 업체에 가공을 의뢰하는 것도 **범위의 한계가 있고, 추가 비용이 지속적으로 발생**한다는 점에서 현실적인 제약이 있습니다.

따라서 여러 외부 데이터를 조합하고, AI를 활용해 **데이터를 비선형적으로 처리하고 요약해주는 자동화 프로세스**를 만든다면, **적은 인력으로도 충분히 경쟁력 있는 정보 제공 서비스를 구현할 수 있을 것**이라는 생각 아래 본 POC를 진행하게 되었습니다.


# 주요 성과 요약

1. RAG를 활용한 케이뱅크 주식 데이터 정제 및 Vectorize Pipeline POC
2. 케이뱅크 AWS 클라우드의 주식 MSA 서비스를 호출하는 langchain 활용 챗봇 개발 POC
3. 파이썬 + LLM few-shot prompting 활용 주식 데이터 수집 후 케이뱅크 메타 표준 변환, 적재 프로세스 간소화 (생산성 향상 적용사례)


# 세부 실행내역


## 주제 1) RAG를 활용한 케이뱅크 주식 데이터 수집, 정제, 벡터 및 대고객 노출 Pipeline POC


### 실제 POC 예시

케이뱅크 서비스 중 하나인 **공모주 메이트**에서, “**상세보기 페이지에 이 공모주가 실제로 어떤 사업을 영위하는지 알려주면 좋겠어요**”라는 내부 요구사항이 있었다고 가정해보겠습니다.
하지만 비상장 기업의 경우, 사업 내용에 대한 정보를 구하는 것이 쉽지 않습니다. 증권사들이 이용하는 상업 DB나 비즈니스 리포트를 활용하기 어려운 환경이고, 실제로 정형화된 형태로 제공해주는 데이터 피드업체도 거의 없습니다. 결국 대부분의 정보는 뉴스, 공시, 기업소개서 등의 **파편화된 비정형 문서**에서 기획자의 수작업으로 확인하고 요약해야 합니다.
하지만 이러한 정보는 “**공모주로 수익을 기대하는 주린이 고객**”에게 매우 매력있게 다가올 수 있습니다. 즉, 고객이 이해하기 쉬운 언어로 기업의 핵심 사업 내용을 알려주는 것만으로도 서비스에 대한 만족도와 차별화는 충분히 확보될 수 있습니다.
저는 이러한 “**유용하지만 수집부터 제공까지 많은 인적 비용이 드는 정보성 컨텐츠**”를 자동화하는 데 **RAG 기반의 AI 파이프라인**이 큰 역할을 할 수 있다고 생각합니다.
RAG(Retrieval-Augmented Generation)를 활용하면, 외부에서 수집한 다수의 문서 중 핵심적인 내용만 뽑아내고, 고객에게 적합한 형태로 재구성해 제공하는 것이 가능합니다. 이를 통해:
- 수집은 크롤러와 외부 API로 자동화하고,
- 정제는 LLM을 활용한 정규화 및 중요도 기반 필터링으로,
- 벡터화 및 저장은 임베딩 기반 벡터DB로,
- 노출은 LLM + 프롬프트 엔지니어링 기반 문답형 UI 또는 기존 케이뱅크 화면, 푸시 메세지에 녹여내어
**작은 리소스로도 충분히 고품질의 투자 정보 제공 서비스**를 만들 수 있다는 가능성을 확인할 수 있었습니다.

### 데이터 수집 파이프라인


![이미지](/assets/images/Pasted%20image%2020260227091019.png)


### 저는 케이뱅크 MSA 환경에서 실현 가능한 방식으로 데이터 수집 파이프라인을 POC 하였습니다.

1. 금융감독원 공시 데이터 원본(위의 이미지에서 1~3)

![이미지](/assets/images/Pasted%20image%2020260227091024.png)

2. 기계적 파싱 및 청킹 수행(위의 이미지에서 4~5)

![이미지](/assets/images/Pasted%20image%2020260227091027.png)

3. 청킹 된 데이터 임베딩 수행

![이미지](/assets/images/Pasted%20image%2020260227091034.png)

4. 실제 비즈니스 요건에 맞춰 응답 결과 생성

![이미지](/assets/images/Pasted%20image%2020260227091037.png)

비선형적인 처리가 가능하기 때문에 다양한 비즈니스 요건을 프롬프트에 잘 녹여내는 행위 하나만으로 유연한 처리가 가능합니다. 

### 의의

**실현 가능성**
본 POC에서 구현한 RAG 기반 파이프라인은 케이뱅크의 내부 IDC 및 MSA 아키텍처 환경을 활용하면 충분히 구현 가능한 구조입니다. 실제 운영 환경에 무리 없이 연동될 수 있도록 설계되었습니다.
**확장성**
예시는 금융감독원 전자공시시스템으로 제한했지만, 텍스트 형태로 접근 가능한 API라면 모두 본 파이프라인에 연동 가능합니다.
예를 들어, 현재 케이뱅크에서 활용 중인 **딥서치 뉴스**, **aT 농수산물 가격 정보**, **업비트 제휴 가상자산 시세**, **보난자랩 가상자산 뉴스** 등도 동일한 방식으로 통합할 수 있어, 다양한 데이터 소스에 유연하게 대응할 수 있습니다.


## 주제 2) 케이뱅크 주식 MSA 서비스를 활용한 Langchain 어플리케이션


### POC의 필요성

**기존 쿼리 방식의 한계를 넘어서는 유연성**
  - 기존 대고객 서비스에서는 화면이나 푸시를 통해 정보를 제공할 때, 주로 **사전에 정의된 쿼리 결과**를 정해진 형태로만 보여줄 수 있었습니다. 그러나 LangChain 기반 구조에서는, **질문 목적을 분석하고 그에 맞는 API를 선택해 적절히 조합하는 비선형 처리**가 가능합니다. 예를 들어 “이번 달 공모주 중에서 배당이 높은 기업은?”처럼 여러 조건이 결합된 질의를 처리할 수 있게 됩니다.
  - 유연한 서비스 호출이 가능하다면 주제 1 RAG를 **상호 보완**하는 형태로 고객에게 좀 더 완성도 높고 유용한 정보를 제공할 수 있다고 생각하였습니다. 

### POC 목표

(삼성전자)의 (상세정보, 재무비율, 최신가격)에 대해 알려줘 >> 질문을 

![이미지](/assets/images/Pasted%20image%2020260227091047.png)


### LangChain을 선택한 이유: 기존 시스템과 AI의 안전한 접점

본 POC에서는 **LangChain 기반의 플로우 컨트롤 구조**를 채택하였습니다. 그 이유는 다음과 같은 **기존 시스템과의 통합 가능성과 AI 사용의 안정성** 측면에서 더 뛰어난 장점이 있었기 때문입니다.
1. **기존 MSA 주식 시스템의 API 재활용**
  - 케이뱅크의 주식 서비스는 이미 MSA 기반으로 잘 나뉘어져 있고, 각 도메인별 API가 체계적으로 제공되고 있습니다. LangChain을 활용하면 이러한 **기존 API를 그대로 활용**하면서, 자연어 입력을 기반으로 해당 API를 적절히 조합하거나 호출하는 **비선형적인 챗봇 UX**를 구현할 수 있습니다. 이는 기존 시스템 위에 자연스럽게 AI 계층을 얹는 방식으로 개발 생산성과 안정성을 모두 확보할 수 있다고 생각합니다.
2. **투자 정보의 민감성과 정보 신뢰성 확보**
  - 투자 정보는 민감한 영역이기 때문에, **LLM의 자율적 생성 능력을 그대로 노출하는 것은 리스크가 큽니다.** LangChain은 LLM이 정보를 직접 생성하는 것이 아니라, **기존 MSA 시스템에서 제공하는 공식 API를 호출**하도록 유도하는 방식이기 때문에, **정확성과 신뢰성이 보장된 데이터만을 노출**할 수 있어 훨씬 안전한 구조입니다.
  - 이러한 구조는 예를 들어 "삼성전자 최신 주가 알려줘" 같은 질문에 대해 갑자기 "좋으니 사세요" 같은 **비정형적, 위험한 답변을 원천적으로 차단**할 수 있는 장점이 있습니다(투자자문업 라이센스가 없는 상황에서의 투자 권유). LLM은 **'어떻게 질문을 해석할 것인가'와 '어떤 API를 호출할 것인가'를 결정하는 역할**만 수행하며, 실제 응답은 내부 시스템에서 책임 있게 처리합니다.

### 결론: LangChain은 '비선형 처리기'

결과적으로 이번 POC의 핵심 목표는,
> “AI가 직접 정보를 만들어내는 것이 아니라, 기존 시스템을 어떻게 유연하고 똑똑하게 사용할지를 결정하도록 하는 것”
입니다.
제가 개발한 주식 서비스 LangChain은 기존 어플리케이션과 API를 중심에 두고, **LLM은 오직 '비선형 처리기' 역할만 수행**합니다. 즉, 질문의 의미를 해석하고, 어떤 시스템 API를 언제, 어떻게 호출할지를 판단합니다.
이를 통해 **안정성과 신뢰성, 유연성과 확장성**을 모두 확보할 수 있었습니다.

### 코드 예시


```shell
from langchain.tools import tool
from pydantic import BaseModel
from typing import Optional
import requests

def to_query_params(request: dict) -> str:
    return "&".join(f"{k}={v}" for k, v in request.items() if v is not None)

@tool
def get_listed_stock_past_financial_statements(item_code_no: str, target_financial_statement: str):
    """
    과거 재무제표를 조회한다.
    :param
        item_code_no(str) : 6자리 종목코드번호 ex)005930
        target_financial_statement(str) : SALES, OPERATING_PROFIT, NET_INCOME, ASSET, LIABILITY, EQUITY 중 하나

    """
    return requests.get(
        f"http://케이뱅크MSA엔드포인트/listed-stock-service/listed-stock/v1/{item_code_no}/financial/statement/past/{target_financial_statement}"
    ).json()
@tool
def get_rank(order_code: str, limitLength: int):
    """
    랭킹 데이터를 조회한다.
    :param
        order_code(enum) : "PRICE_CHANGE_DESCENDING", "VOLUME_DESCENDING", "VALUE_DESCENDING" 중 필수로 하나 선택
            enum에 대한 세부 설명:
                PRICE_CHANGE_DESCENDING -> 가격이 많이 하락한 순
                VOLUME_DESCENDING -> 거래량이 많은 순
                VALUE_DESCENDING -> 거래대금이 많은 순
        limitLength(int) : 최대 몇 개 보여줄지
    """
    request = {"limitLength" : limitLength}
    query_string = to_query_params(request)
    return requests.get(
        f"http://케이뱅크MSA엔드포인트/listed-stock-service/listed-stock/v2/rank/{order_code}?{query_string}"
    ).json()

```

위와 같이 프롬프트 + 기존 케이뱅크 MSA 서비스를 호출하는 방식으로 코드를 작성하였습니다.  


## 실행


```python
response = final_graph.invoke({
    "query": "삼성전자 재무비율 알려줘"
})

print(response["result"])
```

실행 흐름 TraceLog

```python
extract_stock_info :  {'query': '삼성전자 재무비율 알려줘'}
decide_after_extract : {'query': '삼성전자 재무비율 알려줘', 'stock_names': ['삼성전자']}
decide_after_extract: symbol_to_code로 이동
찾았다 삼성전자
choose_tool : {'query': '삼성전자 재무비율 알려줘', 'converted_query': '005930 재무비율 알려줘', 'stock_names': ['삼성전자']}
extract_function_parameter : name='get_listed_stock_financial_ratio' description='재무비율을 조회한다.\n:param\n    item_code_no(str) : 6자리 종목코드번호 ex)005930' args_schema=<class 'langchain_core.utils.pydantic.get_listed_stock_financial_ratio'> func=<function get_listed_stock_financial_ratio at 0x11a79bc70>
call_selected_tool : {'query': '삼성전자 재무비율 알려줘', 'converted_query': '005930 재무비율 알려줘', 'stock_names': ['삼성전자'], 'tool_name': 'get_listed_stock_financial_ratio', 'extracted_parameters': {'item_code_no': '005930'}}
call_selected_tool : name='get_listed_stock_financial_ratio' description='재무비율을 조회한다.\n:param\n    item_code_no(str) : 6자리 종목코드번호 ex)005930' args_schema=<class 'langchain_core.utils.pydantic.get_listed_stock_financial_ratio'> func=<function get_listed_stock_financial_ratio at 0x11a79bc70> {'actionBaseDate': [2025, 2, 6], 'itemCodeNo': '005930', 'bpsVal': 52002.0, 'epsVal': 2131.0, 'perVal': 25.34022, 'pbrVal': 1.038422, 'pstkDivdVal': 1444.0, 'dvdnErnnRate': 2.674074} 

```

결과(케이뱅크 MSA 서비스 응답값)

```json
{'actionBaseDate': [2025, 2, 6], 
'itemCodeNo': '005930',
 'bpsVal': 52002.0,
 'epsVal': 2131.0, 
 'perVal': 25.34022,
 'pbrVal': 1.038422,
 'pstkDivdVal': 1444.0,
 'dvdnErnnRate': 2.674074
 }
```

위 응답값을 활용하여 챗봇이 응답하는 형식의 포맷으로 만든다면 아래와 같은 메세지가 나온다고 할 수 있습니다.

![이미지](/assets/images/Pasted%20image%2020260227091100.png)


### 의의

**확장 가능성**
정확하게 작성된 프롬프트만 있다면, **어떤 서비스든 LLM이 스스로 판단하여 선택적으로 활용**할 수 있도록 확장 가능합니다.
또한 주제 1에서 다룬 RAG 시스템과 결합하면, 사용자의 질문이나 비즈니스 요청이 들어왔을 때 **다음 중 어떤 접근 방식이 최적인지를 LLM이 동적으로 결정**할 수 있습니다.
1. 자체적인 언어모델 추론 결과를 사용할 것인지
2. RAG 벡터 저장소에 질의할 것인지
3. 케이뱅크 MSA 기반 시스템의 API를 활용할 것인지
이러한 구조는 LangChain의 체계적인 플로우 설계 덕분에 구현 가능하며, **서비스 품질과 안정성을 해치지 않으면서도 새로운 기능을 유연하게 확장할 수 있는 기반**이 됩니다.
따라서 향후 **신규 혁신 서비스 개발과 차별화된 고객 경험 제공 측면에서 필수적인 아키텍처**라고 생각하였습니다.
**실현 가능성**
본 POC는 케이뱅크 내부의 기존 인프라와 시스템 구조를 충분히 고려하여 설계되었습니다. 특히 다음과 같은 이유로 **실제 서비스 적용에 있어서도 높은 실현 가능성**을 보입니다.
1. **기존 MSA 기반 주식 서비스와의 자연스러운 통합**
  - 케이뱅크 주식 시스템은 이미 마이크로서비스 아키텍처(MSA) 기반으로 구축되어 있으며, 각 도메인이 **Restful하게 잘 분리**되어 있어 API 단위의 연결이 매우 용이합니다. 따라서 LLM 기반의 LangChain 구조를 도입하더라도, **기존 서비스를 수정 없이 그대로 활용**할 수 있으며, 기능 확장 측면에서도 높은 호환성을 기대할 수 있습니다.
2. **실제 구현 가능성과 검증된 POC**
  - 이번 POC는 외부 환경에서 **OpenAI의 GPT-3.5 API를 활용해 구축**되었으며, 단순 시뮬레이션 수준이 아닌 **실제 API 연동 및 LangChain 워크플로우 설계까지 포함**되어 있습니다.
  - 행 내에서도 LLM API 접근만 허용된다면 **동일한 구조로 바로 적용이 가능**합니다.
3. **툴 콜 제약에 대한 대안 확보**
  - 행 내에서는 보안 정책상 OpenAI 기반의 LangChain 툴 콜 기능 사용이 제한될 수 있으나, 이를 고려하여 **로컬 환경에서 DeepSeek 모델을 사용한 대체 구조로도 POC를 완료**했습니다. 이는 향후 케이뱅크의 프라이빗 LLM 환경에서도 유사한 구조가 충분히 구현 가능하다는 것을 의미합니다.


### 주제 3) Python + Few-shot Prompting 활용 주식 데이터 수집 및 메타 표준 변환, 배포 프로세스 개선

위 두 주제는 사용자 경험 개선을 위한 아이디어이고 해당 슬라이드는 생산성 향상 사례라고 보시면 됩니다.
케이뱅크 투자 서비스에서는 다양한 외부 데이터 소스를 수집하여 내부 시스템에 저장해야 합니다.
이를 위해 반드시 **행 내 표준 테이블 구조에 맞게 데이터 매핑 및 변환, 배포**하는 과정이 필요합니다.

예를 들어, 현재 주식 서비스에는 약 **40여 개의 정보성 테이블이 존재**하며, 새로운 데이터가 들어올 때마다 각각의 컬럼을 **케이뱅크 표준 스키마에 맞춰 수작업으로 매핑**해주어야 합니다.
이러한 작업은 지난 2년간 전체 개발 리소스 중 최소 7**0% 이상이 소모된 핵심 반복 업무**였으며, 신규 서비스 개발 시마다 병목으로 작용하곤 했습니다.

제가 작년부터 대외에서 데이터를 수집하고 메타 표준에 맞춰 테이블에 저장한 건만 대략 50건 정도 되는 것 같습니다. 크게 세 가지 문제점이 있었습니다.
1. MSA 컨테이너상의 자바 기반 배치 어플리케이션의 느린 배포 속도
2. 대외계 - 퍼블릭망 시 fixedLength - json 매핑 처리의 병목
3. 개발자가 외부 필드를 내부 메타 필드로 매핑해줄 때 병목
1번 2번 문제같은경우는 플랫폼아키텍쳐팀과 IT서비스허브팀분들의 도움을 많이 받아 대부분 해결되었습니다. 자바 기반 배치 어플리케이션의 느린 배포 속도는 데이터 적재 배치를 파이썬 컨테이너로 바꾸면서 컴파일러 기반 > 인터프리터 기반 파일 복사배포로 바뀌면서 배포 속도를 기존 8분에서 1분으로 크게 줄일 수 있었고 fixedLength - json 매핑 처리의 병목 이슈는 연초 아키텍쳐협의회에서 단위업무에서 대외계를 EAI나 카프카를 거치지 않고 직접 호출 할 수 있는 것으로 대부분 해소되었습니다.

하지만 개발자가 직접 외부 필드 명을 내부 메타 표준으로 반복적으로 바꾸는 행위를 계속 해야 했습니다.

![이미지](/assets/images/Pasted%20image%2020260301230554.png)

금주 메타 반영 및 정기배포도 테이블 28건이 신규로 들어갔는데, 위 로직을 28건 짜야 했습니다.

이에 저는 **Few-shot Prompting 기법을 학습해 도입**함으로써, 이러한 매핑 및 변환 로직을 자동화하는 데 성공했습니다.
예를 들어, 아래와 같은 방식으로 몇 가지 예시를 프롬프트에 함께 제공하면:

```
{
    "date_time": "20250421113441",
    "total_row_count": "29",
    "data": [
        {
            "id": "b4a6da5cac8f45aa87d0f81c4865e26c",
            "entity_name": "지어드 캐피털 매니지먼트",
            "eng_entity_name": "Geode Capital Management LLC",
            "current_aum": "1292676.0",
            "previous_aum": "1238310.0",
            "aum_change": "54366.0",
            "report_date": "2024-12-31"
        },
psycopg2 upsert 

```

LLM은 다음과 같이 **정확하게 매핑된 Python 코드**를 자동으로 생성해냅니다:

```python
import psycopg2
from datetime import datetime

json_data = {
    "date_time": "20250421113441",
    "total_row_count": "29",
    "data": [
        {
            "id": "b4a6da5cac8f45aa87d0f81c4865e26c",
            "entity_name": "지어드 캐피털 매니지먼트",
            "eng_entity_name": "Geode Capital Management LLC",
            "current_aum": "1292676.0",
            "previous_aum": "1238310.0",
            "aum_change": "54366.0",
            "report_date": "2024-12-31"
        }
    ]
}

connection = psycopg2.connect(
    dbname="your_db",
    user="your_user",
    password="your_password",
    host="localhost",
    port="5432"
)

upsert_sql = """
    INSERT INTO tbl_stock_overseas_megacap_mst (
        megacap_id, megacap_name, megacap_en_name, present_aum_amount, bf_aum_amt, aum_change_amount, agency_updated_datetime
    ) VALUES (%s, %s, %s, %s, %s, %s, %s)
    ON CONFLICT (megacap_id)
    DO UPDATE SET
        megacap_name = EXCLUDED.megacap_name,
        megacap_en_name = EXCLUDED.megacap_en_name,
        present_aum_amount = EXCLUDED.present_aum_amount,
        bf_aum_amt = EXCLUDED.bf_aum_amt,
        aum_change_amount = EXCLUDED.aum_change_amount,
        agency_updated_datetime = EXCLUDED.agency_updated_datetime
"""

with connection:
    with connection.cursor() as cursor:
        for item in json_data["data"]:
            cursor.execute(upsert_sql, (
                item["id"],
                item["entity_name"],
                item["eng_entity_name"],
                int(float(item["current_aum"])),
                int(float(item["previous_aum"])),
                int(float(item["aum_change"])),
                datetime.strptime(item["report_date"], "%Y-%m-%d").date()
            ))

connection.close()
```

이러한 방식으로 **반복 작업의 공수를 획기적으로 절감**할 수 있었습니다.

![이미지](/assets/images/Pasted%20image%2020260301230601.png)


### 성과

특히, 현재 구축 중인 **‘투자 종목 둘러보기 서비스’ 및 ‘투자 캘린더 서비스’ 초기 구축 단계**에서는 약 30개의 신규 테이블을 대상으로 위 방식의 테스트를 진행했으며, **기존에 약 2주 이상 소요될 작업을 단 이틀(런타임 기준 약 8시간)** 만에 완료하고 스테이징 배포까지 마무리했습니다.
이는 단순한 자동화 수준을 넘어, **신규 투자 서비스를 빠르고 안정적으로 확장하기 위한 전략적 도구**로서 Python + LLM 기반 Few-shot Prompting이 실질적인 성과를 낸 사례입니다.

### 의의

**확장성**
기존에는 외부 데이터 필드를 케이뱅크 내부 메타 필드에 맞춰 매핑할 때, **사람이 일일이 개입해 로직을 작성해야 하는 반복적인 작업**이 필요했습니다.
하지만 이번 POC를 통해, **프롬프트에 테이블 정보와 원본 데이터를 입력하기만 하면 변환 로직이 자동으로 생성**되도록 함으로써, 이러한 수작업 공수를 획기적으로 줄일 수 있었습니다.
특히 제 업무 특성상 이러한 데이터 표준화 및 매핑 작업은 앞으로도 계속 반복될 가능성이 높기 때문에, 이번 방식은 **단순한 자동화 이상의 구조적 개선**이라고 판단하고 있으며, **계속해서 활용 및 고도화할 예정**입니다.
**향후 보완 방향**
이번 POC는 DDL과 코멘트 기반의 테이블 정의서를 바탕으로 로컬 환경에서 직접 메타 정보를 구성하여 작업을 수행했습니다. 하지만, 만약 **정식 메타 시스템에서 용어 사전을 API 형태로 제공**받을 수 있다면,
- 변환 정확도 향상
- 속도 개선
- 사내 메타 용어와의 일관성 유지
등의 측면에서 **훨씬 더 높은 품질의 결과를 기대할 수 있을 것**입니다.
행내 용어 사전과 연동하는 사례는 실제로 AWS 서밋 등에서 소개된 사례에서도 확인된 바 있으며, 메타 용어에 대한 정보가 **명확하고 체계적으로 관리될수록 LLM 기반 자동화의 정확성과 효율성이 함께 향상**된다는 점에서, 향후 LLM과 **메타 사전 API 연동은 꼭 고려해볼 가치가 있는 보완점**이라고 생각합니다.
