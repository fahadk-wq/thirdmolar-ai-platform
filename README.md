# ThirdMolarAI — Research Platform Foundation

I am developing a local research platform for studying third molar surgical complexity. The long-term plan is to combine dental X-rays, clinical notes, and other documentation. **The current release is the software foundation, not a trained prediction system.**

## Implemented in this source snapshot

- FastAPI health and system-status endpoints.
- A Streamlit status dashboard.
- A SQLAlchemy database schema and Alembic migration.
- Database integrity helpers, including checks for patient overlap between data splits.
- Local-only configuration and tests that check these restrictions.

The image, text, multimodal, and ambient-AI engines are still marked `not_implemented`. The platform cannot predict surgical difficulty yet. It has not been clinically validated.

## Technologies

Python, FastAPI, Streamlit, SQLAlchemy, PostgreSQL, Alembic, Pydantic settings, and pytest. The optional ML dependency list describes future work; it is not evidence that trained models are available.

## Source download

`ThirdMolarAI_source.zip` contains the reviewed source tree, configuration examples, migration, tests, and empty data-folder placeholders. Extract it into a new folder before running commands. Source code is available in the archive; real data, credentials, model weights, recordings, internal work logs, and the original Git history are excluded.

## Setup

Use Python with the dependencies in `requirements.txt`. Create a local PostgreSQL database, copy `.env.example` to `.env`, and replace the example password with your own. Keep `.env` out of Git.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
alembic upgrade head
uvicorn backend.main:app --host 127.0.0.1 --reload
```

In another terminal using the same environment:

```bash
streamlit run frontend/app.py
```

This is a local development setup, not a public deployment guide.

## Verification

Ten selected tests passed in the reviewed source snapshot: two API health/status tests, three local-only configuration tests, and five project-setup/privacy-ignore tests. Python source syntax passed. These tests did not rebuild a database, process patient records, train a model, or establish clinical effectiveness. Database integration tests were not rerun.

Some setup tests use `git check-ignore`; initialize a fresh local Git repository after extracting the archive if you want to run those checks. A Starlette/httpx deprecation warning appeared in the API tests.

## Contribution and privacy

Developed by Fahad Alobaid with AI coding assistance. The local commit history records Claude as a co-author. This public release is a reviewed source snapshot; the original local project and its history are preserved.

The source contains database field definitions, not patient records. Database passwords in the example configuration are placeholders. Do not add clinical notes, X-rays, audio, credentials, or model artifacts to this repository. Institutional approval and a separate deployment review are needed before real clinical use.

## Next steps

Build and test data ingestion, agree on the clinical reference standard, prepare an authorized evaluation dataset, and then implement and compare models. The current dashboard and database work should not be described as a completed healthcare AI product.

