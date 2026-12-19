# React Frontend

[한국어](README.md) · **English**

Runs on Windows. Built with React 19, TypeScript 5.9, and Vite 7; the exact versions are pinned in package-lock.json.

## Running

From the frontend directory in Windows PowerShell:

```powershell
npm ci
npm run dev
```

Vite's /api proxy forwards requests to the local Spring server on Windows. The browser API client's baseURL is /api/v1. The frontend does not call FastAPI or external financial APIs directly.

## Screens and Data Flow

| Screen | Implementation | API modules |
|---|---|---|
| Stock analysis | src/pages/StocksMockPage.tsx | api/stock.ts, charts.ts, financial.ts, analysis.ts |
| External factors | src/pages/Feature2MockPage.tsx | api/feature2.ts, news.ts |
| Portfolio | src/pages/PortfolioMockPage.tsx | api/portfolio.ts |
| Dictionary | src/pages/DictionaryMockPage.tsx | api/dictionary.ts |
| Login, sign-up, OAuth | LoginPage, SignupPage, OAuth2SuccessPage, SocialProfileCompletePage | api/auth.ts |
| Profile and surveys | EditProfilePage, SurveyPage, InvestLevelSurveyPage | api/user.ts |
| Reports and PDF | Analysis screens, ReportHeader, PDF context | api/reports.ts, utils/reportPdf.ts |

Files with Mock in their names still contain real API calls. Don't assume a file is a dummy implementation from its name alone.

apiClient.ts attaches the in-memory access token and, on a 401, refreshes once with the refresh cookie and retries. Concurrent refresh requests share a single Promise.

The Feature 3 screen stores the risk score and cash cap under dedicated localStorage keys. This is separate from the API that updates the official user profile. Investment explanations come in four levels: Beginner, Intermediate, Advanced, and Expert.
