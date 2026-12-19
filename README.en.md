<div align="center">

[한국어](README.md) · **English**

# QAIMA

**Quantitative Automated Investment Managed Assistant**

An investment analysis platform that brings scattered financial data together to analyze **stocks, market conditions, and portfolio risk**

[▶ Demo video](https://www.youtube.com/watch?v=0Dcm3MYKPsI) · [Engineering details](docs/engineering.en.md) · [Challenges and lessons](docs/retrospective.en.md) · [ERD](docs/erd/overview.svg) · [Local setup](docs/local-setup.md)

Team of 3 · 2025.09 – 2026.06

~~stockpt.ai.kr deployment and trial operation (2026.07 – 2026.08)~~ → Deployment currently stopped

</div>

![QAIMA main screens](docs/media/overview.gif)

## At a Glance

| | |
|---|---|
| **Problem** | Individual investors have to look up financial statements, market data, interest rates, and news in different places and interpret them on their own |
| **Solution** | QAIMA integrates 9 financial data sources and presents quantitative analysis results as visualizations and natural language reports |
| **Tech** | Spring WebFlux · FastAPI · React · MySQL · Redis · KF-DeBERTa · AWS |

## Key Results

| Area | Result | |
|---|---|---|
| Latency | Parallelized 12 internal APIs: **3,356 ms sequential → 1,468 ms parallel**, close to the slowest single API (1,467 ms) (mock experiment based on measured latencies) | [Details](docs/engineering.en.md#3-performance-benchmark) |
| Data integration | Connected **9** financial data sources into one pipeline, loaded by scheduled batches and on-demand backfill, with **47 MySQL tables** versioned by Flyway | [Details](docs/engineering.en.md#5-financial-data-pipeline--on-demand-backfill) |
| Resilience | Fallback and partial-success design that keeps the analysis running when external APIs fail, with automatic credit refunds when an analysis fails | [Details](docs/engineering.en.md#4-external-api-failure-isolation) |
| AI | Fine-tuned our own financial news sentiment model to replace per-article LLM calls, reaching **Macro F1 0.774** on real news | [Details](sentiment_lab/README.md) |

---

## Main Features

### 1. Stock Analysis · Internal Factors

Analyzes price charts and technical indicators (EMA · Bollinger Bands · Stochastic) along with financial statements and valuation (PER · PBR · ROE), and explains the results in a natural language report.

![Select period → run analysis → visualized results and natural language report](docs/media/stock-analysis-report.gif)

▶ Demo: [Stock search 3:30](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=210s) · [Financial statements 3:50](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=230s) · [Analysis results 6:50](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=410s)

### 2. Market Analysis · External Factors

Combines industry indices and similar stocks, interest rates, exchange rates, and government bond yields, foreign and institutional investor flows, short selling, and news sentiment to explain how the market environment affects a stock.

![Industry index and macro indicator trends for the selected stock](docs/media/industry-index.gif)

▶ Demo: [External factors 7:23](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=443s) · [Investor flows and combined report 9:16](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=556s) · [Similar stocks 9:19](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=559s) · [News sentiment model 9:41](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=581s)

### 3. Portfolio Analysis · Risk Structure

Uses Modern Portfolio Theory and CAPM to analyze the volatility, correlation, and risk contribution of each holding. It diagnoses each stock's market sensitivity and expected return with the Security Characteristic Line (SCL) and Security Market Line (SML), and compares the Efficient Frontier and asset allocations that fit the user's risk preference.

![Portfolio analysis → volatility-based analysis → observation tab and Efficient Frontier](docs/media/portfolio-analysis.gif)

▶ Demo: [Building a portfolio 10:55](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=655s) · [Risk preference settings 10:59](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=659s) · [SCL and SML diagnosis 12:14](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=734s) · [Efficient Frontier 12:15](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=735s)

### 4. Financial Dictionary · Common Features

Links financial terms on analysis screens to a dictionary, and provides login (JWT · OAuth2), credit deduction and refunds, saved reports, and PDF download.

▶ Demo: [Dictionary 3:17](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=197s) · [Login and running an analysis 4:03](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=243s)

---

## Architecture

![System Architecture](docs/System_architecture.png)

| Component | Role |
|---|---|
| React | UI, financial data visualization, running independent requests concurrently |
| Spring Boot (WebFlux) | Authentication, financial data lookups, assembling analysis requests, credit handling |
| FastAPI | Quantitative analysis, portfolio optimization, news sentiment analysis, LLM explanations |
| MySQL · Redis | Storing financial time series, financials, and user data; caching lookup results |
| Python Batch | Scheduled collection and loading of external financial data |

## Design Decisions

| Topic | Summary |
|---|---|
| [Multi-layer asynchronous architecture](docs/engineering.en.md#1-multi-layer-asynchronous-architecture) | Promise.all → WebFlux → WebClient to run independent lookups concurrently |
| [Blocking I/O isolation](docs/engineering.en.md#2-blocking-io-isolation--transaction-management) | JPA work runs on boundedElastic, and transactions are kept within one execution unit |
| [External API failure isolation](docs/engineering.en.md#4-external-api-failure-isolation) | Fallback in the order DB → KIS → Marketstack, with Error and Warning codes separating feature failures from missing data |
| [Data pipeline](docs/engineering.en.md#5-financial-data-pipeline--on-demand-backfill) | Scheduled batches plus on-demand backfill of missing data, loaded with UPSERT |
| [Financial data integrity](docs/engineering.en.md#6-financial-data-integrity) | Uses filing dates as the basis and never fills in unverified financial data with estimates |
| [Portfolio optimization](docs/engineering.en.md#7-portfolio-optimization-engine) | CAPM expected returns; minimum variance, maximum Sharpe, and utility-optimal portfolios |
| [AI analysis](docs/engineering.en.md#8-ai-analysis-pipeline) | Numbers are calculated in code and the LLM only writes explanations; sentiment uses a local model |
| [Analysis transactions and credits](docs/engineering.en.md#9-analysis-transaction--credit-management) | Separates DB transactions from external analysis calls, with refunds on failure |
| [Regulation-aware report design](docs/engineering.en.md#10-regulation-aware-report-design) | Provides report-style results instead of trading recommendations so the service does not count as investment advisory under the Financial Investment Services and Capital Markets Act |
| [Authentication security](docs/engineering.en.md#11-authentication-security) | Hashed refresh tokens with rotation, HttpOnly cookies, BCrypt |
| [Market-hours cache](docs/engineering.en.md#12-market-hours-cache-policy) | 10-second TTL during market hours; after the close, cached until the next trading day |

## Challenges and Lessons

| Problem I ran into | How I solved it | What I learned |
|---|---|---|
| **WebFlux execution model**<br>Subscribing to a Mono multiple times caused duplicate external API calls, and `@Transactional` did not match when the queries actually ran | Applied `.cache()` to reused Monos and moved JPA work to boundedElastic with TransactionTemplate | With async code, I need to understand **when it runs** before worrying about syntax |
| **Contract mismatch across three servers**<br>Mixed snake_case and camelCase broke DTO binding and caused 422 errors in FastAPI | Kept each layer's naming convention and converted only at the boundary; empty values raise exceptions instead of becoming null | Contracts are **a policy to set at the start**, not something to fix after building the features |
| **Time axis mismatch**<br>The same daily bar had different timestamps on different charts, breaking synchronization, and UTC conversion shifted periods by a day | Made every chart share a KST trading-day key and introduced a common time axis policy | A policy I failed to set early kept coming back as **the same error in every feature** |
| **A hidden exception**<br>Similar-stock results were empty, and I looked in the wrong place because it looked like missing data | Fixed the code that swallowed the exception as null (join fetch) and unified date types end to end | Hiding exceptions makes the cause show up in a different form. Since then I leave **checkpoints at every stage** |
| **Unstable LLM responses**<br>Parse failures, timeouts, token limits, and 500 errors kept happening | Retried with a smaller input schema, added a rule-based explanation as a fallback, and moved sentiment analysis to a local model | The surest fix for an external dependency I can reduce is **to bring it in-house** |
| **The cost of building features first**<br>Adding features without structure destabilized existing ones and caused repeated merge conflicts | Designed Feature 3 around clear responsibilities from the start and introduced a team rule: "compile and test, then open a detailed PR" | Trying to go fast made us slower. **Setting up the skeleton first and syncing often** comes first |

Wrapping up the project, I realized that connecting every feature within the same flow and contracts matters far more than building features one by one. Deployment was not the end but another starting point, and from now on I want to consider maintenance and operations from the implementation stage.

The full story is in [Challenges and Lessons](docs/retrospective.en.md).

## Tech Stack

| Area | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.2.5, Spring WebFlux, Spring Data JPA, Spring Security (JWT, OAuth2), Flyway |
| Analysis | Python, FastAPI, NumPy, Pandas, SciPy |
| ML · LLM | PyTorch, Hugging Face Transformers, KF-DeBERTa, Gemini, OpenAI |
| Frontend | React, TypeScript, Vite |
| Data · Infra | MySQL, Redis, AWS |

---

## Team

| Name | Role | Responsibilities |
|---|---|---|
| [Yejun Song (송예준)](https://github.com/joony0905) | Team lead · Backend | Planning and project lead, system design, async architecture, fallback and portfolio analysis design, backend and frontend, financial data collection, analysis and visualization, DB, AWS deployment and operation |
| Eungyu Lee (이은규) | Backend | Financial data collection and cleaning, stock search, sign-up and login, watchlist, financial dictionary, DB, credits |
| Seonghyeon Kwak (곽성현) | Frontend | UI/UX design, pages and shared components |

## Documents

- **Specs and design**: [Requirements, functional and non-functional specs](https://brainy-aunt-af7.notion.site/43b9bf21767a81bb9f67d728376ed857) · [System specification (English)](https://brainy-aunt-af7.notion.site/43b9bf21767a8128ba1ddda9173688e7) · [Design (Figma)](https://www.figma.com/design/r66MrSuebxKz9MSil5P1uM/%EC%A1%B8%ED%94%84-%EA%B3%BD%EC%84%B1%ED%98%84?node-id=0-1) · [System architecture](docs/architecture.md) · [Spring internals](docs/Spring_architecture.png) · [Feature specs](docs/features.md)
- **API and DB**: [API reference (Swagger)](docs/api/index.html) · [OpenAPI JSON](docs/api/openapi.json) · [ERD guide](docs/erd/README.md) · [Full ERD](docs/erd/full.svg) · [Flyway migrations](backend/src/main/resources/db/migration)
- **Technical docs**: [Engineering details](docs/engineering.en.md) · [Challenges and lessons](docs/retrospective.en.md) · [Error codes](https://brainy-aunt-af7.notion.site/43b9bf21767a8107a27ecb3c45a6b031) · [Warning codes](https://brainy-aunt-af7.notion.site/43b9bf21767a81d2b45bd456fdb91913)
- **Policies**: [Public policy document (English)](https://brainy-aunt-af7.notion.site/43b9bf21767a81e78701e81867956d2c) · [Policy index](policy/README.md) · [WebFlux and blocking I/O](policy/bounded.md) · [Analysis flow](policy/Feature_analysis_user_flow_policy.md) · [Data structure](policy/Feature_data_structure_policy.md) · [LLM explanation](policy/LLM_explain_policy.md) · [Cache](policy/cache_policy.md) · [ETL](policy/ETL_POLICY.md)
- **Verification**: [Verification report](docs/verification.md) · [Requirements traceability](docs/traceability.md) · [Findings](docs/findings.md) · [QA index](tests/README.md) · [QA progress](tests/QA_PROGRESS_2026-09-28.md) · [Failure and fallback verification](tests/FALLBACK_QA_HANDOFF.md)
- **Module guides**: [frontend](frontend/README.md) · [backend](backend/README.md) · [analysis](analysis/README.md) · [batch](batch/README.md) · [sentiment_lab](sentiment_lab/README.md)
- **Records**: [R&D notes (Korean)](https://app.notion.com/p/3eb9bf21767a809f8d8ac66344762409)

Documents in the repository other than this README, the engineering details, and the retrospective are written in Korean.

## Running Locally

```bash
git clone https://github.com/joony0905/QAIMA.git
```

Requires Java 17, Python, Node.js, MySQL, and Redis. See the [local setup guide](docs/local-setup.md) (Korean) for the steps. API keys, passwords, and other sensitive information are not included in the repository.

---

> The project code is licensed under the [Apache License 2.0](LICENSE). The terms of use for external financial data, models, and training materials follow each provider's policy.
>
> QAIMA is a graduation project developed to study financial data processing, quantitative analysis, and software engineering. Its analysis results do not guarantee investment returns and are not intended as investment advice.
