# PCHS Flexpass

- [PCHS Flex Pass](#pchs-flexpass)
  - [Setup Project](#setup-project)
    - [Prerequisites](#prerequisites)
    - [Notes](#notes)
    - [Setup](#setup)
    - [Database Migrations](#database-migrations)
  - [Running The Project](#running-the-project)
    - [Run the database](#run-the-database)
    - [Run the website](#run-the-website)
  - [Running Tests](#running-tests)

## Setup Project

### Prerequisites

- `docker` (https://docs.docker.com/compose/install/)
Used to easy run PostgreSQL consistently for testing.

- `uv` (https://docs.astral.sh/uv/getting-started/installation/)
Replaces default python package manager (pip) with a more consistent one.

- `npm` (https://nodejs.org/en/download/)
Needed for Tailwind CSS & Daisy UI integration.

### Notes

On Windows Docker Desktop will need to be running in the background for Docker Compose to work.
All commands listed are expected to be run while navigated to the project directory.

If major database changes have been made and the program refuses to run, you may need to delete the database stored in the Docker Volume.

### Setup

Tailwind CSS packages need to be installed.

```sh
uv run manage.py tailwind install
```

### Database Migrations

First ensure database is running.

```sh
docker compose up
```

Perform database migrations if any changes have been made to it since last pull.

```sh
uv run manage.py migrate
```

## Running The Project

### Run the database

```sh
docker compose up
```

### Run the website

While the database is running, in a new terminal, run:

```sh
uv run manage.py tailwind dev
```

Then in your browser navigate to `http://127.0.0.1:8000`.

## Running Tests

To run all tests, run:

```sh
uv run manage.py test
```

If successful the output should say "OK"