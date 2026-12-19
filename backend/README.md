# Spring Public API

Java 17, Spring Boot 3.2.5, Gradle wrapper 8.14. Windows에서 실행합니다.

## 책임과 구조

- `api/`: HTTP 계약·인증 사용자 전달·응답 조립.
- `service/`: 조회·분석 조립·크레딧·프로필·리포트·동기화.
- `external/`: FastAPI 및 금융·뉴스 제공처 클라이언트, 내부 DTO.
- `repository/`, `domain/`: JPA 영속화. WebFlux에서 블로킹 작업은 `Blocking` 유틸을 통해 분리하는 경로가 있습니다.
- `security/`, `config/`: JWT·refresh cookie·OAuth·권한·CORS·Redis·HTTP 클라이언트.
- `src/main/resources/db/migration/`: Flyway 이력.

기본 분석 경로는 Feature 1 `/api/v1/feature1/analyze`, Feature 2 `/api/v1/feature2/analyze`, Feature 3 `/api/v1/feature3/analysis`입니다. 내부 FastAPI 분석 경로는 각각 `/feature1/analysis`, `/feature2/analysis`, `/feature3/analysis`입니다. 저장 Swagger 123개 작업과 현재 Controller 매핑의 일치 검사는 통과했습니다.

## 로컬 실행

Windows PowerShell에서 `backend`로 이동한 후 환경 설정을 확인하고 실행합니다.

```powershell
.\gradlew.bat bootRun
```

설정은 `application.yml`, 프로필별 YAML, `application-secret.yml`에서 확인합니다. MySQL·Redis 및 WSL FastAPI 접근 경로가 필요합니다. 비밀값을 명령행이나 문서에 복사하지 않습니다. `QaimaApplication`은 `@EnableScheduling`을 사용하므로 기존 DB를 대상으로 실행하기 전에 scheduler·importer 활성 조건을 확인해야 합니다. 전체 앱 기동을 단위 테스트의 선행 조건으로 사용하지 않습니다.

Swagger UI와 문서의 경로는 `SecurityConfig`와 Springdoc 설정을 확인합니다. 보관된 명세는 `../docs/api/openapi.json`입니다. Swagger에 표시된다는 사실만으로 현재 데이터·외부 연동이 검증된 것은 아닙니다.

## 참고

리포트 조회에는 사용자별 7일 이전 리포트를 삭제하는 정리 로직이 있습니다. 공개 API와 관리자 적재 API를 같은 방식으로 일괄 실행하지 않습니다.
