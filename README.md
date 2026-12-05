# Financial Data Platform

A work-in-progress Django project that pulls US stock data from Alpha Vantage and Finnhub into PostgreSQL, with a Prefect flow to run the ingestion. It is a solo portfolio project. Only the data-ingestion layer exists so far: there is no user-facing UI, only Django admin.

## What works today

| Area | Status | Where |
|---|---|---|
| Historical daily prices (Alpha Vantage `TIME_SERIES_DAILY`), inserted incrementally after the latest stored date | Built | `stocks/apis/alphaVantageApis.py` |
| Latest quote per symbol (Finnhub), upserted into `StockQuote` | Built | `stocks/apis/finhubbApis.py` |
| Exchange symbol list and company basic financials (Finnhub), dumped to local JSON files | Built (script-level) | `stocks/apis/finhubbApis.py` |
| Finnhub websocket trade stream | Prototype: subscribes to one hardcoded symbol, writes the last message to a text file | `stocks/apis/webSocketApi.py` |
| Prefect flow chaining history update and quote update | Built, hardcoded to `AAPL` | `orchestration/` |
| Django models and migrations (`StockQuote`, `HistoricalStockQuote`) | Built | `stocks/` |
| Web UI, portfolio simulation, fund analysis, forecasting, news/sentiment | Not built | n/a |

## Architecture

```mermaid
flowchart LR
    AV[Alpha Vantage API] --> T[Prefect tasks]
    FH[Finnhub API] --> T
    F[stockFlow] --> T
    T --> DB[(PostgreSQL)]
    DB --> A[Django admin]
```

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python |
| Web framework | Django 5.2 (admin and ORM only) |
| Database | PostgreSQL (via a pg service file and passfile) |
| Orchestration | Prefect |
| Data sources | Alpha Vantage (`requests`), Finnhub (`finnhub-python`, `websocket-client`) |
| Other | python-dotenv; a `FastAPI` app object in `stocks/mainApp.py` that has no routes |

## Project structure

```
financeDataPlatform/   Django project (settings, urls, wsgi/asgi)
stocks/                Django app: models, migrations, API wrappers (apis/)
orchestration/         Prefect flow (flows/stockFlow.py) and tasks (tasks/api_tasks.py)
analytics/             database_ops.py (placeholder)
utils/                 envKeys.py (env loading), dbConnection.py (raw SQL helpers)
```

## Setup and run

The code was written against the dependencies below; `requirements.txt` is incomplete (see limitations), so install the missing packages yourself.

```bash
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install django "psycopg[binary]" prefect requests websocket-client
```

1. Create a PostgreSQL database and a service definition. `.pg_service.conf.example` shows the format. `settings.py` expects a service named `my_service` and a passfile at `.my_pgpass` in the project root (both are gitignored).
2. Create a `.env` file with the variables listed under Configuration.
3. Apply migrations: `python manage.py migrate`
4. Run the flow: `python -m orchestration.flows.stockFlow` (serves a Prefect deployment). Individual functions can also be called directly, for example `stocks/apis/finhubbApis.py` run as a script.

Not verified end to end.

## Configuration

Environment variables (names only): `FINNHUB_API_KEY`, `ALPHAVANTAGE_API_KEY`, `ALPHAVANTAGE_BASE_URL`.

## Known limitations and next steps

- `requirements.txt` lists pandas, numpy, matplotlib, seaborn, fastapi, finnhub-python and python-dotenv, but not Django, a Postgres driver, Prefect, requests or websocket-client.
- No tests (`stocks/tests.py` is empty).
- `utils/dbConnection.insertData` calls `cursor.execute_many`, which does not exist in Django (should be `executemany`).
- `stocks/views.py` and `urls.py` expose nothing beyond Django admin.
- Prefect tasks only handle `AAPL`; a symbol-list task is stubbed out.
- Planned, not started: front end, simulated portfolio, fund comparison, forecasting, news sentiment.
