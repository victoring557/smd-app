# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports, stored in a SQLite database.

## Run it

    uv run ledger import
    uv run ledger balance
    uv run ledger spending
    uv run ledger months
    uv run ledger add checking -12.50 restaurants "Lunch"

## Run it with Docker

The API, a PostgreSQL database and the page (served by nginx) run in containers:

    cp .env.example .env    # then choose your own password in .env
    docker compose up --build

The page is at http://localhost:8080 and the API at http://localhost:8000/api. The database starts empty; to load the CSV file into it, with the password from .env:

    DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

`docker compose down` stops everything and keeps the data in the volume `pgdata`; `docker compose down -v` deletes it.

## Roadmap

- A web API and a dashboard

## Author

victoring557

## Use of AI

I acknowledge the use of Grok (https://grok.com) to help with parts of Labs 6 and 7. The prompts used include "how do I split a Python script into a package with uv", "how do I define a foreign key and relationship in SQLAlchemy", "why does my import create duplicate rows" and "how to reject amounts with more than two decimals in Python". I used the answers as a starting point, then ran, checked and adapted the code myself.
