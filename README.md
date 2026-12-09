# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Docker

Run the whole application (API, PostgreSQL and the web page) with Docker Compose:

1. Copy `.env.example` to `.env` and set your own `POSTGRES_PASSWORD`.
2. Start everything: `docker compose up --build`
3. Load the data once, with your password:
   `DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import data/transactions.csv`
4. Open http://localhost:8080 for the page; the API is at http://localhost:8000.

The data lives in the Docker volume `pgdata`, so it survives `docker compose down`.
`docker compose down -v` deletes it.


## Author

danielabachillerbracco