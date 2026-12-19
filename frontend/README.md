# React 프론트엔드

**한국어** · [English](README.en.md)

Windows에서 실행합니다. React 19, TypeScript 5.9, Vite 7 기반이며 실제 버전은 package-lock.json을 기준으로 합니다.

## 실행

Windows PowerShell의 frontend 디렉터리에서:

```powershell
npm ci
npm run dev
```

Vite의 /api 프록시는 Windows의 로컬 Spring 서버로 전달합니다. 브라우저 API 클라이언트의 baseURL은 /api/v1입니다. FastAPI나 외부 금융 API를 직접 호출하는 기본 구조가 아닙니다.

## 화면과 데이터 흐름

| 화면 | 구현 파일 | API 모듈 |
|---|---|---|
| 종목 분석 | src/pages/StocksMockPage.tsx | api/stock.ts, charts.ts, financial.ts, analysis.ts |
| 외부 요인 | src/pages/Feature2MockPage.tsx | api/feature2.ts, news.ts |
| 포트폴리오 | src/pages/PortfolioMockPage.tsx | api/portfolio.ts |
| 용어 사전 | src/pages/DictionaryMockPage.tsx | api/dictionary.ts |
| 로그인·가입·OAuth | LoginPage, SignupPage, OAuth2SuccessPage, SocialProfileCompletePage | api/auth.ts |
| 내정보·설문 | EditProfilePage, SurveyPage, InvestLevelSurveyPage | api/user.ts |
| 리포트·PDF | 분석 화면·ReportHeader·PDF context | api/reports.ts, utils/reportPdf.ts |

파일명에 Mock이 포함되어 있어도 실제 API 호출 코드를 포함합니다. 파일명만으로 더미 구현이라고 판단하지 않습니다.

apiClient.ts는 메모리 access token을 첨부하고, 401 발생 시 refresh cookie로 한 번 갱신하여 재시도합니다. 동시 refresh 요청은 하나의 Promise로 공유합니다.

Feature 3 화면의 위험 점수·현금 상한은 localStorage의 전용 키에 저장합니다. 이는 공식 사용자 프로필을 갱신하는 API와 별도입니다. 투자 설명 수준은 초급자·중급자·고급자·전문가 4단계입니다.
