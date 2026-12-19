# FastAPI 분석 서버

WSL에서 uvicorn으로 실행합니다. 의존성 선언은 `requirements.txt`에 있으며 최소 버전 범위이므로 설치 버전이 고정되어 있지 않습니다.

## 실행

프로젝트 루트의 WSL 가상환경을 사용하는 예입니다.

```bash
cd analysis
../.venv_wsl/bin/python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

`SPRING_BASE_URL`은 WSL에서 Windows Spring에 접근할 수 있는 주소여야 합니다. LLM 제공처 설정은 선택한 provider에 맞게 구성합니다. 정상 기동 시 뉴스 감성 모델 warm-up을 시작하며, 검증용 프로세스에서는 `QAIMA_DISABLE_NEWS_WARMUP=1`로 비활성화할 수 있습니다. 모델 파일 경로와 메모리 조건은 별도 확인 대상입니다.

## API와 책임

| 경로 | 처리 |
|---|---|
| `GET /health` | 프로세스 응답 확인. DB·LLM 가용성을 증명하지 않음 |
| `POST /feature1/analysis` | 계약 변환 → 가격·재무 요약 → 지표 → 선택적 설명 |
| `POST /feature2/peer-cluster` | Spring 데이터 pack → 수익률·상관·시차·유사도 |
| `POST /feature2/news-sentiment` | focus text → 로컬 모델 확률 → 감성 점수 |
| `POST /feature2/analysis` | Spring에서 조립한 metrics의 설명 생성 |
| `POST /feature3/analysis` | 제공 시계열·벤치마크 → 수익·위험·최적화 → 설명 |

성공 분석은 payload 형태입니다. `main.py`의 HTTP·일반 예외 응답은 별도의 `meta/data/errors` 형태이므로 모든 응답이 payload-only라고 가정하면 안 됩니다.

## 계산 정책

Feature 1은 SMA로 초기화한 EMA, 모집단 분산을 사용하는 Bollinger band, Stochastic을 계산합니다. Feature 3은 공통 거래일의 로그수익률을 사용하며 기본 연율화 계수는 252입니다. 가격·벤치마크·설명 실패는 각 경로별로 확인해야 합니다.

현재 `_risky_max_weight(n)`은 1종목이면 1, 그 외 `max(0.4, min(0.75, 2/n))`입니다. 40%가 모든 종목 수에 적용되는 고정 상한은 아닙니다. 위험회피계수는 명시 입력이 없으면 `10 - 9 * risk_tolerance_score`입니다. 뉴스 감성 점수는 `(positive_prob - negative_prob) * (1 - neutral_prob)`입니다. 계산 정책의 타당성·모델 정확도는 단위 테스트 통과와 구분합니다.
