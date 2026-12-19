# QAIMA Engineering Details

[한국어](engineering.md) · **English** · [← Back to README](../README.en.md)

This document covers the design decisions and problem-solving behind QAIMA.

| Topic | Sections |
|---|---|
| Backend layers | [Backend Layered Architecture](#backend-layered-architecture) |
| Asynchronous processing | [1. Multi-layer asynchronous architecture](#1-multi-layer-asynchronous-architecture) · [2. Blocking I/O isolation](#2-blocking-io-isolation--transaction-management) · [3. Performance benchmark](#3-performance-benchmark) |
| Resilience | [4. External API failure isolation](#4-external-api-failure-isolation) · [9. Analysis transactions and credits](#9-analysis-transaction--credit-management) |
| Data | [5. Data pipeline](#5-financial-data-pipeline--on-demand-backfill) · [6. Financial data integrity](#6-financial-data-integrity) · [Database design](#database-design) |
| Analysis | [7. Portfolio optimization](#7-portfolio-optimization-engine) · [8. AI analysis](#8-ai-analysis-pipeline) |
| Service design | [10. Regulation-aware design](#10-regulation-aware-report-design) · [11. Authentication security](#11-authentication-security) · [12. Cache policy](#12-market-hours-cache-policy) |
| Quality | [Testing & Verification](#testing--verification) · [Project Structure](#project-structure) |

---

## Backend Layered Architecture

```mermaid
flowchart TD
    Client[React client] --> Controller[API controller]
    Controller --> Service[Service layer]

    Service --> Repository[Repository layer]
    Service --> External[External API client]
    Service --> Cache[Redis cache]
    Service --> Analysis[FastAPI analysis engine]

    Repository --> MySQL[(MySQL)]
    External --> Providers[Financial data providers]
```

The API controller validates requests and builds responses, and the service layer assembles financial data lookups and the analysis flow.

Interfaces for each external financial data provider are separated in the External Client layer, so the same service logic can use multiple providers.

---

## Engineering Deep Dive

### 1. Multi-layer Asynchronous Architecture

#### Problem

A single financial analysis screen needs many data sources: stock information, price time series, financial statements, industry indices, base rates, short selling, investor flows, and news.

Feature 2 in particular calls many internal APIs, so processing independent requests one after another adds up every request's wait time.

I also had to consider that the server's request threads stay occupied while waiting for external financial APIs and the analysis server.

#### Architecture

I applied a multi-layer asynchronous structure that combines concurrent requests on the frontend with non-blocking I/O on the backend.

```mermaid
flowchart TD
    React[React - Promise.all]

    React --> A[Combined analysis API]
    React --> B[Short-selling series API]
    React --> C[Base rate series API]

    A --> Spring[Spring WebFlux]
    B --> Spring
    C --> Spring

    Spring --> Reactor[Mono / Flux]

    Reactor --> WebClient[WebClient]
    Reactor --> Blocking[boundedElastic]
    Reactor --> Redis[ReactiveRedisTemplate]

    WebClient --> External[External financial APIs]
    WebClient --> FastAPI[FastAPI analysis engine]

    Blocking --> JPA[JPA / Hibernate]
    JPA --> MySQL[(MySQL)]
    Redis --> RedisDB[(Redis)]
```

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Promise.all | Runs independent HTTP requests concurrently |
| API Server | Spring WebFlux | Non-blocking HTTP request handling |
| Service | Mono.zip, Flux | Combines independent data lookups |
| External Client | WebClient | Non-blocking HTTP with external systems |
| Persistence | boundedElastic | Isolates blocking JPA work |
| Cache | ReactiveRedisTemplate | Reactive cache access |

#### Frontend Request Composition

In React, requests that do not depend on each other are grouped with Promise.all.

```typescript
const [result, shortSellingSeries, baseRateSeries] =
    await Promise.all([
        fetchFeature2Analysis(...),
        fetchFeature2ShortSellingSeries(...),
        fetchFeature2BaseRateSeries(...)
    ]);
```

Instead of waiting for each request in turn, they run at the same time, which shortens the total wait to render the screen.

Implementation: [Feature2MockPage.tsx](../frontend/src/pages/Feature2MockPage.tsx)

#### Backend Reactive Composition

In Spring, independent financial data lookups are combined with Reactor's Mono.zip.

```java
return Mono.zip(
    krBaseRate,
    usFedFunds,
    usdKrw,
    krBondYields,
    usBondYields
).map(tuple -> {
    // Assemble macroeconomic data
});
```

Communication with external APIs and FastAPI runs as a non-blocking WebClient chain.

Implementation: [Feature2CardService.java](../backend/src/main/java/com/qaima/service/feature2/Feature2CardService.java)

---

### 2. Blocking I/O Isolation & Transaction Management

#### Problem

Even with Spring WebFlux, JPA and JDBC are blocking by default.

In the first implementation, wiring JPA lookups directly into the reactive flow caused event loop blocking and a mismatch in when transactions actually ran.

A method that returns a Mono finishes before the JPA work runs at subscription time, so the usual imperative transaction approach could not guarantee the intended transaction boundary.

#### Design Alternatives

| Architecture | Advantages | Trade-offs |
|---|---|---|
| Spring MVC + JPA | Simple execution model, existing ORM | Threads are held while waiting on blocking external I/O |
| WebFlux + R2DBC | Reactive all the way to the database | Rewriting the persistence layer and learning cost |
| WebFlux + JPA | Keeps the existing ORM with non-blocking HTTP | Requires isolating blocking work and managing transaction boundaries |

Considering the development schedule and the existing JPA data model, I chose to use WebFlux together with JPA.

#### Solution

I built a shared utility that runs JPA and other blocking work on a separate boundedElastic scheduler.

```java
public final class Blocking {

    public static <T> Mono<T> call(Callable<T> task) {
        return Mono.fromCallable(task)
                .subscribeOn(Schedulers.boundedElastic());
    }

    public static Mono<Void> run(Runnable task) {
        return Mono.fromRunnable(task)
                .subscribeOn(Schedulers.boundedElastic())
                .then();
    }
}
```

Multiple database operations that need one transaction use TransactionTemplate or a synchronous transactional method inside a single blocking execution unit.

```java
return Blocking.call(() ->
    transactionTemplate.execute(status -> {
        // Atomic database operations
        return result;
    })
);
```

Blocking work is isolated, while external HTTP and reactive cache access stay non-blocking wherever possible.

This is not a fully non-blocking system down to the database. It is a hybrid reactive architecture that draws a clear execution boundary between blocking and non-blocking work.

[WebFlux and blocking work policy (Korean)](../policy/bounded.md)

---

### 3. Performance Benchmark

#### Experiment

To measure the effect of parallelizing Feature 2 requests, I measured real API response times and used them to compare sequential and parallel execution.

#### Experimental Setup

| Item | Configuration |
|---|---|
| Target stock | Samsung Electronics (005930) |
| Target APIs | 12 Feature 2 internal APIs |
| Per-API measurement | 5 runs per API, 60 in total |
| Mock delay | Measured average response time of each API |
| Sequential runs | 3 |
| Parallel runs | 3 |

#### Individual API Latency

| API | Average Latency |
|---|---:|
| Macro Rates Series | 1,467.4 ms |
| Macro Rates | 1,397.0 ms |
| Related Stocks | 295.0 ms |
| Stock Lookup | 48.7 ms |
| Other APIs | about 8–25 ms |

#### Benchmark Result

| Metric | Result |
|---|---:|
| Sum of average API latencies | 3,339.7 ms |
| Average latency of the slowest API | 1,467.4 ms |
| Mock sequential average | 3,356.5 ms |
| Mock parallel average | 1,468.1 ms |
| Reduction in mock processing time | **56.3%** |

![Sequential vs. parallel execution of the 12 Feature 2 internal APIs](media/parallel-benchmark.png)

▶ [Benchmark in the presentation video 10:23](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=623s)

When independent requests run concurrently, the total time ideally approaches the latency of the slowest request rather than the sum of all latencies.

In the mock environment built from measured average latencies, parallelizing the requests reduced the total processing time by 56.3%.

#### Limitations

- This is a mock-based parallelization experiment using measured API latencies.
- It does not represent the end-to-end latency improvement in production.
- It does not directly compare the server performance of Spring MVC and Spring WebFlux.
- Throughput, CPU and memory usage, and tail latency need separate load testing.

---

### 4. External API Failure Isolation

#### Problem

QAIMA relies on several external financial data providers and an analysis server.

A delay or outage in one external API could cause the entire financial analysis request to fail.

#### Solution

I separated a client for each data provider and designed a fallback structure that uses an alternative provider or already-stored data when an external lookup fails.

```mermaid
flowchart TD
    Request[Financial data request] --> DB[(MySQL)]
    DB --> Check{Is the data present and valid?}

    Check -->|Yes| Response[Return data]
    Check -->|No| KIS[KIS API]

    KIS -->|Success| Save[Save missing data]
    KIS -->|Failure| Marketstack[Marketstack API]

    Marketstack -->|Success| Save
    Marketstack -->|Failure| Degraded[Existing data or error response]

    Save --> Response
    Degraded --> Response
```

The actual fallback order and providers can differ depending on the data type and lookup path.

When supplementary data fails, the available analysis results are kept, and an explicit error response is returned only when the core analysis cannot run.

#### Error and Warning Criteria

Whether to fall back, respond with a partial result, or end the analysis as a failure is decided by the **Error and Warning codes** in the common response format. Separating feature failures from data quality issues keeps a partially missing dataset from failing the whole analysis.

| Type | Meaning | Response | Examples |
|---|---|---|---|
| **Error** | The request itself failed and the feature cannot continue | `ApiResponse.fail()`, HTTP status and errorCode, mapped to a common error message | Authentication failure, insufficient credits, external API failure, FastAPI analysis failure |
| **Warning** | The request succeeded, but data quality, source, or gaps need attention | `ApiResponse.successWithWarnings()`, data returned normally with `meta.warnings` | No data, fallback data used, some financial data missing, LLM explanation skipped |

**Representative codes**

| Category | Codes | Handling |
|---|---|---|
| External API failure | `KIS_HTTP_ERROR`, `KIS_DECODE_ERROR`, `KIS_BIZ_ERROR`, `EXTERNAL_API_FAILED` | Fall back to the next provider; Error if all fail |
| Analysis failure | `ANALYSIS_API_FAILED`, `FEATURE1~3_ANALYZE_FAILED` | Error response, then refund the credits used |
| Fallback path used | `EXTERNAL_API_FALLBACK_USED`, `INDUSTRY_ADJUSTED_RETURN_FALLBACK_RAW`, `PRICE_STALE_USED` | Return the result and note the source with a Warning |
| Missing data | `INDUSTRY_INDEX_MISSING`, `SHORT_SELLING_MISSING`, `BASE_RATE_MISSING`, `NEWS_NOT_FOUND` | Leave only that card empty and keep the rest of the analysis |
| Quality notice | `PEER_CANDIDATES_INSUFFICIENT`, `PEER_FILTER_RELAXED`, `NEWS_BODY_LOW_CONFIDENCE` | Show the result together with a reliability notice |
| Market status | `KIS_MARKET_CLOSED` | Handled as a Warning, not an Error |

The frontend never shows raw Warning codes. It converts them into sentences users can understand and shows them in the notes section of the report.

The full list is in the [Error code table](https://brainy-aunt-af7.notion.site/43b9bf21767a8107a27ecb3c45a6b031), the [Warning code table](https://brainy-aunt-af7.notion.site/43b9bf21767a81d2b45bd456fdb91913), and in the source: [ErrorCode](../backend/src/main/java/com/qaima/common/ErrorCode.java) · [Feat2WarningCode](../backend/src/main/java/com/qaima/common/Feat2WarningCode.java) · [NewsWarningCodes](../backend/src/main/java/com/qaima/common/NewsWarningCodes.java).

During QA, I also found that even when the backend completed the analysis, the fail-fast behavior of Promise.all on the frontend could turn a supplementary API failure into a failure of the whole screen.

This showed that failure isolation is not only a server-side policy; it has to cover how the frontend assembles results as well.

[Feature 2 browser failure test record (Korean)](../frontend/tests/browser-feature2-server.md)

---

### 5. Financial Data Pipeline & On-demand Backfill

QAIMA combines scheduled batch jobs that regularly collect external financial data with on-demand backfill that fills in the data a user's request needs.

```mermaid
flowchart LR
    Providers[Financial data providers] --> Batch[Scheduled batch]
    Batch --> Transform[Data normalization]
    Transform --> MySQL[(MySQL)]

    User[User request] --> Service[Financial data service]
    Service --> MySQL
    Service --> Check{Is the data missing or stale?}
    Check -->|Yes| Providers
    Check -->|No| Result[Analysis input]
    MySQL --> Result
```

<details>
<summary><b>Show collected data, processing, and data providers</b></summary>

**Data Collection**

- Stock master and exchange information
- Stock OHLCV
- Market and industry indices
- Financial statements
- Shares outstanding
- Short selling
- Trading by investor type
- Interest rates and exchange rates
- Financial news

**Data Processing**

- Normalizing response formats by provider
- Mapping stock codes and exchanges
- Preventing duplicate data
- UPSERT-based loading
- Checking lookup periods and data freshness
- Backfilling missing data
- Managing data sources and quality warnings

**Data Sources**

| Source | Data |
|---|---|
| KIS Open API | Domestic and overseas prices, stock information, industry indices, investor flows |
| Marketstack | Overseas market data and price lookup fallback |
| OpenDART | Korean corporate filings, financial statements, and shares outstanding |
| KRX | Korean short-selling data |
| BOK ECOS | Korean interest rates and macroeconomic indicators |
| FRED | US interest rates and macroeconomic indicators |
| Yahoo Finance | Prices and adjusted close for portfolio analysis |
| SEC / FINRA | US company and market data |
| News APIs | Company-related financial news |

</details>

---

### 6. Financial Data Integrity

Analysis with financial data has to account for different recording intervals and release timing for each type of data.

Prices are recorded per trading day, while financial statements are prepared quarterly or annually, and the point at which they can actually be used depends on the filing date, not the fiscal period end.

#### Valuation

Valuation indicators are calculated dynamically by combining market prices with financial statement data.

$$
PER = \frac{Price}{EPS}
$$

$$
PBR = \frac{Price}{BPS}
$$

This process accounts for the consistency of:

- Consolidated vs. separate financial statements
- Differences between reported basic EPS and estimated EPS
- Net income and equity attributable to controlling shareholders
- Share count policy, including common and preferred shares
- The price reference date and the filing date of the financial statements

Unverified financial information is never filled in with arbitrary estimates; it is treated as unavailable.

---

### 7. Portfolio Optimization Engine

Portfolio analysis is split so that Spring Boot assembles the financial data and FastAPI performs the numerical calculations.

```mermaid
flowchart TD
    A[Holdings] --> B[Spring data assembly]

    B --> C[Stock price series]
    B --> D[Benchmark series]
    B --> E[Risk-free rate]
    B --> F[Risk preference]

    C --> G[FastAPI analysis]
    D --> G
    E --> G
    F --> G

    G --> H[Return normalization]
    H --> I[Expected return estimation]
    H --> J[Covariance estimation]

    I --> K[Constrained optimization]
    J --> K

    K --> L[Efficient Frontier]
    K --> M[Optimal portfolios]
    K --> N[Risk contribution]

    L --> O[Analysis report]
    M --> O
    N --> O
```

<details>
<summary><b>Show expected return and optimization objectives</b></summary>

**Expected Return**

Based on CAPM, reflecting sensitivity to market risk and the risk-free rate.

$$
E(R_i) = R_f + \beta_i \cdot ERP
$$

**Minimum Variance Portfolio**

$$
\min_{\mathbf{w}} \mathbf{w}^{T}\Sigma\mathbf{w}
$$

**Maximum Sharpe Portfolio**

$$
\max_{\mathbf{w}}
\frac{\mathbf{w}^{T}\boldsymbol{\mu}-R_f}
{\sqrt{\mathbf{w}^{T}\Sigma\mathbf{w}}}
$$

**Utility Optimal Portfolio**

$$
\max_{\mathbf{w}}
\left(
\mathbf{w}^{T}\boldsymbol{\mu}
-\frac{A}{2}\mathbf{w}^{T}\Sigma\mathbf{w}
\right)
$$

</details>

The optimization applies constraints such as the sum of weights, per-asset weight caps, cash weight, and the user's risk preference.

It also validates the common trading days, missing rate, and sample size of the price data to keep the analysis input consistent.

---

### 8. AI Analysis Pipeline

QAIMA's AI analysis keeps quantitative analysis and natural language explanation as separate roles.

```mermaid
flowchart LR
    Data[Financial data] --> Quant[Quantitative analysis]
    News[Financial news] --> Sentiment[Sentiment model]

    Quant --> Context[Structured analysis results]
    Sentiment --> Context

    Context --> Explain[Natural language explanation]
    Explain --> Report[Analysis report]
```

Key figures such as company financials, technical indicators, and portfolio risk are produced by the quantitative calculation engine.

Financial news is analyzed by the sentiment model, and the natural language explanation presents the structured analysis results in a form users can understand.

#### News Sentiment Model

I fine-tuned [KF-DeBERTa](https://huggingface.co/kakaobank/kf-deberta-base), released by KakaoBank, in two stages and deployed it as a local inference model.

| Stage | Training data | Settings |
|---|---|---|
| 1st | Public financial sentiment corpus ([finance_sentiment_corpus](https://github.com/ukairia777/finance_sentiment_corpus)) | lr 2e-5, 3 epochs per the training guide |
| 2nd | 948 real financial news articles collected by QAIMA | lr 1e-5, 2 epochs, oversampling on the training split only |

Validation results of the 2nd-stage model (95 real news articles: 16 negative · 68 neutral · 11 positive)

| Accuracy | Macro F1 | Negative F1 | Neutral F1 | Positive F1 |
|---:|---:|---:|---:|---:|
| 83.2% | 0.774 | 0.743 | 0.889 | 0.690 |

Because the validation set is small and mostly neutral, the positive and negative scores can vary considerably. The training process, preprocessing, and follow-up verification are documented in [sentiment_lab](../sentiment_lab/README.md) (Korean).

#### LLM Explanation

The LLM receives the calculated figures and the limitations of the data, and only writes explanation text. Direct recommendations such as buy, sell, target price, or recommended weights are prohibited. The default provider is Gemini, and it can be switched to OpenAI. → [LLM explanation policy (Korean)](../policy/LLM_explain_policy.md)

So that quantitative results remain usable even when the natural language explanation fails, I added a deterministic explanation and a partial response policy.

---

### 9. Analysis Transaction & Credit Management

An analysis request goes through several steps: user authentication, credit deduction, the external analysis server call, and saving the result.

Instead of wrapping the entire external HTTP exchange in one long-running database transaction, I separated the database work that needs atomicity from the external analysis work.

```mermaid
flowchart TD
    A[Analysis request] --> B[Authentication]
    B --> C[Credit deduction]
    C --> D[Data assembly]
    D --> E[Analysis engine]

    E -->|Success| F[Save report]
    E -->|Failure| G[Credit refund]

    F --> H[Return analysis result]
    G --> I[Return error]
```

When an analysis fails, the user's credits are refunded, and successful results are saved as per-user reports.

Partial failures and save failures are handled by their own policies, and the existing QA documents record the known limits of exception handling and the remaining improvements.

---

### 10. Regulation-aware Report Design

QAIMA operates without registering as an investment advisory business. Under Korea's Financial Investment Services and Capital Markets Act, investment advisory services require registration, whereas quasi-investment advisory services, which provide information to the general public without individual consultation, only require a filing.

So I designed the analysis results as **analysis reports generated on the same basis for everyone**, not as advice recommending trades to a particular user.

- Quantitative figures are calculated in code, and the LLM is limited to explaining them
- Buy, sell, rebalancing, target price, and recommended weight expressions are prohibited
- The user's risk preference only affects the difficulty of the explanation and the interpretation of risk indicators

▶ [Presentation video 6:28](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=388s) · [LLM explanation policy (Korean)](../policy/LLM_explain_policy.md)

---

### 11. Authentication Security

| Item | Implementation |
|---|---|
| Access Token | Kept only in frontend memory |
| Refresh Token | Sent as an HttpOnly cookie; the server stores only a hash, not the raw token |
| Token refresh | Rotation that replaces the refresh token on every refresh |
| Password | One-way hash with Spring Security BCrypt |

Even if the database leaks, the raw refresh tokens and passwords cannot be recovered, and a stolen refresh token becomes invalid once it has been refreshed.

▶ [Presentation video 5:26](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=326s) · [Authentication policy (Korean)](../policy/auth_signup_login_policy_2026-05-23.md)

---

### 12. Market-hours Cache Policy

Stock rankings do not change after the market closes, so the cache is kept until before the next trading day's open, eliminating external API calls. During market hours, many concurrent users could make the external API a bottleneck, so rankings are cached briefly with a 10-second TTL.

| Time | TTL |
|---|---|
| Market hours (08:30 – 18:00) | 10 seconds |
| After close · weekends | Until 08:25 on the next trading day |

▶ [Presentation video 4:32](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=272s) · [Ranking cache policy (Korean)](../policy/policy_ranking_redis_cache.md)

---

## Database Design

![ERD](erd/overview.svg)

Financial data, user data, and analysis results are organized in a relational database.

The main domains are:

| Domain | Responsibility |
|---|---|
| Stock & Exchange | Stock and exchange information |
| Price & Indicator | Price time series and technical indicators |
| Financial | Financial statements and market snapshots |
| Industry | Industry classification and industry indices |
| Market Data | Short selling, investor flows, interest rates, exchange rates |
| User & Auth | Users, authentication, and sessions |
| Portfolio | User portfolio composition |
| Report | Analysis results and reports |
| Credit | Credit balances and transaction history |

Database schema changes are versioned with Flyway.

[Full ERD](erd/overview.svg)

---

## Testing & Verification

To verify the features and data processing paths, I ran unit tests, API tests, and browser integration tests.

The main areas verified are:

- Financial data lookup and fallback
- Technical indicator calculation
- Financial data processing
- Portfolio expected return and risk calculation
- Portfolio optimization constraints
- Authentication and user permissions
- Credit deduction and refunds
- External API failures and partial failures
- Saving analysis reports
- Browser rendering and PDF download

As of 2026-09-28, I ran failure- and fallback-focused integration QA as 30 bundles with **632 scenarios**. 481 passed, and the 151 failures were recorded as defects with their reproduction conditions and causes. The failures include missing partial-failure warnings, missing credit refunds during outages, and display errors in saved reports.

Known defects and unverified areas are recorded in separate QA documents (Korean).

- [Verification](verification.md)
- [Findings](findings.md)
- [QA Progress](../tests/QA_PROGRESS_2026-09-28.md)

---

## Project Structure

```text
QAIMA/
├── backend/       # Spring Boot application
├── analysis/      # FastAPI analysis engine
├── frontend/      # React web application
├── batch/         # Financial data collection and ETL
├── data/          # Data processing resources
├── docs/          # Architecture and technical documentation
├── policy/        # Development and operational policies
└── tests/         # System and integration verification
```
