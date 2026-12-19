# QAIMA ERD

[한국어](README.md) · **English**

SVG diagrams built from Flyway **V1–V51**. The full schema has **47 tables, 570 columns, and 41 foreign keys**, presented as 11 per-area detail diagrams plus a summary and a full diagram.

## Quick Links

- [Summary diagram for the README](overview.svg): the 14 core tables and the key columns that connect them
- [Full ERD](full.svg): every column of all 47 tables and all 41 foreign keys
- [DBML source](qaima_flyway_v51.dbml): defaults, index definitions, ENUM values, FK actions, Korean descriptions
- [Flyway migrations](../../backend/src/main/resources/db/migration): the source of the schema definition

The full diagram is meant for zooming in. To read the details, pick a per-area SVG below. If you download an SVG and open it in a browser, you can zoom in to read it.

## Summary Diagram

![QAIMA core data model](overview.svg)

The summary shows the 14 core tables and the 12 FKs between them. Tables, columns, and relationships left out here are in the full diagram and the per-area diagrams.

## Per-Area Detail ERDs

Each detail diagram shows **every column** in its area. Parent tables from other areas are added as gray **reference cards showing only the PK**. Each FK appears in the area of its child table; relationships coming in from an outside table are shown in that table's area.

| Area | Tables | Columns | Reference cards | FKs | SVG |
|---|---:|---:|---:|---:|---|
| Stock reference data | 6 | 51 | 0 | 8 | [View](01-reference.svg) |
| Prices, technical indicators, market snapshots | 5 | 55 | 1 | 4 | [View](02-market_data.svg) |
| Financials, issued shares, short selling, investor flows | 5 | 131 | 1 | 4 | [View](03-financials_and_flows.svg) |
| Interest rates, bonds, exchange rates | 3 | 46 | 0 | 0 | [View](04-macro.svg) |
| Industry indices and comparison cache | 4 | 21 | 1 | 4 | [View](05-industry_comparison.svg) |
| News and sentiment analysis | 5 | 45 | 2 | 6 | [View](06-news_and_sentiment.svg) |
| SEC 13F institutional holdings | 4 | 70 | 1 | 3 | [View](07-sec_13f.svg) |
| Users and authentication | 5 | 52 | 0 | 4 | [View](08-users_and_auth.svg) |
| Portfolio, watchlist, reports, credits | 6 | 55 | 2 | 7 | [View](09-user_features.svg) |
| Financial dictionary | 2 | 21 | 0 | 1 | [View](10-dictionary.svg) |
| Authentication and API request logs | 2 | 23 | 0 | 0 | [View](11-logs.svg) |
| **Total** | **47** | **570** | includes duplicates | **41** | [Full](full.svg) |

Reference cards repeat tables from other areas and are not counted again in the total of 47 tables.

## Legend

| Mark | Meaning |
|---|---|
| `PK` | Primary key. When shown on several rows, those columns form a composite primary key |
| `FK` | A foreign key column actually declared in Flyway |
| `UQ` | Single-column unique index. For prefix indexes, also check the `PREFIX` note at the bottom |
| `UQ (...)` at the bottom | A unique constraint on a combination of columns |
| `AI` | `AUTO_INCREMENT` |
| `?` after the type | `NULL` allowed. Without `?`, the column is `NOT NULL` |
| `enum(n)` | An SQL ENUM with n values. See the DBML for the actual values |
| Gray card | A parent table outside the diagram's area. Shows only the PK |
| `EXPLICIT INDEXES` | Number of indexes declared in the migrations, excluding the PK |

At the end of a relationship line, two bars mean exactly one, a circle and a bar mean zero or one, and a circle with a crow's foot means zero or more. Lines connect the referenced key to the row of the FK column.

### Notes on Reading the Schema

- Relationship lines show only FKs declared in the DB. No inferred lines were added for `portfolio_holding.stock_code`, `analysis_report.stock_code`, or the `user_id` columns in the logs.
- The uniqueness of `portfolio.user_id` and `stock_realtime_cache.stock_id` is reflected in the relationship symbols.
- `news.url(255)` is a unique prefix index on the first 255 characters, and `title(191)` in `news_sentiment_observation` is the prefix column of a regular composite index. Both are marked in the news detail diagram and the full diagram.
- Defaults, the makeup and names of regular indexes, ENUM values, and the details of delete and update actions are in the DBML.
- Area colors are a documentation grouping. They don't indicate the order of data collection or the flow of service calls.

## How It Was Generated

- The tables, columns, indexes, FKs, and TableGroups in `qaima_flyway_v51.dbml` were parsed, laid out with Graphviz, and exported as SVG.
- The SVGs are vector files made only of text, shapes, and lines, so they need no external images, scripts, or fonts.
- If the source DBML changes, the SVGs need to be regenerated.
