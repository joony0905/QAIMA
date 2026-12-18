# QAIMA

**Quantitative Automated Investment Managed Assistant**

금융 시장 데이터, 기업 재무제표, 뉴스 감성분석, 정량적 위험 분석을 통합한 투자 분석 플랫폼입니다.

개인 투자자가 여러 금융 데이터 제공처를 개별적으로 이용하지 않고, 기업의 내부 요인과 외부 시장 환경, 포트폴리오의 위험 구조를 하나의 서비스에서 분석할 수 있도록 개발했습니다.

![QAIMA 주요 화면](docs/media/overview.gif)

[전체 시연 영상](https://www.youtube.com/watch?v=0Dcm3MYKPsI) · [시스템 아키텍처](#system-architecture) · [기술적 문제 해결](#engineering-deep-dive) · [ERD](docs/erd/overview.svg)

- 경북대학교 소프트웨어학과 졸업프로젝트
- 개발 기간: 2025.09.15 ~ 2026.06.30
- 시험 운영 기간: 2026.07.01 ~ 2026.08.31
- 현재 상태: 졸업프로젝트 종료

### 내 역할과 핵심 성과

**송예준 · 팀장 / 백엔드** (3인 팀) — 기획, 시스템 설계, 백엔드·프론트엔드 개발, 금융 데이터 파이프라인, DB 설계, AWS 배포 및 운영

- **비동기 아키텍처**: WebFlux와 JPA의 실행 경계를 나눈 혼합형 리액티브 구조를 설계하고, Feature 2의 내부 API 12개를 병렬화해 Mock 실험에서 처리시간을 56.3% 줄였습니다. → [상세](#1-multi-layer-asynchronous-architecture)
- **장애 격리**: 외부 금융 API별 Fallback, 부분 실패 경고, 분석 실패 시 크레딧 환불로 외부 장애가 전체 분석 실패로 번지지 않도록 했습니다. → [상세](#4-external-api-failure-isolation)
- **정량 분석 엔진**: CAPM, 공분산 행렬, 효율적 투자선과 제약조건 최적화로 포트폴리오의 위험 구조를 분석합니다. → [상세](#7-portfolio-optimization-engine)
- **규제를 고려한 설계**: 자본시장법상 투자자문에 해당하지 않도록 매매 지시 대신 보고서 형식으로 결과를 제공합니다. → [상세](#10-regulation-aware-report-design)

---

## Project Highlights

| 구분 | 주요 내용 |
|---|---|
| 비동기 아키텍처 | React Promise.all, Spring WebFlux, WebClient 기반 요청 동시 처리 |
| 성능 검증 | 실측 API 지연시간 기반 Mock 실험에서 병렬 실행 처리시간 56.3% 감소 |
| 금융 데이터 파이프라인 | 외부 금융 API 연동, 정기 배치, On-demand Backfill |
| 데이터베이스 | MySQL 48개 테이블 및 Flyway 기반 스키마 변경 관리 |
| 정량 분석 | CAPM, 공분산 행렬, Efficient Frontier, 제약조건 기반 포트폴리오 최적화 |
| AI 분석 | 금융 뉴스 감성분석 및 정량 분석 결과의 자연어 설명 |
| 장애 대응 | 외부 데이터 Fallback, 부분 실패 처리, 분석 실패 시 크레딧 환불 |

---

## Main Features

### Feature 1. Stock Analysis

기업의 가격 데이터, 기술적 지표, 재무제표를 기반으로 개별 종목의 내부 요인을 분석합니다.

#### 종목 검색 및 차트

![종목 검색 → 삼성전자 선택 → 가격 차트와 투자지표 조회](docs/media/stock-search-chart.gif)

- 국내·해외 종목 검색
- 주가 OHLCV 및 거래량 조회
- 일봉·주봉·월봉 등 가격 시계열 시각화
- 데이터 부족 시 외부 금융 API를 통한 조회 및 보강

#### 기술적 지표 분석

![EMA·Bollinger Bands·Stochastic 보조지표가 표시된 분석 차트](docs/media/technical-indicators.png)

- EMA 20/60/120
- Bollinger Bands
- Stochastic Oscillator
- 가격 및 기술적 지표를 활용한 정량 분석

#### 재무제표 및 밸류에이션

▶ [시연 영상 3:50](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=230s)

- 매출액, 영업이익, 당기순이익
- 자산, 부채, 자기자본
- EPS, BPS, ROE, PER, PBR
- 재무 데이터와 시장 가격을 결합한 밸류에이션 계산

#### 분석 리포트

![분석 기간 선택 → 분석 실행 → 시각화 결과와 자연어 설명 리포트](docs/media/stock-analysis-report.gif)

가격과 재무 데이터를 분석 엔진으로 전달하여 정량 분석 결과와 자연어 설명을 생성합니다. 분석 결과는 사용자별 리포트로 저장하고 재조회할 수 있습니다.

---

### Feature 2. Market Intelligence

기업의 내부 재무 상태뿐 아니라 산업, 거시경제, 투자자 수급, 공매도, 뉴스 등 외부 환경을 분석합니다.

#### 산업 및 피어 그룹 분석

![종목 관련 산업지수와 거시 지표 추이](docs/media/industry-index.gif)

▶ [피어 그룹 결과 9:19](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=559s)

- 종목별 산업 분류
- 산업지수 및 개별 종목 가격 비교
- 동일 산업 내 유사 기업 탐색
- 가격, 거래대금, 변동성 기반 피어 그룹 구성

#### 거시경제 및 시장 수급 분석

▶ [시연 영상 7:23](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=443s) · ▶ [수급 분석 결과 9:16](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=556s)

- 국내외 기준금리
- 환율 및 국채금리
- 외국인·기관 투자자 매매 동향
- 공매도 거래량, 거래대금 및 비율

#### 금융 뉴스 감성분석

▶ [감성분석 모델 설명 9:41](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=581s) · [모델 학습 실험 기록 (sentiment_lab)](sentiment_lab/README.md)

- 종목 관련 뉴스 수집
- 기사 본문 추출
- 금융 뉴스 감성분석
- 기사별 감성 점수 및 종목별 분석 결과 제공

#### 외부 요인 종합 분석

▶ [시연 영상 9:16](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=556s)

여러 금융 데이터 소스의 분석 결과를 통합하여 산업 환경과 시장 요인이 선택 종목에 미치는 영향을 설명합니다.

Feature 2에서 발생하는 다수의 독립적인 데이터 조회는 React의 Promise.all과 Spring WebFlux 기반 비동기 구조를 통해 동시 처리하도록 설계했습니다.

---

### Feature 3. Portfolio Optimization

현대 포트폴리오 이론과 자산가격결정모형(CAPM)을 기반으로 사용자의 자산 구성, 기대수익률, 위험 구조를 분석합니다.

#### 포트폴리오 구성 및 저장

▶ [시연 영상 10:55](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=655s)

- 종목별 보유수량 및 평균 매입가 입력
- 현금 자산 관리
- 종목별 평가금액 및 투자 비중 계산
- 사용자 포트폴리오 저장 및 재조회

#### 포트폴리오 위험 분석

![포트폴리오 분석 실행 → 변동성 기반 분석 → 관측 탭과 효율적 투자선](docs/media/portfolio-analysis.gif)

- 기대수익률 및 변동성 계산
- 종목 간 공분산 및 상관관계 분석
- CAPM 기반 시장 민감도 분석
- 종목별 위험 기여도 산출

포트폴리오의 기대수익률과 위험은 다음과 같이 계산합니다.

$$
E(R_p) = \mathbf{w}^{T}\boldsymbol{\mu}
$$

$$
\sigma_p = \sqrt{\mathbf{w}^{T}\Sigma\mathbf{w}}
$$

여기서 $\mathbf{w}$는 자산별 투자 비중, $\boldsymbol{\mu}$는 기대수익률 벡터, $\Sigma$는 자산 수익률의 공분산 행렬입니다.

#### Efficient Frontier 및 자산배분

▶ [시연 영상 12:13](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=733s) (위 GIF 후반부에도 포함)

사용자의 투자 성향과 제약조건을 반영하여 여러 포트폴리오를 비교합니다.

- Minimum Variance Portfolio
- Maximum Sharpe Portfolio
- Target Volatility Portfolio
- Utility Optimal Portfolio
- Efficient Frontier
- Capital Allocation Line

#### 투자 성향 기반 분석

▶ [시연 영상 10:59](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=659s)

사용자의 위험 감내 수준을 목표 변동성과 위험회피계수에 반영해 정량 분석 결과를 구성합니다.

---

### Feature 4. Financial Dictionary

투자 분석 과정에서 사용되는 금융·경제 용어를 설명하는 금융 용어 사전입니다.

▶ [시연 영상 3:17](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=197s)

---

### Common Features

▶ [로그인 및 분석 실행 4:03](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=243s)

- 회원가입 및 로그인
- JWT 기반 인증
- OAuth2 소셜 로그인
- 사용자 투자 성향 관리
- 크레딧 차감 및 환불
- 사용자별 분석 리포트 저장
- PDF 리포트 다운로드
- 다국어 인터페이스

---

## System Architecture

![System Architecture](docs/System_architecture.png)

QAIMA는 웹 애플리케이션, 금융 데이터 처리 서버, 정량 분석 서버를 분리하여 구성했습니다.

| Component | Responsibility |
|---|---|
| React | 사용자 인터페이스, 금융 데이터 시각화, 비동기 API 요청 |
| Spring Boot | 인증, 금융 데이터 조회, 비즈니스 로직, 분석 요청 오케스트레이션 |
| FastAPI | 정량 분석, 포트폴리오 최적화, 뉴스 감성분석 |
| MySQL | 금융 시계열, 재무제표, 사용자 및 분석 데이터 저장 |
| Redis | 금융 데이터 및 분석 결과 캐싱 |
| Python Batch | 금융 데이터 수집, 전처리 및 대량 적재 |
| External APIs | 금융 시장 데이터, 기업 정보, 뉴스 등 외부 데이터 제공 |

### Backend Layered Architecture

```mermaid
flowchart TD
    Client[React Client] --> Controller[API Controller]
    Controller --> Service[Service Layer]

    Service --> Repository[Repository Layer]
    Service --> External[External API Client]
    Service --> Cache[Redis Cache]
    Service --> Analysis[FastAPI Analysis Engine]

    Repository --> MySQL[(MySQL)]
    External --> Providers[Financial Data Providers]
```

API Controller는 요청 검증과 응답 구성을 담당하며, Service 계층에서 금융 데이터 조회 및 분석 흐름을 조립합니다.

외부 금융 데이터 제공처별 인터페이스는 External Client 계층에서 분리하여 동일한 서비스 로직에서 여러 데이터 제공처를 활용할 수 있도록 구성했습니다.

---

## Engineering Deep Dive

### 1. Multi-layer Asynchronous Architecture

#### Problem

하나의 금융 분석 화면을 구성하기 위해서는 종목 정보, 가격 시계열, 재무제표, 산업지수, 기준금리, 공매도, 투자자 수급, 뉴스 등 여러 데이터 소스에 접근해야 합니다.

특히 Feature 2는 다수의 내부 API를 호출하므로 독립적인 요청을 순차적으로 처리할 경우 각 요청의 대기시간이 누적됩니다.

또한 외부 금융 API 및 분석 서버의 응답을 기다리는 동안 서버의 요청 처리 스레드가 점유되는 문제를 고려해야 했습니다.

#### Architecture

프론트엔드의 요청 동시 처리와 백엔드의 논블로킹 I/O를 함께 고려하여 다계층 비동기 구조를 적용했습니다.

```mermaid
flowchart TD
    React[React - Promise.all]

    React --> A[종합 분석 API]
    React --> B[공매도 시계열 API]
    React --> C[기준금리 시계열 API]

    A --> Spring[Spring WebFlux]
    B --> Spring
    C --> Spring

    Spring --> Reactor[Mono / Flux]

    Reactor --> WebClient[WebClient]
    Reactor --> Blocking[boundedElastic]
    Reactor --> Redis[ReactiveRedisTemplate]

    WebClient --> External[External Financial APIs]
    WebClient --> FastAPI[FastAPI Analysis Engine]

    Blocking --> JPA[JPA / Hibernate]
    JPA --> MySQL[(MySQL)]
    Redis --> RedisDB[(Redis)]
```

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | Promise.all | 독립적인 HTTP 요청 동시 실행 |
| API Server | Spring WebFlux | 논블로킹 기반 HTTP 요청 처리 |
| Service | Mono.zip, Flux | 독립 데이터 조회 결과 조합 |
| External Client | WebClient | 외부 시스템과 논블로킹 HTTP 통신 |
| Persistence | boundedElastic | JPA 블로킹 작업 격리 |
| Cache | ReactiveRedisTemplate | 리액티브 캐시 접근 |

#### Frontend Request Composition

React에서는 서로 의존하지 않는 요청을 Promise.all로 구성했습니다.

```typescript
const [result, shortSellingSeries, baseRateSeries] =
    await Promise.all([
        fetchFeature2Analysis(...),
        fetchFeature2ShortSellingSeries(...),
        fetchFeature2BaseRateSeries(...)
    ]);
```

각각의 요청을 순차적으로 기다리지 않고 동시에 진행함으로써 화면 구성에 필요한 전체 대기시간을 줄이는 구조입니다.

관련 구현: [Feature2MockPage.tsx](frontend/src/pages/Feature2MockPage.tsx)

#### Backend Reactive Composition

Spring에서는 독립적인 금융 데이터 조회 결과를 Reactor의 Mono.zip을 통해 조합합니다.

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

외부 API 및 FastAPI와의 통신은 WebClient 기반 논블로킹 체인으로 구성했습니다.

관련 구현: [Feature2CardService.java](backend/src/main/java/com/qaima/service/feature2/Feature2CardService.java)

---

### 2. Blocking I/O Isolation & Transaction Management

#### Problem

Spring WebFlux를 사용하더라도 JPA와 JDBC는 기본적으로 블로킹 방식으로 동작합니다.

초기 구현에서는 JPA 기반 조회를 리액티브 흐름에 직접 결합하는 과정에서 이벤트 루프의 블로킹 문제와 트랜잭션 실행 시점의 불일치를 발견했습니다.

Mono를 반환하는 메서드의 실행 시점과 실제 JPA 작업이 수행되는 구독 시점이 다르기 때문에 기존 명령형 트랜잭션 방식으로는 의도한 트랜잭션 경계를 보장하기 어려웠습니다.

#### Design Alternatives

| Architecture | Advantages | Trade-offs |
|---|---|---|
| Spring MVC + JPA | 단순한 실행 모델과 기존 ORM 활용 | 블로킹 외부 I/O 대기 중 스레드 점유 |
| WebFlux + R2DBC | 데이터베이스까지 리액티브 흐름 구성 가능 | 기존 영속 계층 변경 및 학습 비용 |
| WebFlux + JPA | 기존 ORM 유지 및 논블로킹 HTTP 통신 | 블로킹 작업 격리와 트랜잭션 경계 관리 필요 |

프로젝트의 개발 기간과 기존 JPA 기반 데이터 모델을 고려하여 WebFlux와 JPA를 함께 사용하는 방식을 선택했습니다.

#### Solution

JPA 및 기타 블로킹 작업을 별도의 boundedElastic 스케줄러에서 실행하도록 공통 유틸리티를 구성했습니다.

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

트랜잭션이 필요한 복수의 데이터베이스 작업은 하나의 블로킹 실행 단위에서 TransactionTemplate 또는 동기 트랜잭션 메서드를 활용하도록 설계했습니다.

```java
return Blocking.call(() ->
    transactionTemplate.execute(status -> {
        // Atomic database operations
        return result;
    })
);
```

블로킹 작업을 격리하면서 외부 HTTP 및 리액티브 캐시 접근은 가능한 범위에서 논블로킹 흐름으로 유지했습니다.

이 구조는 데이터베이스까지 완전히 논블로킹으로 전환한 시스템이 아니라, 블로킹 작업과 논블로킹 작업의 실행 경계를 구분한 혼합형 리액티브 아키텍처입니다.

[상세 WebFlux 및 Blocking 작업 정책](policy/bounded.md)

---

### 3. Performance Benchmark

#### Experiment

Feature 2의 요청 병렬화 효과를 확인하기 위해 실제 API 응답시간을 측정하고, 측정값을 기반으로 순차 실행과 병렬 실행을 비교했습니다.

#### Experimental Setup

| Item | Configuration |
|---|---|
| 대상 종목 | 삼성전자(005930) |
| 대상 API | Feature 2 내부 API 12개 |
| 개별 API 측정 | API별 5회, 총 60회 |
| Mock Delay | 각 API의 실측 평균 응답시간 |
| 순차 실행 | 3회 |
| 병렬 실행 | 3회 |

#### Individual API Latency

| API | Average Latency |
|---|---:|
| Macro Rates Series | 1,467.4ms |
| Macro Rates | 1,397.0ms |
| Related Stocks | 295.0ms |
| Stock Lookup | 48.7ms |
| Other APIs | 약 8~25ms |

#### Benchmark Result

| Metric | Result |
|---|---:|
| 전체 API 평균 지연시간 합계 | 3,339.7ms |
| 가장 느린 API의 평균 지연시간 | 1,467.4ms |
| Mock 병렬 실행 처리시간 감소율 | **56.3%** |

![Feature 2 내부 API 12개의 순차·병렬 실행 비교 실험 결과](docs/media/parallel-benchmark.png)

▶ [성능 비교 실험 발표 영상 10:23](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=623s)

독립적인 요청을 동시 처리하면 이상적으로는 각 요청의 지연시간 합계가 아닌 가장 오래 걸리는 요청의 지연시간에 가까워집니다.

실험 결과에서도 실제 API의 평균 지연시간을 기반으로 구성한 Mock 환경에서 요청 병렬화를 통해 전체 처리시간이 56.3% 감소했습니다.

#### Limitations

- 실제 API 측정값을 활용한 Mock 기반 요청 병렬화 실험입니다.
- 실제 운영 환경의 End-to-End 응답시간 개선율을 의미하지 않습니다.
- Spring MVC와 Spring WebFlux 자체의 서버 처리 성능을 직접 비교한 실험은 아닙니다.
- 서버 처리량, CPU·메모리 사용량, Tail Latency에 대한 별도의 부하 검증이 필요합니다.

---

### 4. External API Failure Isolation

#### Problem

QAIMA는 여러 외부 금융 데이터 제공처와 분석 서버를 활용합니다.

특정 외부 API의 응답 지연 또는 장애가 전체 금융 분석 요청의 실패로 이어질 가능성이 존재합니다.

#### Solution

데이터 제공처별 클라이언트를 분리하고, 외부 조회 실패 시 대체 가능한 데이터 제공처 또는 기존 저장 데이터를 활용할 수 있도록 Fallback 구조를 설계했습니다.

```mermaid
flowchart TD
    Request[Financial Data Request] --> DB[(MySQL)]
    DB --> Check{Data Available and Valid?}

    Check -->|Yes| Response[Return Data]
    Check -->|No| KIS[KIS API]

    KIS -->|Success| Save[Store Missing Data]
    KIS -->|Failure| Marketstack[Marketstack API]

    Marketstack -->|Success| Save
    Marketstack -->|Failure| Degraded[Existing Data or Error Response]

    Save --> Response
    Degraded --> Response
```

데이터 종류와 조회 경로에 따라 실제 Fallback 순서 및 데이터 제공처는 달라질 수 있습니다.

보조 데이터 조회 실패 시 가능한 분석 결과를 유지하고, 핵심 분석을 수행할 수 없는 경우 명시적인 오류 응답을 반환하는 방향으로 설계했습니다.

또한 QA 과정에서 백엔드가 정상적으로 분석을 완료하더라도 프론트엔드 Promise.all의 fail-fast 특성으로 인해 보조 API의 실패가 전체 화면의 실패로 전파될 수 있음을 확인했습니다.

이를 통해 장애 격리는 개별 서버에만 적용되는 정책이 아니라 프론트엔드의 결과 조립 과정까지 고려해야 한다는 점을 확인했습니다.

[Feature 2 브라우저 장애 검증 기록](frontend/tests/browser-feature2-server.md)

---

### 5. Financial Data Pipeline & On-demand Backfill

QAIMA는 외부 금융 데이터를 정기적으로 수집하는 배치 작업과 사용자 요청에 따라 필요한 데이터를 보강하는 조회 기반 Backfill 구조를 함께 사용합니다.

```mermaid
flowchart LR
    Providers[Financial Data Providers] --> Batch[Scheduled Batch]
    Batch --> Transform[Data Normalization]
    Transform --> MySQL[(MySQL)]

    User[User Request] --> Service[Financial Data Service]
    Service --> MySQL
    Service --> Check{Missing or Stale Data?}
    Check -->|Yes| Providers
    Check -->|No| Result[Analysis Input]
    MySQL --> Result
```

<details>
<summary><b>수집 데이터 · 처리 과정 · 데이터 제공처 펼치기</b></summary>

**Data Collection**

- 종목 마스터 및 거래소 정보
- 주가 OHLCV
- 시장·산업 지수
- 재무제표
- 발행주식수
- 공매도
- 투자자별 매매 동향
- 금리 및 환율
- 금융 뉴스

**Data Processing**

- 데이터 제공처별 응답 형식 정규화
- 종목 코드 및 거래소 매핑
- 데이터 중복 방지
- UPSERT 기반 적재
- 조회 기간 및 데이터 최신성 검사
- 누락 데이터 보강
- 데이터 출처 및 품질 경고 관리

**Data Sources**

| Source | Data |
|---|---|
| KIS Open API | 국내외 주가, 종목 정보, 산업지수, 투자자 수급 |
| Marketstack | 해외 금융 시장 데이터 및 가격 조회 Fallback |
| OpenDART | 국내 기업 공시, 재무제표 및 발행주식수 관련 데이터 |
| KRX | 국내 공매도 데이터 |
| BOK ECOS | 국내 금리 및 거시경제 지표 |
| FRED | 미국 금리 및 거시경제 지표 |
| Yahoo Finance | 포트폴리오 분석용 가격 및 수정종가 |
| SEC / FINRA | 미국 기업 및 시장 관련 데이터 |
| News APIs | 기업 관련 금융 뉴스 |

</details>

---

### 6. Financial Data Integrity

금융 데이터를 활용한 분석에서는 데이터 종류에 따라 서로 다른 기록 주기와 공개 시점을 고려해야 합니다.

주가는 거래일 단위로 기록되지만 재무제표는 분기·연간 단위로 작성되며, 실제 이용 가능한 시점은 결산일이 아닌 공시 접수일에 따라 달라집니다.

#### Valuation

시장 가격과 재무제표 데이터를 결합하여 밸류에이션 지표를 동적으로 계산합니다.

$$
PER = \frac{Price}{EPS}
$$

$$
PBR = \frac{Price}{BPS}
$$

이 과정에서 다음 요소의 정합성을 고려합니다.

- 연결·별도 재무제표 구분
- 공시된 기본주당이익과 추정 EPS의 차이
- 지배주주 귀속 순이익 및 자기자본
- 보통주와 우선주를 포함한 주식수 산정 정책
- 주가 기준일과 재무제표 공시 시점

확인되지 않은 재무 정보는 임의 추정값으로 채우지 않고 미보유 상태로 처리합니다.

---

### 7. Portfolio Optimization Engine

포트폴리오 분석은 Spring Boot에서 금융 데이터를 조립하고 FastAPI에서 수치 계산을 수행하는 구조로 분리했습니다.

```mermaid
flowchart TD
    A[Portfolio Holdings] --> B[Spring Data Assembly]

    B --> C[Stock Price Series]
    B --> D[Benchmark Series]
    B --> E[Risk-free Rate]
    B --> F[Investor Risk Profile]

    C --> G[FastAPI Analysis]
    D --> G
    E --> G
    F --> G

    G --> H[Return Normalization]
    H --> I[Expected Return Estimation]
    H --> J[Covariance Estimation]

    I --> K[Constrained Optimization]
    J --> K

    K --> L[Efficient Frontier]
    K --> M[Optimal Portfolios]
    K --> N[Risk Contribution]

    L --> O[Analysis Report]
    M --> O
    N --> O
```

<details>
<summary><b>기대수익률과 최적화 목적함수 펼치기</b></summary>

**Expected Return**

CAPM을 기반으로 시장 위험에 대한 민감도와 무위험수익률을 반영합니다.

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

최적화 과정에는 투자 비중 합계, 개별 자산 비중 상한, 현금 비중 및 사용자 위험 성향 등의 제약조건을 적용합니다.

또한 가격 데이터의 공통 거래일, 결측률, 표본 수를 검증하여 분석 입력의 일관성을 확보하도록 구성했습니다.

---

### 8. AI Analysis Pipeline

QAIMA의 AI 분석은 정량 분석과 자연어 설명의 역할을 구분하여 구성했습니다.

```mermaid
flowchart LR
    Data[Financial Data] --> Quant[Quantitative Analysis]
    News[Financial News] --> Sentiment[Sentiment Model]

    Quant --> Context[Structured Analysis Results]
    Sentiment --> Context

    Context --> Explain[Natural Language Explanation]
    Explain --> Report[Analysis Report]
```

기업 재무 데이터, 기술적 지표, 포트폴리오 위험 등의 핵심 수치는 정량 계산 엔진에서 산출합니다.

금융 뉴스는 감성분석 모델을 통해 분석하고, 자연어 설명 기능은 구조화된 분석 결과를 사용자가 이해할 수 있는 형태로 전달합니다.

#### News Sentiment Model

카카오뱅크가 공개한 [KF-DeBERTa](https://huggingface.co/kakaobank/kf-deberta-base)를 두 단계로 파인튜닝해 로컬 추론 모델로 탑재했습니다.

| 단계 | 학습 데이터 | 설정 |
|---|---|---|
| 1차 | 공개 금융 감성 말뭉치 ([finance_sentiment_corpus](https://github.com/ukairia777/finance_sentiment_corpus)) | 학습 가이드 기준 lr 2e-5, 3 epoch |
| 2차 | QAIMA가 수집한 실제 금융 뉴스 948건 | lr 1e-5, 2 epoch, 학습 split만 oversampling |

2차 모델 검증 결과 (실제 뉴스 검증 세트 95건: 부정 16 · 중립 68 · 긍정 11)

| Accuracy | Macro F1 | 부정 F1 | 중립 F1 | 긍정 F1 |
|---:|---:|---:|---:|---:|
| 83.2% | 0.774 | 0.743 | 0.889 | 0.690 |

검증 세트가 작고 중립 비중이 높아 긍정·부정 클래스의 수치는 변동 폭이 클 수 있습니다. 학습 과정, 전처리, 사후 검증 기록은 [sentiment_lab](sentiment_lab/README.md)에 정리했습니다.

#### LLM Explanation

LLM은 계산된 수치와 데이터의 한계를 입력으로 받아 설명 문장만 작성합니다. 매수·매도·목표가·추천 비중 같은 직접 권고는 금지하며, 기본 제공자는 Gemini이고 OpenAI로 전환할 수 있습니다. → [LLM 설명 정책](policy/LLM_explain_policy.md)

자연어 설명이 실패하더라도 정량 분석 결과를 활용할 수 있도록 결정론적 설명과 부분 응답 정책을 구성했습니다.

---

### 9. Analysis Transaction & Credit Management

분석 요청은 사용자 인증, 크레딧 차감, 외부 분석 서버 호출, 결과 저장 등 여러 단계로 구성됩니다.

외부 HTTP 통신 전체를 하나의 장시간 데이터베이스 트랜잭션으로 구성하지 않고, 원자성이 필요한 데이터베이스 작업과 외부 분석 작업의 경계를 분리했습니다.

```mermaid
flowchart TD
    A[Analysis Request] --> B[Authentication]
    B --> C[Credit Deduction]
    C --> D[Data Assembly]
    D --> E[Analysis Engine]

    E -->|Success| F[Save Report]
    E -->|Failure| G[Credit Refund]

    F --> H[Return Analysis Result]
    G --> I[Return Error]
```

분석 실패 시 사용자에게 크레딧을 환불하고, 성공한 분석 결과는 사용자별 리포트로 저장합니다.

부분 실패와 저장 실패는 각각의 처리 정책에 따라 구분하며, 기존 QA 문서에는 확인된 예외 처리의 한계와 개선 과제를 기록했습니다.

---

### 10. Regulation-aware Report Design

QAIMA는 투자자문업 등록 없이 운영되는 서비스입니다. 자본시장법상 투자자문업은 등록이 필요한 반면, 불특정 다수를 대상으로 개별 상담 없이 정보를 제공하는 유사투자자문업은 신고로 운영할 수 있습니다.

이에 따라 분석 결과를 특정 사용자에게 매매를 권하는 조언이 아니라 **누구에게나 같은 기준으로 생성되는 분석 보고서** 형식으로 설계했습니다.

- 정량 수치는 코드에서 계산하고, LLM은 그 결과를 설명하는 역할로 제한
- 매수·매도·리밸런싱·목표가·추천 비중 표현 금지
- 사용자 투자 성향은 설명의 난이도와 위험 지표 해석에만 반영

▶ [발표 영상 6:28](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=388s) · [LLM 설명 정책](policy/LLM_explain_policy.md)

---

### 11. Authentication Security

| 항목 | 구현 |
|---|---|
| Access Token | 프론트엔드 메모리에만 보관 |
| Refresh Token | HttpOnly 쿠키로 전달, 서버에는 원문 대신 해시만 저장 |
| 토큰 재발급 | 재발급할 때마다 Refresh Token을 교체하는 Rotation 적용 |
| 비밀번호 | Spring Security BCrypt 단방향 해시 |

DB가 유출되더라도 Refresh Token과 비밀번호 원문은 복원할 수 없도록 했고, 탈취된 Refresh Token은 한 번 재발급되면 무효화됩니다.

▶ [발표 영상 5:26](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=326s) · [인증 정책](policy/auth_signup_login_policy_2026-05-23.md)

---

### 12. Market-hours Cache Policy

종목 랭킹은 장 마감 후에는 가격이 바뀌지 않으므로 다음 거래일 장 시작 전까지 캐시를 유지해 외부 API 호출을 없앴습니다. 장중에도 많은 사용자가 동시에 요청하면 외부 API가 병목이 될 수 있어 TTL 10초로 짧게 캐싱합니다.

| 시간대 | TTL |
|---|---|
| 장중 (08:30 ~ 18:00) | 10초 |
| 장 마감 후 · 주말 | 다음 거래일 08:25까지 |

▶ [발표 영상 4:32](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=272s) · [랭킹 캐시 정책](policy/policy_ranking_redis_cache.md)

---

## Database Design

![ERD](docs/erd/overview.svg)

금융 데이터, 사용자 데이터, 분석 결과를 관계형 데이터베이스로 구성했습니다.

주요 도메인은 다음과 같습니다.

| Domain | Responsibility |
|---|---|
| Stock & Exchange | 종목 및 거래소 정보 |
| Price & Indicator | 주가 시계열 및 기술적 지표 |
| Financial | 재무제표 및 시장 스냅샷 |
| Industry | 산업 분류 및 산업지수 |
| Market Data | 공매도, 투자자 수급, 금리, 환율 |
| User & Auth | 사용자, 인증 및 세션 |
| Portfolio | 사용자 포트폴리오 구성 |
| Report | 분석 결과 및 리포트 |
| Credit | 크레딧 잔액 및 거래 이력 |

데이터베이스 스키마 변경은 Flyway를 통해 버전 관리합니다.

[전체 ERD](docs/erd/overview.svg)

---

## Tech Stack

| Category | Technology |
|---|---|
| Language | Java 17, Python, TypeScript, SQL |
| Backend | Spring Boot 3.2.5, Spring WebFlux, Spring Data JPA |
| Analysis | FastAPI, NumPy, Pandas, SciPy |
| ML / NLP | PyTorch, Hugging Face Transformers, KF-DeBERTa |
| LLM | Gemini (기본), OpenAI |
| Frontend | React, TypeScript, Vite |
| Database | MySQL, H2 |
| Cache | Redis, ReactiveRedisTemplate |
| Security | Spring Security, JWT, OAuth2 |
| Database Migration | Flyway |
| HTTP Client | WebClient |
| API Documentation | Swagger, OpenAPI |
| Version Control | Git, GitHub |

---

## Testing & Verification

프로젝트의 기능 및 데이터 처리 경로를 검증하기 위해 단위 테스트, API 테스트, 브라우저 통합 검증을 수행했습니다.

주요 검증 대상은 다음과 같습니다.

- 금융 데이터 조회 및 Fallback
- 기술적 지표 계산
- 재무 데이터 처리
- 포트폴리오 기대수익률 및 위험 계산
- 포트폴리오 최적화 제약조건
- 인증 및 사용자 권한
- 크레딧 차감과 환불
- 외부 API 장애 및 부분 실패
- 분석 리포트 저장
- 브라우저 렌더링 및 PDF 다운로드

2026-09-28 기준으로 장애·Fallback 중심의 통합 QA를 30개 묶음, **632개 시나리오**로 실행했습니다. 481개가 통과했고, 실패한 151개는 재현 조건과 원인을 결함으로 기록했습니다. 실패 사례에는 부분 실패 경고 누락, 장애 시 크레딧 환불 누락, 저장 리포트 표시 오류 등이 포함됩니다.

확인된 결함과 미검증 범위는 별도의 QA 문서에 기록합니다.

- [Verification](docs/verification.md)
- [Findings](docs/findings.md)
- [QA Progress](tests/QA_PROGRESS_2026-09-28.md)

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

---

## Getting Started

QAIMA를 로컬에서 실행하기 위해서는 다음 환경이 필요합니다.

- Java 17
- Python
- Node.js
- MySQL
- Redis

```bash
git clone https://github.com/joony0905/QAIMA.git
cd QAIMA
```

실행에는 별도로 확보한 금융 데이터와 로컬 환경 설정이 필요합니다. 자세한 절차는 [로컬 실행 안내](docs/local-setup.md)를 참고하세요.

외부 금융 API 인증키, 데이터베이스 비밀번호, 사용자 인증 정보 등 민감정보는 저장소에 포함하지 않습니다.

---

## Documentation

### System Design

- [System Architecture](docs/architecture.md)
- [Entity Relationship Diagram](docs/erd/overview.svg)
- [Feature Specifications](docs/features.md)

### Engineering Policies

- [WebFlux & Blocking I/O Policy](policy/bounded.md)
- [Feature Analysis Flow Policy](policy/Feature_analysis_user_flow_policy.md)
- [Feature Data Structure Policy](policy/Feature_data_structure_policy.md)

### Research & Verification

- [QAIMA 연구개발노트](https://app.notion.com/p/3eb9bf21767a809f8d8ac66344762409)
- [시스템 명세](https://app.notion.com/p/3909bf21767a80efa350d82764e0a367)
- [기능 요구사항](https://app.notion.com/p/3909bf21767a80f783c3ea13a1223584)
- [비기능 요구사항](https://app.notion.com/p/3909bf21767a80f7ab41c24c66053b12)
- [Verification Report](docs/verification.md)

### Engineering Articles

- [Dear Fintech 기술 블로그](https://joonycoding.tistory.com)

---

## Team & Contributions

경북대학교 소프트웨어학과 졸업프로젝트 · 개발 기간 2025.09.15 ~ 2026.06.30 · 시험 운영 2026.07.01 ~ 2026.08.31

### [송예준](https://github.com/joony0905) · Team Lead / Backend

- 프로젝트 기획 및 총괄, 시스템 아키텍처 설계
- 백엔드 비동기 처리 구조 및 WebFlux·JPA Blocking I/O 경계 설계
- Spring Boot와 FastAPI 간 분석 서비스 연동
- 금융 데이터 수집·정제·분석·시각화 및 외부 API Fallback 구조 구현
- 포트폴리오 분석 시스템 설계
- 프론트엔드 개발 및 UI/UX 설계
- DB 설계·구현, AWS 배포 및 운영

### 이은규 · Backend

- 금융 데이터 수집·정제
- 종목 검색 기능 구현
- 회원가입 및 로그인 설계·구현
- 관심 목록 구현
- 금융 용어 사전 시스템 구현
- DB 설계·구현
- 크레딧 기능 구현

### 곽성현 · Frontend

- UI/UX 설계
- 페이지 및 공통 컴포넌트 제작

---

## Disclaimer

QAIMA는 금융 데이터 처리, 정량 분석 및 소프트웨어 엔지니어링을 연구하기 위해 개발한 졸업프로젝트입니다.

본 서비스의 분석 결과는 투자 수익을 보장하지 않으며, 실제 투자 자문을 목적으로 하지 않습니다.