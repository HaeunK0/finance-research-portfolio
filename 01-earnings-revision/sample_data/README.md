# Sample data & data dictionary

백테스트에는 DataGuide에서 추출한 Excel 파일을 직접 전처리한 후 CSV 형식으로 변환하여 사용하였습니다.

이 폴더의 CSV 파일은 실제 백테스트에 사용된 데이터의 구조를 바탕으로 제작한 샘플입니다. Stock_A, Stock_B, Stock_C는 가상의 종목이며, 날짜와 데이터 값 역시 예시로 구성하였습니다.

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
