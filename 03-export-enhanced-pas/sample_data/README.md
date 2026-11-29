# Sample data & data dictionary

이 폴더의 모든 CSV는 실제 데이터의 열 구조와 Notebook 입력 형식을 참고하여 만든 **합성 샘플**입니다. Stock_A/B/C는 가상 종목이며 날짜와 값은 예시입니다. DataGuide 원천 수치나 실제 종목별 기록은 포함하지 않습니다. 데이터 수와 관측 기간이 전략 요구 조건보다 작아 백테스트 재현에는 사용할 수 없습니다.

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
