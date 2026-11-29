---
title: "공모주 메이트 2차 리팩토링"
date: 2026-02-12
tags:
  - 주식서비스
  - 개발
  - DB
category:
  - 재테크
---
공모주 서비스 관련 개발 및 쿼리 최적화 정리.
### 쿼리 리팩토링



```sql
				SELECT   
                a.baseDt /*기준일자*/
            , a.itemCodeNo /*종목코드번호*/
            , CASE WHEN a.demandForecastStartFlag = '3' THEN 'Y' ELSE 'N' END AS demandForecastStartFlag /*수요예측시작여부*/
            , CASE WHEN a.subscriptionStartFlag = '1' THEN 'Y' ELSE 'N' END AS subscriptionStartFlag /*청약시작여부*/
            , CASE WHEN a.stockListingFlag = '2' THEN 'Y' ELSE 'N' END AS stockListingFlag /*주식상장여부*/
            , a.intlSecuritiesIdentNo /*국제증권식별번호*/
            , a.stockKrName /*주식한글명*/
            , a.stockMarketTypeCode /*주식시장구분코드*/
            , a.inputStatusValue /*입력상태값*/
            , a.inputStatusChangeDate /*입력상태변경일자*/
            , a.demandForecastStartDate /*수요예측시작일자*/
            , a.demandForecastEndDate /*수요예측종료일자*/
            , a.subscriptionStartDate /*청약시작일자*/
            , a.subscriptionClosingDate /*청약마감일자*/
            , a.paymentDate /*납입일자*/
            , a.refundDate /*환불일자*/
            , a.stockListingDate /*주식상장일자*/
            , a.lowerPlannedOfferingAmount /*하단예정공모금액*/
            , a.upperPlannedOfferingAmount /*상단예정공모금액*/
            , a.confirmedOfferingAmount /*확정공모금액*/
            , a.offeringStockCount /*공모주식건수*/
            , a.subscriptionCompetitionRatio /*청약경쟁율*/
            , a.leadUnderwriterCompanyName /*대표주관회사명*/
            , a.jointUnderwriterCompanyName /*공동주관회사명*/
            , a.acquirerCompanyName /*인수회사명*/
            , a.regulatorReceiptNo /*금감원접수번호*/
            , a.stockFaceAmount /*주식액면금액*/
            , a.issuedCommonStockCount /*기발행일반주식건수*/
            , a.issuedPreferredStockCount /*기발행우선주식건수*/
            , a.registrarTransferProxyAgencyName /*명의개서대행기관명*/
            , a.demandForecastCompetitionRatio /*수요예측경쟁율*/
            , a.mandatoryLockupApplyRate /*의무확약신청비율*/
            , a.subscriptionMaxDate /*청약최대일자*/
        FROM ( SELECT  row_number over as rownum, a.* 
                FROM (
                        /* #### Original SQL [[ ################# */
                        SELECT  A.baseDt /*기준일자*/
                            , A.ITEM_CODE_NO           AS itemCodeNo /*종목코드번호*/
                            , A.demandForecastStartFlag        AS demandForecastStartFlag /*수요예측시작여부*/
                            , A.subscriptionStartFlag           AS subscriptionStartFlag /*청약시작여부*/
                            , A.stockListingFlag            AS stockListingFlag /*주식상장여부*/
                            , A.INTL_SECURITIES_IDENT_NO  AS intlSecuritiesIdentNo /*국제증권식별번호*/
                            , A.STOCK_KR_NAME           AS stockKrName /*주식한글명*/
                            , A.STOCK_MARKET_TYPE_CODE       AS stockMarketTypeCode /*주식시장구분코드*/
                            , A.INPUT_STATUS_VALUE           AS inputStatusValue /*입력상태값*/
                            , A.INPUT_STATUS_CHANGE_DATE       AS inputStatusChangeDate /*입력상태변경일자*/
                            , A.DEMAND_FORECAST_START_DATE     AS demandForecastStartDate /*수요예측시작일자*/
                            , A.DEMAND_FORECAST_END_DATE       AS demandForecastEndDate /*수요예측종료일자*/
                            , A.SUBSCRIPTION_START_DATE         AS subscriptionStartDate /*청약시작일자*/
                            , A.SUBSCRIPTION_CLOSING_DATE          AS subscriptionClosingDate /*청약마감일자*/
                            , A.PAYMENT_DATE                AS paymentDate /*납입일자*/
                            , A.REFUND_DATE               AS refundDate /*환불일자*/
                            , A.STOCK_LISTING_DATE          AS stockListingDate /*주식상장일자*/
                            , A.LOWER_PLANNED_OFFERING_AMOUNT    AS lowerPlannedOfferingAmount /*하단예정공모금액*/
                            , A.UPPER_PLANNED_OFFERING_AMOUNT    AS upperPlannedOfferingAmount /*상단예정공모금액*/
                            , A.CONFIRMED_OFFERING_AMOUNT         AS confirmedOfferingAmount /*확정공모금액*/
                            , A.OFFERING_STOCK_COUNT         AS offeringStockCount /*공모주식건수*/
                            , A.SUBSCRIPTION_COMPETITION_RATIO          AS subscriptionCompetitionRatio /*청약경쟁율*/
                            , A.LEAD_UNDERWRITER_COMPANY_NAME      AS leadUnderwriterCompanyName /*대표주관회사명*/
                            , A.JOINT_UNDERWRITER_COMPANY_NAME     AS jointUnderwriterCompanyName /*공동주관회사명*/
                            , A.ACQUIRER_COMPANY_NAME           AS acquirerCompanyName /*인수회사명*/
                            , A.REGULATOR_RECEIPT_NO          AS regulatorReceiptNo /*금감원접수번호*/
                            , A.STOCK_FACE_AMOUNT         AS stockFaceAmount /*주식액면금액*/
                            , A.ISSUED_COMMON_STOCK_COUNT    AS issuedCommonStockCount /*기발행일반주식건수*/
                            , A.ISSUED_PREFERRED_STOCK_COUNT    AS issuedPreferredStockCount /*기발행우선주식건수*/
                            , A.REGISTRAR_TRANSFER_PROXY_AGENCY_NAME AS registrarTransferProxyAgencyName /*명의개서대행기관명*/
                            , A.DEMAND_FORECAST_COMPETITION_RATIO      AS demandForecastCompetitionRatio /*수요예측경쟁율*/
                            , A.MANDATORY_LOCKUP_APPLY_RATE  AS mandatoryLockupApplyRate /*의무확약신청비율*/
                            ,(SELECT MAX(SCA.MAX_DT) 
                                FROM (SELECT  MAX(DEMAND_FORECAST_START_DATE) AS MAX_DT
                                        FROM  TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG 
                                        WHERE  DEMAND_FORECAST_START_DATE > TO_CHAR(NOW,'YYYYMMDD')
                                        AND  INPUT_STATUS_VALUE  <> 'D'
                                        UNION  ALL
                                        SELECT  MAX(SUBSCRIPTION_START_DATE)  AS MAX_DT
                                        FROM  TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG 
                                        WHERE  SUBSCRIPTION_START_DATE > TO_CHAR(NOW,'YYYYMMDD')
                                        AND  INPUT_STATUS_VALUE  <> 'D'
                                        UNION  ALL
                                        SELECT  MAX(STOCK_LISTING_DATE)  AS MAX_DT
                                        FROM  TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG 
                                        WHERE  STOCK_LISTING_DATE > TO_CHAR(NOW,'YYYYMMDD')
                                        AND  INPUT_STATUS_VALUE <> 'D' ) SCA) AS subscriptionMaxDate
                        FROM (SELECT  A.BASE_DT AS baseDt
                                    ,(CASE WHEN A.BASE_DT = B.DEMAND_FORECAST_START_DATE THEN '3'
                                            ELSE 'N'
                                            END ) AS demandForecastStartFlag
                                    , 'N'     AS subscriptionStartFlag
                                    , 'N'     AS stockListingFlag
                                    , B.*
                                FROM (SELECT  TO_CHAR(A.DATE, 'YYYYMMDD') AS BASE_DT
                                        FROM (( WITH date_series AS (
                                                SELECT DATE(GENERATE_SERIES(TO_DATE(#{inquiryStartDate}, 'YYYYMMDD'),TO_DATE(#{inquiryEndDate}, 'YYYYMMDD'), '1 days')))
                                                SELECT  DATE 
                                                FROM  date_series )) A) A
                                    , TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG B
                                WHERE  A.BASE_DT = B.DEMAND_FORECAST_START_DATE
                                UNION ALL
                                SELECT  A.BASE_DT AS baseDt
                                    , 'N'   AS demandForecastStartFlag
                                    ,(CASE WHEN A.BASE_DT = B.SUBSCRIPTION_START_DATE THEN '1'
                                            ELSE 'N'
                                            END ) AS subscriptionStartFlag
                                    , 'N'     AS stockListingFlag
                                    , B.*
                                FROM (SELECT  TO_CHAR(A.DATE, 'YYYYMMDD') AS BASE_DT
                                        FROM (( WITH date_series AS (
                                                SELECT DATE(GENERATE_SERIES(TO_DATE(#{inquiryStartDate}, 'YYYYMMDD'),TO_DATE(#{inquiryEndDate}, 'YYYYMMDD'), '1 days')))
                                                SELECT  DATE 
                                                FROM  date_series )) A) A
                                    , TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG B
                                WHERE  A.BASE_DT = B.SUBSCRIPTION_START_DATE
                                UNION ALL
                                SELECT  A.BASE_DT AS baseDt
                                    , 'N'     AS demandForecastStartFlag
                                    , 'N'     AS subscriptionStartFlag
                                    ,( CASE WHEN A.BASE_DT = B.STOCK_LISTING_DATE THEN '2'
                                            ELSE 'N'
                                            END ) AS stockListingFlag
                                    , B.*
                                FROM (SELECT  TO_CHAR(A.DATE, 'YYYYMMDD') AS BASE_DT
                                        FROM (( WITH date_series AS (
                                                SELECT DATE(GENERATE_SERIES(TO_DATE(#{inquiryStartDate}, 'YYYYMMDD'),TO_DATE(#{inquiryEndDate}, 'YYYYMMDD'), '1 days')))
                                                SELECT  DATE 
                                                FROM  date_series )) A) A
                                    , TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG B
                                WHERE  A.BASE_DT = B.STOCK_LISTING_DATE ) A
                        ORDER BY baseDt ASC, subscriptionStartFlag ASC, stockListingFlag ASC, demandForecastStartFlag ASC, demandForecastCompetitionRatio DESC, stockKrName ASC, itemCodeNo ASC
                        /* #### Original SQL ]] ################# */) a
            WHERE (
                (
                baseDt = #{baseDtNextKey}
                AND subscriptionStartFlag =
                    CASE WHEN #{subscriptionStartFlagNextKey} = 'Y' THEN '1'
                    WHEN #{subscriptionStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                AND stockListingFlag =
                    CASE WHEN #{stockListingFlagNextKey} = 'Y' THEN '2'
                    WHEN #{stockListingFlagNextKey} = 'N' THEN 'N' ELSE '' END
                AND demandForecastStartFlag =
                    CASE WHEN #{demandForecastStartFlagNextKey} = 'Y' THEN '3'
                    WHEN #{demandForecastStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                AND demandForecastCompetitionRatio = #{demandForecastCompetitionRatioNextKey}
                AND stockKrName > #{stockKrNameNextKey}
                )
                OR (
                    baseDt = #{baseDtNextKey}
                    AND subscriptionStartFlag =
                        CASE WHEN #{subscriptionStartFlagNextKey} = 'Y' THEN '1'
                        WHEN #{subscriptionStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                    AND stockListingFlag =
                        CASE WHEN #{stockListingFlagNextKey} = 'Y' THEN '2'
                        WHEN #{stockListingFlagNextKey} = 'N' THEN 'N' ELSE '' END
                    AND demandForecastStartFlag =
                        CASE WHEN #{demandForecastStartFlagNextKey} = 'Y' THEN '3'
                        WHEN #{demandForecastStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                    AND demandForecastCompetitionRatio < #{demandForecastCompetitionRatioNextKey}
                )
                OR (
                    baseDt = #{baseDtNextKey}
                    AND subscriptionStartFlag =
                        CASE WHEN #{subscriptionStartFlagNextKey} = 'Y' THEN '1'
                        WHEN #{subscriptionStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                    AND stockListingFlag = CASE
                        WHEN #{stockListingFlagNextKey} = 'Y' THEN '2'
                        WHEN #{stockListingFlagNextKey} = 'N' THEN 'N' ELSE '' END
                    AND demandForecastStartFlag > CASE
                        WHEN #{demandForecastStartFlagNextKey} = 'Y' THEN '3'
                        WHEN #{demandForecastStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                )
                OR (
                    baseDt = #{baseDtNextKey}
                    AND subscriptionStartFlag = CASE
                        WHEN #{subscriptionStartFlagNextKey} = 'Y' THEN '1'
                        WHEN #{subscriptionStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                    AND stockListingFlag > CASE
                        WHEN #{stockListingFlagNextKey} = 'Y' THEN '2'
                        WHEN #{stockListingFlagNextKey} = 'N' THEN 'N' ELSE '' END
                )
                OR ( baseDt = #{baseDtNextKey}
                    AND subscriptionStartFlag > CASE
                        WHEN #{subscriptionStartFlagNextKey} = 'Y' THEN '1'
                        WHEN #{subscriptionStartFlagNextKey} = 'N' THEN 'N' ELSE '' END
                )
                OR ( baseDt > #{baseDtNextKey} )
                )
            ) a
        WHERE a.rownum <= (#{pageCount} + 1) 
```


요약: 프론트에서 뿌려줘야 할 내용을 SQL로 한 방에 준다

크게 세 파트로 나뉘는 것 같음
1. 단순 데이터 조회 부분(엔티티의 고유 값)
2. 각 일자마다 해당하는 종목
  - 그러니깐 inquiryStartDate ~ inquiryEndDate 사이에 
  1. 수요예측시작일인 종목
  2. 청약시작일인 종목
  3. 상장일인 종목
  - 을 중복해서 리스트로 줘야한다 이런식으로

```sql
{
            "baseDate": "20260220",
            "itemCodeNumber": "279570",
            "bookbuildingStarted": "N",
            "subscriptionStarted": "Y",
            "listed": "N",
            "isin": "KR7279570006",
            "stockKoreanName": "케이뱅크",
            "stockMarketCode": "1",
            "status": "U",
            "lastChangedAt": "20260203",
            "bookbuildingStartDate": "20260204",
            "bookbuildingEndDate": "20260210",
            "subscriptionStartDate": "20260220",
            "subscriptionEndDate": "20260223",
            "paymentDate": "20260225",
            "refundDate": "20260225",
            "listedDate": "20260305",
            "bottomOfThePriceRange": "8300.00",
            "topOfThePriceRange": "9500.00",
            "finalOfferingPrice": "0.00",
            "sharesOutstanding": "60000000.00",
            "oversubscriptionRate": "0.00",
            "leadUnderwriter": "NH투자,삼성증권",
            "jointBookrunner": "",
            "underwritingSyndicateMembers": "신한투자증권",
            "dartReportNumber": "20260129000644",
            "parValue": "5000.00",
            "commonSharesListed": "375695151",
            "preferredSharesListed": "0",
            "transferAgentName": "한국예탁결제원",
            "bookbuildingSubscriptionRatio": "0.00",
            "lockupRate": "0.00",
            "subscriptionMaxDate": "20260317"
        }
```

3. 달력 조회 시 스캔 범위의 끝
  - "subscriptionMaxDate": "20260317" 이렇게 줌
  - 위 쿼리에서 스칼라 값으로 모든 로우에 들어가있음

```sql
SELECT  MAX(DEMAND_FORECAST_START_DATE) AS MAX_DT
FROM  TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG
WHERE  DEMAND_FORECAST_START_DATE > TO_CHAR(NOW,'YYYYMMDD')
AND  INPUT_STATUS_VALUE  <> 'D'
UNION  ALL
SELECT  MAX(SUBSCRIPTION_START_DATE)  AS MAX_DT
FROM  TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG
WHERE  SUBSCRIPTION_START_DATE > TO_CHAR(NOW,'YYYYMMDD')
AND  INPUT_STATUS_VALUE  <> 'D'
UNION  ALL
SELECT  MAX(STOCK_LISTING_DATE)  AS MAX_DT
FROM  TBL_STOCK_OFFERING_SUBSCRIPTION_INFO_LOG
WHERE  STOCK_LISTING_DATE > TO_CHAR(NOW,'YYYYMMDD')
AND  INPUT_STATUS_VALUE <> 'D'
```


그러므로 나는 특정 기간동안 어떤 이벤트(수요예측시작일,청약시작일,상장일) 에 해당하는 종목들을 리스트로 N번 BFF에서 찔러서 조합해서 해당 전문을 내보내는 식으로 쿼리를 풀 예정이고
3번 스칼라 값은 조회조건이 변해도 변하지 않기 때문에 별도의 캐시로 적재할 예정


### V2 api 명세


기존에 있던 api로 2번은 대체 가능할 것 같고
- /ipo-service/offering-schedules/{ipoStatus}/latest
  - 진짜 마음에 들지 않지만 이것도 하나 만들어
