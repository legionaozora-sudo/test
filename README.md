# Claude Backend Starter

A small, production-minded FastAPI starter intended to demonstrate an
AI-assisted back-end development workflow with Claude.

## Included

- FastAPI application with versioned API routes
- Health-check endpoint
- Environment-based configuration
- Automated tests with pytest
- Ruff linting and formatting
- Docker and Docker Compose support
- GitHub Actions continuous integration
- Initial architecture documentation

## Requirements

- Python 3.12+
- `pip` or another Python package manager
- Docker, optionally

## Local setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
cp .env.example .env
uvicorn app.main:app --reload
```

On Windows PowerShell, activate the environment with:

```powershell
.venv\Scripts\Activate.ps1
```

The API will be available at `http://localhost:8000`.

Useful endpoints:

- `GET /`
- `GET /api/v1/health`
- `GET /docs`

## Run checks

```bash
pytest
ruff check .
ruff format --check .
```

## Run with Docker

```bash
docker compose up --build
```

## Suggested next steps

1. Add the first domain module and database models.
2. Add PostgreSQL and Alembic migrations.
3. Introduce authentication and authorization.
4. Add structured logging and observability.
5. Define deployment environments and secrets management.

## AI-assisted development

Claude may be used to help design, implement, test, document, and review the
project. All generated changes should still be reviewed, tested, and checked
for security, licensing, and maintainability before being merged.
