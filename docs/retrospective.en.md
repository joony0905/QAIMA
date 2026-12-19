# Challenges and Lessons

[한국어](retrospective.md) · **English** · [← Back to README](../README.en.md)

These are the problems I ran into and solved myself while building QAIMA. I recorded the progress every week in the [R&D notes](https://brainy-aunt-af7.notion.site/3eb9bf21767a809f8d8ac66344762409) (Korean) and documented each fix in its pull request.

| # | Case | Related links |
|---|---|---|
| 1 | [WebFlux: the execution model was harder than the syntax](#1-webflux-the-execution-model-was-harder-than-the-syntax) | [PR #13](https://github.com/joony0905/QAIMA/pull/13) · [PR #14](https://github.com/joony0905/QAIMA/pull/14) |
| 2 | [When three servers disagree on a contract, one field can stop everything](#2-when-three-servers-disagree-on-a-contract-one-field-can-stop-everything) | [PR #43](https://github.com/joony0905/QAIMA/pull/43) · [PR #47](https://github.com/joony0905/QAIMA/pull/47) |
| 3 | [I paid for not setting a time axis policy early](#3-i-paid-for-not-setting-a-time-axis-policy-early) | [PR #40](https://github.com/joony0905/QAIMA/pull/40) · [PR #58](https://github.com/joony0905/QAIMA/pull/58) |
| 4 | [A hidden exception sent me looking in the wrong place](#4-a-hidden-exception-sent-me-looking-in-the-wrong-place) | [PR #39](https://github.com/joony0905/QAIMA/pull/39) |
| 5 | [LLM responses could fail at any time](#5-llm-responses-could-fail-at-any-time) | [PR #62](https://github.com/joony0905/QAIMA/pull/62) · [PR #64](https://github.com/joony0905/QAIMA/pull/64) · [PR #78](https://github.com/joony0905/QAIMA/pull/78) |
| 6 | [Partial success instead of all-or-nothing](#6-partial-success-instead-of-all-or-nothing) | [PR #83](https://github.com/joony0905/QAIMA/pull/83) |
| 7 | [I should have built the structure before the features](#7-i-should-have-built-the-structure-before-the-features) | [R&D notes](https://brainy-aunt-af7.notion.site/3eb9bf21767a809f8d8ac66344762409) |
| 8 | [Translating financial theory into the user's language was the hardest part](#8-translating-financial-theory-into-the-users-language-was-the-hardest-part) | [PR #71](https://github.com/joony0905/QAIMA/pull/71) · [PR #91](https://github.com/joony0905/QAIMA/pull/91) |
| 9 | [Deployment was not the end but another beginning](#9-deployment-was-not-the-end-but-another-beginning) | [PR #95](https://github.com/joony0905/QAIMA/pull/95) |

---

### 1. WebFlux: the execution model was harder than the syntax

When I split the KIS endpoint used for chart lookups into two, one for prices and one for stock information, the same external API started getting called several times. I knew in theory that subscribing to one Mono chain from several places runs it again each time, but until I actually ran into it, I could not find the cause right away.

Wiring JPA straight into the reactive flow was also a problem. The method returned a Mono and finished, but the real DB work ran later on another thread at subscription time, so the queries were running after the `@Transactional` scope had already ended.

So I changed it like this:
- Applied `.cache()` to Monos that are reused, to stop duplicate subscriptions.
- Moved JPA work into a shared utility wrapped in `Mono.fromCallable(...).subscribeOn(boundedElastic())`, and used `TransactionTemplate` within one execution unit when several DB operations had to be grouped.
- I also considered switching to R2DBC, but given the remaining schedule and the JPA model I had already built, I chose to use WebFlux and JPA together. → [Engineering details](engineering.en.md#2-blocking-io-isolation--transaction-management)

This is where I really learned that with async code, I need to understand **when it runs** before worrying about how to write it.

---

### 2. When three servers disagree on a contract, one field can stop everything

React, Spring, and FastAPI were mixing snake_case and camelCase, so `stock_code` and `stockCode` did not match, DTO binding failed, and FastAPI's strict validation returned 422 errors. At first I got around it by accepting both through aliases, but that created a harder problem: fields quietly arriving as null.

I considered unifying every layer on one naming style, but snake_case felt natural on the Python side and camelCase on the TypeScript and Java side. So I decided to **keep each layer's convention and convert only at the boundary**.
- Fixed camelCase for the frontend and Spring internals, and snake_case for FastAPI.
- Put the conversion responsibility only in Spring's External Client layer.
- Made empty values raise an exception immediately instead of passing through as null.
- Bumped the version of caches that had been stored with the mismatched contract and rebuilt them.

I felt firsthand that one small field can stop the whole flow, and learned that a contract is **a policy to set at the start**, not something to align after all the features are built.

---

### 3. I paid for not setting a time axis policy early

Even for the same daily bar, the stock chart used `00:00:00` and the industry index chart used `15:00:00`, so the two charts would not move together. The frontend's `toISOString()` was UTC-based, which shifted analysis periods by a day, and when I added the analysis period to the LLM explanation, mixed date and datetime types caused a series of 422 and 500 errors.

Looking back, they all had the same cause: I had never set a time standard at the start.
- Created a KST trading-day key (`YYYY-MM-DD`) in the parent component and made every chart use the same key.
- Unified the time standard from UTC to Asia/Seoul, and aligned holiday detection and the date boundaries between the backend and frontend.
- Finally, added a common time axis policy so charts and analysis use the same standard, and backfilled missing price data from Yahoo Finance.

I learned that a policy I failed to set early comes back later as **the same error in every feature**.

---

### 4. A hidden exception sent me looking in the wrong place

The similar-stock analysis kept coming back empty. Spring returned `peer_cluster = null`, and FastAPI returned `centroid = []`. At first I assumed the price data was insufficient and only looked at the data side.

The real cause was in two places.
- In Spring, the stock entity failed to load lazily during a bulk lookup and threw an exception, but `safeStockCode()` was quietly turning it into null. So it only looked like "there is no data".
- In FastAPI, `.tolist()` converted `np.datetime64` into Python `datetime`, and looking it up again with an `np.datetime64` key turned every value into NaN.

After adding `join fetch` to the repository and keeping `np.datetime64` throughout the date handling, the calculation worked correctly with 90 common trading days and zero NaN values.

I learned that hiding an exception makes the problem show up in a completely different form and makes debugging much harder. Since then, I leave logs and checkpoints at each stage: DB loading, Spring assembly, and FastAPI aggregation.

---

### 5. LLM responses could fail at any time

Both Gemini and OpenAI kept returning parse failures, timeouts, token limit errors, and 500 errors. When I called the LLM for every article to score news sentiment, the token limit meant the scores never came back in full. In this service, I considered how reliably we could get LLM responses to be the most important part, and I spent the most time on it.
- Reduced the data schema passed to the LLM, and retried with a shorter input for empty responses, timeouts, rate limits, and token overruns.
- Added a rule-based explanation as a fallback so the calculated results are still shown when the LLM explanation fails.
- Removed the LLM from news sentiment entirely and replaced it with a local model, fine-tuning KakaoBank's KF-DeBERTa in two stages. → [sentiment_lab](../sentiment_lab/README.en.md) (Korean)

I learned that anything that depends on an outside service can break at any time, and the surest fix for a dependency I can reduce is **to bring it in-house**.

---

### 6. Partial success instead of all-or-nothing

At first, if just one piece of external data failed, the whole analysis failed. In the portfolio feature, a single missing stock price meant the user could not see any result at all.
- Split the response into `metrics`, `warnings`, and `meta`, reporting supplementary data failures as warnings while still returning whatever results were available.
- Analyzed the portfolio using only the stocks that could be calculated, and showed the excluded stocks separately.
- Returned an error and refunded the credits used only when the core analysis itself was impossible. → [Engineering details](engineering.en.md#4-external-api-failure-isolation)

I saw firsthand that separating quantitative results from explanations and allowing partial success is far more useful, both for debugging and for users looking at the results.

---

### 7. I should have built the structure before the features

Early on, I wanted to show results quickly, so I kept adding features. But because the DTO contracts and service structure were not settled, every new feature made the existing ones less stable too. As I changed the response policy and exception handling across the system, I kept running into merge conflicts with my teammates. The chart also started as a TradingView embed, but because it did not support Korean stocks and was hard to customize, I eventually switched to building it myself.
- Designed Feature 3 around clear responsibilities from the very start.
- Set a team git rule: "Confirm it compiles and passes tests, then open a PR with a detailed description of the changes."
- Versioned database changes with Flyway so every teammate worked on the same schema.

Trying to go fast made us slower. If I had built the chart myself from the start, it would have been faster too. As team lead, I learned that **setting up the skeleton firmly and syncing with teammates more often** has to come first.

---

### 8. Translating financial theory into the user's language was the hardest part

Similar-stock correlation became distorted when even part of one stock's price data was missing. Deciding whether to drop that period or that stock, and how to tell the user about it, was difficult. In the portfolio feature too, explaining what volatility, covariance, utility functions, and the Sharpe ratio mean was much harder than calculating them.
- Calculated how many stocks' data was included on each date and showed it as the transparency of the chart band.
- Added an observation tab to the portfolio report where users can check the calculation process directly.
- Passed intermediate judgments, such as portfolio shape and volatility pressure, to the LLM so the explanations became more specific.
- Fixed places where the name and the actual calculation did not match, such as `UTILITY_OPTIMAL`.

I learned that how a result **reads to the user** matters as much as whether the calculation is correct.

---

### 9. Deployment was not the end but another beginning

Features that worked fine locally ran into new problems once they were deployed. API paths differed by environment, long User-Agent values did not fit in the column, and the amount of news collected and the buffer sizes did not suit the server's specs.
- Unified the frontend API paths to relative `/api/v1` paths, and moved production values into environment variables.
- Increased the column length and made the server truncate values beyond a set length before saving.
- Checked that data stays consistent even if batches and schedulers run more than once.

Looking back, I didn't yet understand how a local environment differs from production, or what to watch from an operations perspective. So during the trial operation I never thought to record metrics such as response time or error rate, and now that the server is down, having no record of how it actually performed is what I regret most.

Deployment was not the last step of development but another starting point. Through this project I came to see development not only as implementing features but also from the perspective of **a service that can be operated**. From now on I want to consider maintenance and operations from the implementation stage, and decide up front what to measure and record.
