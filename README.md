<div align="center">

**한국어** · [English](README.en.md)

# QAIMA

**Quantitative Automated Investment Managed Assistant**

흩어진 금융 데이터를 한곳에 모아 **종목 · 시장 환경 · 포트폴리오 위험**을 분석하는 투자 분석 플랫폼

[▶ 시연 영상](https://www.youtube.com/watch?v=0Dcm3MYKPsI) · [기술 상세](docs/engineering.md) · [어려웠던 점과 배운 점](docs/retrospective.md) · [ERD](docs/erd/overview.svg) · [로컬 실행](docs/local-setup.md)

3인 팀 · 2025.09 ~ 2026.06

~~stockpt.ai.kr 배포 · 운영 시험 (2026.07 ~ 2026.08)~~ → 현재 배포 중단

</div>

![QAIMA 주요 화면](docs/media/overview.gif)

## 한눈에 보기

| | |
|---|---|
| **문제** | 개인 투자자는 재무제표, 시장 데이터, 금리, 뉴스를 여러 곳에서 따로 찾아 해석해야 합니다 |
| **해결** | 9개 금융 데이터 소스를 통합하고, 정량 분석 결과를 시각화와 자연어 보고서로 제공합니다 |
| **기술** | Spring WebFlux · FastAPI · React · MySQL · Redis · KF-DeBERTa · AWS |

## 핵심 성과

| 영역 | 내용 | |
|---|---|---|
| 응답 속도 | 내부 API 12개를 병렬화해 **순차 3,356ms → 병렬 1,468ms**. 가장 느린 API(1,467ms) 수준까지 단축 (실측 지연 기반 Mock 실험) | [상세](docs/engineering.md#3-performance-benchmark) |
| 데이터 통합 | 금융 데이터 소스 **9개**를 하나의 파이프라인으로 연결, 정기 배치와 요청 시 Backfill로 적재, MySQL **47개 테이블**을 Flyway로 버전 관리 | [상세](docs/engineering.md#5-financial-data-pipeline--on-demand-backfill) |
| 장애 대응 | 외부 API가 실패해도 분석을 이어가는 Fallback과 부분 성공 구조, 분석 실패 시 크레딧 자동 환불 | [상세](docs/engineering.md#4-external-api-failure-isolation) |
| AI | 금융 뉴스 감성 모델을 직접 파인튜닝해 기사별 LLM 호출을 대체, 실제 뉴스 기준 **Macro F1 0.774** | [상세](sentiment_lab/README.md) |

---

## 주요 기능

### 1. 종목 분석 · 기업 내부 요인

가격 차트와 기술적 지표(EMA · Bollinger Bands · Stochastic), 재무제표와 밸류에이션(PER · PBR · ROE)을 분석하고 결과를 자연어 리포트로 설명합니다.

![분석 기간 선택 → 분석 실행 → 시각화 결과와 자연어 리포트](docs/media/stock-analysis-report.gif)

▶ 시연: [종목 검색 3:30](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=210s) · [재무제표 3:50](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=230s) · [분석 결과 6:50](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=410s)

### 2. 시장 분석 · 외부 요인

산업지수와 유사 종목, 금리 · 환율 · 국채금리, 외국인·기관 수급, 공매도, 뉴스 감성을 종합해 시장 환경이 종목에 미치는 영향을 설명합니다.

![종목 관련 산업지수와 거시 지표 추이](docs/media/industry-index.gif)

▶ 시연: [외부 요인 7:23](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=443s) · [수급·종합 리포트 9:16](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=556s) · [유사 종목 9:19](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=559s) · [뉴스 감성 모델 9:41](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=581s)

### 3. 포트폴리오 분석 · 위험 구조

현대 포트폴리오 이론과 CAPM으로 보유 종목의 변동성, 상관관계, 위험 기여도를 분석합니다. 증권특성선(SCL)과 증권시장선(SML)으로 종목별 시장 민감도와 기대수익률을 진단하고, 투자 성향에 맞는 효율적 프론티어와 자산배분을 비교합니다.

![포트폴리오 분석 → 변동성 기반 분석 → 관측 탭과 효율적 프론티어](docs/media/portfolio-analysis.gif)

▶ 시연: [포트폴리오 구성 10:55](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=655s) · [투자 성향 설정 10:59](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=659s) · [SCL·SML 진단 12:14](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=734s) · [효율적 프론티어 12:15](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=735s)

### 4. 금융 용어 사전 · 공통 기능

분석 화면의 금융 용어를 사전과 연결하고, 로그인(JWT · OAuth2), 크레딧 차감·환불, 리포트 저장과 PDF 다운로드를 제공합니다.

▶ 시연: [용어 사전 3:17](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=197s) · [로그인과 분석 실행 4:03](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=243s)

---

## 아키텍처

![System Architecture](docs/System_architecture.png)

| 구성 | 역할 |
|---|---|
| React | 화면, 금융 데이터 시각화, 독립 요청 동시 실행 |
| Spring Boot (WebFlux) | 인증, 금융 데이터 조회, 분석 요청 조립과 크레딧 처리 |
| FastAPI | 정량 분석, 포트폴리오 최적화, 뉴스 감성분석, LLM 설명 |
| MySQL · Redis | 금융 시계열·재무·사용자 데이터 저장, 조회 결과 캐싱 |
| Python Batch | 외부 금융 데이터 정기 수집과 적재 |

## 기술적 의사결정

| 주제 | 핵심 내용 |
|---|---|
| [다계층 비동기 구조](docs/engineering.md#1-multi-layer-asynchronous-architecture) | Promise.all → WebFlux → WebClient로 독립 조회를 동시에 실행 |
| [Blocking I/O 격리](docs/engineering.md#2-blocking-io-isolation--transaction-management) | JPA 작업은 boundedElastic으로 분리하고, 트랜잭션은 한 실행 단위로 묶음 |
| [외부 API 장애 격리](docs/engineering.md#4-external-api-failure-isolation) | DB → KIS → Marketstack 순 Fallback, Error·Warning 코드로 기능 실패와 데이터 누락을 구분 |
| [데이터 파이프라인](docs/engineering.md#5-financial-data-pipeline--on-demand-backfill) | 정기 배치와 요청 시 누락 데이터 Backfill, UPSERT 적재 |
| [재무 데이터 정합성](docs/engineering.md#6-financial-data-integrity) | 공시 접수일 기준으로 사용하고, 확인되지 않은 재무 정보는 추정하지 않음 |
| [포트폴리오 최적화](docs/engineering.md#7-portfolio-optimization-engine) | CAPM 기대수익률, 최소분산·최대샤프·효용 최적 포트폴리오 |
| [AI 분석](docs/engineering.md#8-ai-analysis-pipeline) | 수치는 코드로 계산하고 LLM은 설명만 작성, 감성분석은 로컬 모델 |
| [분석 트랜잭션·크레딧](docs/engineering.md#9-analysis-transaction--credit-management) | DB 트랜잭션과 외부 분석 호출의 경계를 분리, 실패 시 환불 |
| [규제를 고려한 보고서 설계](docs/engineering.md#10-regulation-aware-report-design) | 자본시장법상 투자자문에 해당하지 않도록 매매 권유 대신 보고서형 결과 제공 |
| [인증 보안](docs/engineering.md#11-authentication-security) | Refresh Token 해시 저장과 Rotation, HttpOnly 쿠키, BCrypt |
| [장중·장외 캐시](docs/engineering.md#12-market-hours-cache-policy) | 장중 TTL 10초, 장 마감 후에는 다음 거래일까지 캐시 |

## 어려웠던 점과 배운 점

| 겪은 문제 | 이렇게 해결했습니다 | 배운 점 |
|---|---|---|
| **WebFlux 실행 모델**<br>Mono를 여러 번 구독해 외부 API가 중복 호출되고, `@Transactional`이 실제 쿼리 시점과 어긋났습니다 | 재사용 Mono에 `.cache()`를 적용하고, JPA 작업은 boundedElastic과 TransactionTemplate으로 분리했습니다 | 비동기는 문법보다 **언제 실행되는지**를 먼저 이해해야 한다는 걸 알게 됐습니다 |
| **세 서버의 계약 불일치**<br>snake_case와 camelCase가 섞여 DTO 바인딩이 실패하고 FastAPI에서 422가 났습니다 | 레이어별 표기는 유지하고 경계에서만 변환하도록 정하고, 빈 값은 null 대신 예외로 처리했습니다 | 계약은 기능을 다 만든 뒤가 아니라 **처음에 정해야 하는 정책**이었습니다 |
| **시간축 불일치**<br>같은 일봉인데 차트마다 시간이 달라 동기화가 깨지고, UTC 변환으로 기간이 하루씩 밀렸습니다 | KST 거래일 key를 모든 차트가 공유하게 하고, 공통 시간축 정책을 만들었습니다 | 미리 정하지 못한 정책은 기능마다 **같은 오류로 반복해서** 돌아왔습니다 |
| **숨겨 둔 예외**<br>유사 종목 결과가 비어 있어 데이터 부족인 줄 알고 엉뚱한 곳을 찾았습니다 | 예외를 null로 삼키던 코드를 고치고(join fetch), 날짜 타입을 전 구간에서 통일했습니다 | 예외를 숨기면 원인이 다른 모습으로 나타납니다. 이후 **단계마다 검증 지점**을 남기고 있습니다 |
| **LLM 응답 불안정**<br>parse fail, timeout, 토큰 초과, 500 오류가 반복됐습니다 | 입력 스키마를 줄여 재시도하고 규칙 기반 설명을 대체 경로로 두었으며, 감성분석은 로컬 모델로 바꿨습니다 | 줄일 수 있는 외부 의존은 **직접 가져오는 게** 가장 확실했습니다 |
| **기능부터 만든 대가**<br>구조 없이 기능을 붙이자 기존 기능까지 흔들리고 병합 충돌이 반복됐습니다 | Feature 3은 책임 분리부터 설계했고, "컴파일·테스트 후 상세 PR" 규칙을 팀에 도입했습니다 | 빨리 가려다 오히려 느려졌습니다. **뼈대를 먼저 잡고 자주 맞춰 보는 것**이 먼저였습니다 |

프로젝트를 마무리하면서, 기능을 하나씩 만드는 것보다 모든 기능이 같은 흐름과 계약 안에서 연결되는 것이 훨씬 중요하다는 걸 느꼈습니다. 배포 역시 끝이 아니라 또 다른 시작이었고, 앞으로는 구현 단계부터 유지보수와 운영을 함께 고려하려 합니다.

더 자세한 과정은 [어려웠던 점과 배운 점](docs/retrospective.md)에 정리했습니다.

## 기술 스택

| 영역 | 기술 |
|---|---|
| Backend | Java 17, Spring Boot 3.2.5, Spring WebFlux, Spring Data JPA, Spring Security (JWT, OAuth2), Flyway |
| Analysis | Python, FastAPI, NumPy, Pandas, SciPy |
| ML · LLM | PyTorch, Hugging Face Transformers, KF-DeBERTa, Gemini, OpenAI |
| Frontend | React, TypeScript, Vite |
| Data · Infra | MySQL, Redis, AWS |

---

## 팀

| 이름 | 역할 | 담당 |
|---|---|---|
| [송예준](https://github.com/joony0905) | 팀장 · 백엔드 | 기획·총괄, 시스템 설계, 비동기 구조·Fallback·포트폴리오 분석 설계, 백엔드·프론트엔드, 금융 데이터 수집·분석·시각화, DB, AWS 배포 및 운영 |
| 이은규 | 백엔드 | 금융 데이터 수집·정제, 종목 검색, 회원가입·로그인, 관심 목록, 금융 용어 사전, DB, 크레딧 |
| 곽성현 | 프론트엔드 | UI/UX 설계, 페이지 및 공통 컴포넌트 제작 |

## 문서

- **명세·설계**: [요구사항·기능·비기능 명세](https://atlantic-patch-55e.notion.site/Requirement-372c4ddb13128164ab7cc6a92b47833a) · [시스템 명세](https://app.notion.com/p/3909bf21767a80efa350d82764e0a367) · [디자인 (Figma)](https://www.figma.com/design/r66MrSuebxKz9MSil5P1uM/%EC%A1%B8%ED%94%84-%EA%B3%BD%EC%84%B1%ED%98%84?node-id=0-1) · [시스템 아키텍처](docs/architecture.md) · [Spring 내부 구조](docs/Spring_architecture.png) · [기능 명세](docs/features.md)
- **API·DB**: [API 명세 (Swagger)](docs/api/index.html) · [OpenAPI JSON](docs/api/openapi.json) · [ERD 안내](docs/erd/README.md) · [전체 ERD](docs/erd/full.svg) · [Flyway 마이그레이션](backend/src/main/resources/db/migration)
- **기술 문서**: [기술 상세](docs/engineering.md) · [어려웠던 점과 배운 점](docs/retrospective.md) · [예외처리 코드표 (Error·Warning)](https://atlantic-patch-55e.notion.site/Error_Warning-372c4ddb13128168bb09cf872b74535d)
- **정책**: [공개 정책 문서](https://brainy-aunt-af7.notion.site/QAIMA-3909bf21767a8059b134f315baf74c71) · [정책 인덱스](policy/README.md) · [WebFlux·Blocking I/O](policy/bounded.md) · [분석 흐름](policy/Feature_analysis_user_flow_policy.md) · [데이터 구조](policy/Feature_data_structure_policy.md) · [LLM 설명](policy/LLM_explain_policy.md) · [캐시](policy/cache_policy.md) · [ETL](policy/ETL_POLICY.md)
- **검증**: [검증 보고서](docs/verification.md) · [요구사항 추적표](docs/traceability.md) · [결함 기록](docs/findings.md) · [QA 인덱스](tests/README.md) · [QA 진행 기록](tests/QA_PROGRESS_2026-09-28.md) · [장애·Fallback 검증](tests/FALLBACK_QA_HANDOFF.md)
- **모듈별 안내**: [frontend](frontend/README.md) · [backend](backend/README.md) · [analysis](analysis/README.md) · [batch](batch/README.md) · [sentiment_lab](sentiment_lab/README.md)
- **기록**: [연구개발노트](https://app.notion.com/p/3eb9bf21767a809f8d8ac66344762409)

## 실행

```bash
git clone https://github.com/joony0905/QAIMA.git
```

Java 17, Python, Node.js, MySQL, Redis가 필요합니다. 실행 절차는 [로컬 실행 안내](docs/local-setup.md)를 참고하세요. API 인증키와 비밀번호 등 민감정보는 저장소에 포함하지 않습니다.

---

> 프로젝트 코드는 [Apache License 2.0](LICENSE)을 따르며, 외부 금융 데이터와 모델, 학습 자료의 이용 조건은 각 제공처의 정책을 따릅니다.
>
> QAIMA는 금융 데이터 처리, 정량 분석, 소프트웨어 엔지니어링을 연구하기 위해 개발한 졸업프로젝트입니다. 분석 결과는 투자 수익을 보장하지 않으며 투자 자문을 목적으로 하지 않습니다.
