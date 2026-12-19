# FastAPI Analysis Server

[한국어](README.md) · **English**

Runs with uvicorn on WSL. Dependencies are declared in `requirements.txt` as minimum version ranges, so installed versions are not pinned.

## Running

Example using the WSL virtual environment at the project root:

```bash
cd analysis
../.venv_wsl/bin/python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

`SPRING_BASE_URL` must be an address from which WSL can reach Spring on Windows. Configure the LLM provider settings for the provider you choose. On a normal start, the server warms up the news sentiment model; set `QAIMA_DISABLE_NEWS_WARMUP=1` to turn this off. Check the model file path and available memory beforehand.

## Endpoints and Responsibilities

| Endpoint | Processing |
|---|---|
| `GET /health` | Confirms the process responds. Does not prove DB or LLM availability |
| `POST /feature1/analysis` | Contract conversion → price and financial summary → indicators → optional explanation |
| `POST /feature2/peer-cluster` | Spring data pack → returns, correlation, lag, similarity |
| `POST /feature2/news-sentiment` | Focus text → local model probabilities → sentiment score |
| `POST /feature2/analysis` | Generates an explanation of the metrics assembled by Spring |
| `POST /feature3/analysis` | Provided time series and benchmark → return, risk, optimization → explanation |

Successful analyses return a payload. HTTP and general exception responses in `main.py` use a separate `meta/data/errors` shape, so don't assume every response is payload-only.

## Calculation Policy

Feature 1 calculates an EMA initialized with an SMA, Bollinger Bands using population variance, and Stochastic. Feature 3 uses log returns over common trading days, with a default annualization factor of 252.

`_risky_max_weight(n)` is 1 for a single stock and `max(0.4, min(0.75, 2/n))` otherwise, so 40% is not a fixed cap for every number of stocks. Without an explicit input, the risk aversion coefficient is `10 - 9 * risk_tolerance_score`. The news sentiment score is `(positive_prob - negative_prob) * (1 - neutral_prob)`.
