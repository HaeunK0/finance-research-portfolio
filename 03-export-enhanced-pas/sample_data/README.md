# Sample data & data dictionary

백테스트에는 DataGuide에서 추출한 금융시장 및 산업분류 데이터와 한국무역협회(K-stat)에서 수집한 수출 데이터를 활용하였습니다. 각 데이터를 전처리한 후 CSV 형식으로 변환하였으며, 산업분류와 관측 시점을 기준으로 결합하여 분석에 사용하였습니다.

이 폴더의 CSV 파일은 실제 백테스트에 사용된 데이터의 구조를 바탕으로 제작한 샘플입니다. Stock_A, Stock_B, Stock_C는 가상의 종목이며, 날짜와 데이터 값 역시 예시로 구성하였습니다.

| 파일 | 데이터 설명 |
| --- | --- |
| [adj_close_0906.csv](adj_close_0906.csv) | 일별 수정주가 (원) |
| [adj_close_dividend_0906.csv](adj_close_dividend_0906.csv) | 일별 배당반영 수정주가 (원) |
| [mkt_cap_0906.csv](mkt_cap_0906.csv) | 월별 시가총액 (원천 자료의 단위 확인 후 사용) |
| [20일평균거래대금.csv](20%EC%9D%BC%ED%8F%89%EA%B7%A0%EA%B1%B0%EB%9E%98%EB%8C%80%EA%B8%88.csv) | 일별 ADV20 (원) |
| [Factor_0917.csv](Factor_0917.csv) | 일별 시장·요인 지수 및 연율 Rf(%) |
| [Industry27.csv](Industry27.csv) | 월별 기업 산업분류 |
| [export_monthly.csv](export_monthly.csv) | 품목별 월간 수출액 및 YoY |

## 공통 구조

- 첫 열은 관측 날짜이며 나머지 열은 종목 또는 지수·요인·품목 변수입니다.
- 숫자형 데이터의 빈 셀은 결측을 나타내며, 지수 구성 여부는 Y/N으로 표현합니다.
- 원천 데이터는 이용 권한을 갖추어 별도로 준비해야 합니다. 샘플의 값은 공개 성과 계산에 사용하지 않았습니다.
