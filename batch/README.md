# 수집·적재 배치

`jobs/`의 Python 스크립트와 Spring의 scheduler·sync service는 별도 실행 경로입니다. Python 배치 전체가 FastAPI와 함께 자동 시작되는 구조는 아닙니다.

| 작업 파일 | 담당 |
|---|---|
| `bootstrap_stock_from_kis.py` | KIS 종목 기초 정보 |
| `load_price_ohlcv.py` | 국내 가격 OHLCV backfill·refresh |
| `load_index_ohlcv.py` | 산업 지수 시계열 |
| `load_stock_investor_flow.py`, `load_market_investor_flow.py` | 종목·시장 투자자 수급 |
| `import_financials.py`, `import_short_selling.py` | 재무·공매도 import |
| `apply_stock_industry_manual_mapping.py` | 수동 산업 분류 매핑 |
| `kis_overseas_industry_codes.py`, `kis_overseas_daily_chartprice.py` | 해외 산업 코드·차트 조회 및 저장 도구 |
| `kis_raw_lookup.py` | KIS 응답 조회 도구 |

각 스크립트의 `parse_args`, 환경변수 이름과 `main`을 확인하고 실행합니다. 스크립트에 따라 MySQL 연결·외부 호출·파일 저장이 발생합니다. 인증정보는 로컬 설정으로 제공하고 문서에 기재하지 않습니다. 테스트는 기본적으로 순수 함수·합성 경계를 사용하며, 수급2개job의main은 HTTP·DB·파일을대체하고실제접속을차단한조건에서검사했습니다.

운영 원칙은 [ETL 정책](../policy/ETL_POLICY.md)을 참조합니다.
