# Spring Public API

[한국어](README.md) · **English**

Java 17, Spring Boot 3.2.5, Gradle wrapper 8.14. Runs on Windows.

## Responsibilities and Structure

- `api/`: HTTP contracts, passing the authenticated user, building responses.
- `service/`: Lookups, analysis assembly, credits, profiles, reports, sync.
- `external/`: Clients for FastAPI and the financial and news providers, internal DTOs.
- `repository/`, `domain/`: JPA persistence. Blocking work under WebFlux is isolated through the `Blocking` utility.
- `security/`, `config/`: JWT, refresh cookie, OAuth, permissions, CORS, Redis, HTTP clients.
- `src/main/resources/db/migration/`: Flyway history.

The main analysis endpoints are Feature 1 `/api/v1/feature1/analyze`, Feature 2 `/api/v1/feature2/analyze`, and Feature 3 `/api/v1/feature3/analysis`. The internal FastAPI analysis endpoints are `/feature1/analysis`, `/feature2/analysis`, and `/feature3/analysis`.

## Running Locally

In Windows PowerShell, go to `backend`, check the configuration, and run:

```powershell
.\gradlew.bat bootRun
```

Configuration lives in `application.yml`, the per-profile YAML files, and `application-secret.yml`. You need MySQL, Redis, and a route to FastAPI on WSL. Never copy secrets into the command line or documents. `QaimaApplication` uses `@EnableScheduling`, so check which schedulers and importers are enabled before running against an existing DB.

See `SecurityConfig` and the Springdoc settings for the Swagger UI and docs paths. The archived spec is `../docs/api/openapi.json`.

## Notes

Report lookups include cleanup logic that deletes each user's reports older than 7 days. Don't run the public APIs and the admin data-loading APIs in bulk the same way.
