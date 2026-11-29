# Sample data & data dictionary

이 폴더의 모든 CSV는 실제 데이터의 열 구조와 Notebook 입력 형식을 참고하여 만든 **합성 샘플**입니다. Stock_A/B/C는 가상 종목이며 날짜와 값은 예시입니다. DataGuide 원천 수치나 실제 종목별 기록은 포함하지 않습니다. 데이터 수와 관측 기간이 전략 요구 조건보다 작아 백테스트 재현에는 사용할 수 없습니다.

| 파일 | 데이터 설명 |
| --- | --- |
| [kospi.csv](kospi.csv) | 일별 주가 |
| [kospi_EPS_FY2.csv](kospi_EPS_FY2.csv) | 월별 EPS Revision (%) |
| [surprise.csv](surprise.csv) | 실적 서프라이즈 (%) |
| [kospi_stock.csv](kospi_stock.csv) | 시가총액 — 코드가 요구하는 입력 구조 예시 |
| [trading_value_60_0906.csv](trading_value_60_0906.csv) | 60거래일 평균 거래대금 |
| [kospi_200.csv](kospi_200.csv) | KOSPI200 지수 |
| [factor_model_index.csv](factor_model_index.csv) | 시장·요인 지수 및 연율 Rf(%) |

## 공통 구조

- 첫 열은 관측 날짜이며 나머지 열은 종목 또는 지수·요인·품목 변수입니다.
- 숫자형 데이터의 빈 셀은 결측을 나타내며, 지수 구성 여부는 Y/N으로 표현합니다.
- 원천 데이터는 이용 권한을 갖추어 별도로 준비해야 합니다. 샘플의 값은 공개 성과 계산에 사용하지 않았습니다.
- 시가총액 파일은 제공된 ZIP에 없으므로 Notebook이 요구하는 구조를 기준으로 예시를 구성했습니다.
