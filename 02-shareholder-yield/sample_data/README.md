# Sample data & data dictionary

이 폴더의 모든 CSV는 실제 데이터의 열 구조와 Notebook 입력 형식을 참고하여 만든 **합성 샘플**입니다. Stock_A/B/C는 가상 종목이며 날짜와 값은 예시입니다. DataGuide 원천 수치나 실제 종목별 기록은 포함하지 않습니다. 데이터 수와 관측 기간이 전략 요구 조건보다 작아 백테스트 재현에는 사용할 수 없습니다.

| 파일 | 데이터 설명 |
| --- | --- |
| [KOSPIKOSDAQ_수정주가.csv](KOSPIKOSDAQ_%EC%88%98%EC%A0%95%EC%A3%BC%EA%B0%80.csv) | 월별 수정주가 (원) |
| [수정주가_현금배당.csv](%EC%88%98%EC%A0%95%EC%A3%BC%EA%B0%80_%ED%98%84%EA%B8%88%EB%B0%B0%EB%8B%B9.csv) | 월별 배당반영 수정주가 (원) |
| [시가총액_금융포함.csv](%EC%8B%9C%EA%B0%80%EC%B4%9D%EC%95%A1_%EA%B8%88%EC%9C%B5%ED%8F%AC%ED%95%A8.csv) | 시가총액 (백만원), 금융업 포함 |
| [시가총액.csv](%EC%8B%9C%EA%B0%80%EC%B4%9D%EC%95%A1.csv) | 시가총액 (백만원), 과거 결측 보완 |
| [KOSPIKOSDAQ_DPS.csv](KOSPIKOSDAQ_DPS.csv) | 회계연도 주당배당금 (원) |
| [거래대금_금융포함.csv](%EA%B1%B0%EB%9E%98%EB%8C%80%EA%B8%88_%EA%B8%88%EC%9C%B5%ED%8F%AC%ED%95%A8.csv) | 월말 하루 거래대금 (원) |
| [KOSPI200_YN.csv](KOSPI200_YN.csv) | 월말 지수 편입 여부 |
| [factor_model_index.csv](factor_model_index.csv) | 시장·요인 지수 및 연율 Rf(%) |

## 공통 구조

- 첫 열은 관측 날짜이며 나머지 열은 종목 또는 지수·요인·품목 변수입니다.
- 숫자형 데이터의 빈 셀은 결측을 나타내며, 지수 구성 여부는 Y/N으로 표현합니다.
- 원천 데이터는 이용 권한을 갖추어 별도로 준비해야 합니다. 샘플의 값은 공개 성과 계산에 사용하지 않았습니다.
- 배당반영 수정주가와 요인 파일은 Notebook의 입력 파일명으로 표기했습니다.
