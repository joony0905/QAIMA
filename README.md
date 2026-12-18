<div align="center">

# QAIMA

**Quantitative Automated Investment Managed Assistant**

흩어진 금융 데이터를 한곳에 모아 **종목 · 시장 환경 · 포트폴리오 위험**을 분석하는 투자 분석 플랫폼

[▶ 시연 영상](https://www.youtube.com/watch?v=0Dcm3MYKPsI) · [기술 상세](docs/engineering.md) · [어려웠던 점과 배운 점](docs/retrospective.md) · [ERD](docs/erd/overview.svg) · [로컬 실행](docs/local-setup.md)

경북대학교 소프트웨어학과 졸업프로젝트 · 3인 팀 · 2025.09 ~ 2026.06

~~stockpt.ai.kr 배포 · 운영 시험 (2026.07 ~ 2026.08)~~ → 현재 배포 중단

</div>

![QAIMA 주요 화면](docs/media/overview.gif)

## 한눈에 보기

| | |
|---|---|
| **문제** | 개인 투자자는 재무제표, 시장 데이터, 금리, 뉴스를 여러 곳에서 따로 찾아 해석해야 합니다 |
| **해결** | 9개 금융 데이터 소스를 통합하고, 정량 분석 결과를 시각화와 자연어 보고서로 제공합니다 |
| **내 역할** | 팀장 / 백엔드 · 기획, 시스템 설계, 백엔드·프론트엔드, 금융 데이터 파이프라인, DB, AWS 배포 |
| **기술** | Spring WebFlux · FastAPI · React · MySQL · Redis · KF-DeBERTa · Gemini |

## 핵심 성과

| 영역 | 내용 | |
|---|---|---|
| 응답 속도 | 내부 API 12개를 병렬화해 **순차 3,356ms → 병렬 1,468ms**. 가장 느린 API(1,467ms) 수준까지 단축 (실측 지연 기반 Mock 실험) | [상세](docs/engineering.md#3-performance-benchmark) |
| 데이터 통합 | 금융 데이터 소스 **9개**를 하나의 파이프라인으로 연결, MySQL **47개 테이블**(Flyway 51개 버전), 산업코드 **약 1,600개** 수작업 매핑 | [상세](docs/engineering.md#5-financial-data-pipeline--on-demand-backfill) |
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

현대 포트폴리오 이론과 CAPM으로 보유 종목의 변동성, 상관관계, 위험 기여도를 분석하고 투자 성향에 맞는 효율적 투자선과 자산배분을 비교합니다.

![포트폴리오 분석 → 변동성 기반 분석 → 관측 탭과 효율적 투자선](docs/media/portfolio-analysis.gif)

▶ 시연: [포트폴리오 구성 10:55](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=655s) · [투자 성향 설정 10:59](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=659s) · [효율적 투자선 12:13](https://www.youtube.com/watch?v=0Dcm3MYKPsI&t=733s)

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
| [외부 API 장애 격리](docs/engineering.md#4-external-api-failure-isolation) | DB → KIS → Marketstack 순 Fallback, 보조 데이터 실패는 경고로 처리 |
| [데이터 파이프라인](docs/engineering.md#5-financial-data-pipeline--on-demand-backfill) | 정기 배치와 요청 시 누락 데이터 Backfill, UPSERT 적재 |
| [재무 데이터 정합성](docs/engineering.md#6-financial-data-integrity) | 공시 접수일 기준으로 사용하고, 확인되지 않은 재무 정보는 추정하지 않음 |
| [포트폴리오 최적화](docs/engineering.md#7-portfolio-optimization-engine) | CAPM 기대수익률, 최소분산·최대샤프·효용 최적 포트폴리오 |
| [AI 분석](docs/engineering.md#8-ai-analysis-pipeline) | 수치는 코드로 계산하고 LLM은 설명만 작성, 감성분석은 로컬 모델 |
| [분석 트랜잭션·크레딧](docs/engineering.md#9-analysis-transaction--credit-management) | DB 트랜잭션과 외부 분석 호출의 경계를 분리, 실패 시 환불 |
| [규제를 고려한 보고서 설계](docs/engineering.md#10-regulation-aware-report-design) | 자본시장법상 투자자문에 해당하지 않도록 매매 권유 대신 보고서형 결과 제공 |
| [인증 보안](docs/engineering.md#11-authentication-security) | Refresh Token 해시 저장과 Rotation, HttpOnly 쿠키, BCrypt |
| [장중·장외 캐시](docs/engineering.md#12-market-hours-cache-policy) | 장중 TTL 10초, 장 마감 후에는 다음 거래일까지 캐시 |

## 어려웠던 점과 배운 점

| 어려웠던 점 | 해결 | 배운 점 |
|---|---|---|
| **WebFlux 실행 모델**<br>Mono 중복 구독으로 외부 API 중복 호출, `@Transactional`이 구독 시점과 어긋남 | `.cache()`로 중복 구독 차단, JPA는 boundedElastic + TransactionTemplate으로 격리 | 비동기는 문법보다 **언제 실행되는지**를 먼저 이해해야 했다 |
| **세 레이어의 계약 불일치**<br>snake/camel 혼용으로 DTO 바인딩 실패, FastAPI 422 | 레이어별 관례 유지 + 경계에서만 변환, silent null 금지 | 작은 필드 하나가 전체 흐름을 멈춘다. 계약은 **처음에 정할 정책**이었다 |
| **시간축 불일치**<br>같은 일봉인데 차트마다 timestamp가 달라 동기화 실패, UTC 변환으로 하루 밀림 | KST 거래일 key를 차트들이 공유, 공통 시간축 정책 도입 | 미리 정하지 못한 정책은 기능마다 **같은 오류로 반복**됐다 |
| **숨겨진 예외**<br>유사 종목 결과가 비어 있는데 원인이 보이지 않음 | LAZY 로딩 예외를 삼키던 코드 수정(join fetch), 날짜 타입 일관 유지 | 예외를 숨기면 원인이 데이터 부족처럼 **왜곡**된다. 단계별 검증 지점이 필요하다 |
| **LLM 응답 불안정**<br>parse fail, timeout, 토큰 초과, 500 오류 반복 | 스키마 축소와 축약 재시도, 결정론적 설명 Fallback, 감성분석은 로컬 모델로 전환 | 외부 의존을 줄일 수 있는 부분은 **직접 가져오는 것**이 답이었다 |
| **기능 먼저 만든 대가**<br>구조 없이 기능을 붙이자 기존 기능까지 불안정, 병합 충돌 반복 | Feature 3은 책임 분리부터 설계, "컴파일·테스트 후 상세 PR" git 정책 | 빨리 가려다 오히려 느려졌다. **뼈대와 소통**이 먼저다 |

> 프로젝트를 마무리하며 기능을 하나씩 구현하는 것보다 전체 기능이 같은 흐름과 계약 안에서 연결되는 것이 훨씬 중요하다는 것을 느꼈습니다. 배포는 끝이 아니라 또 다른 시작점이었고, 앞으로는 구현 단계부터 유지보수성과 운영 흐름을 함께 고려하려 합니다.

사례별 문제 → 원인 → 해결 → 배운 점과 근거(연구개발노트 쪽수, PR)는 [어려웠던 점과 배운 점 전체](docs/retrospective.md)에 정리했습니다.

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

- **설계**: [기술 상세](docs/engineering.md) · [어려웠던 점과 배운 점](docs/retrospective.md) · [시스템 아키텍처](docs/architecture.md) · [기능 명세](docs/features.md) · [ERD](docs/erd/overview.svg)
- **정책**: [WebFlux·Blocking I/O](policy/bounded.md) · [분석 흐름](policy/Feature_analysis_user_flow_policy.md) · [데이터 구조](policy/Feature_data_structure_policy.md) · [LLM 설명](policy/LLM_explain_policy.md)
- **검증**: [검증 보고서](docs/verification.md) · [결함 기록](docs/findings.md) · [QA 진행 기록](tests/QA_PROGRESS_2026-09-28.md) · [감성 모델 실험](sentiment_lab/README.md)
- **기록**: [연구개발노트](https://app.notion.com/p/3eb9bf21767a809f8d8ac66344762409) · [시스템 명세](https://app.notion.com/p/3909bf21767a80efa350d82764e0a367) · [Dear Fintech 기술 블로그](https://joonycoding.tistory.com)

## 실행

```bash
git clone https://github.com/joony0905/QAIMA.git
```

Java 17, Python, Node.js, MySQL, Redis가 필요합니다. 실행 절차는 [로컬 실행 안내](docs/local-setup.md)를 참고하세요. API 인증키와 비밀번호 등 민감정보는 저장소에 포함하지 않습니다.

---

> QAIMA는 금융 데이터 처리, 정량 분석, 소프트웨어 엔지니어링을 연구하기 위해 개발한 졸업프로젝트입니다. 분석 결과는 투자 수익을 보장하지 않으며 투자 자문을 목적으로 하지 않습니다.
