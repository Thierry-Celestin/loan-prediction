# Loan Approval Prediction: ML Service, Data Pipeline and Monitoring

An end-to-end machine-learning project around loan approval: a model served through an API, a web application for single and batch predictions, a database of past predictions, and Airflow pipelines that ingest, validate and score incoming data.

![Python](https://img.shields.io/badge/Python-3.9+-blue) ![FastAPI](https://img.shields.io/badge/API-FastAPI-009688) ![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B) ![Airflow](https://img.shields.io/badge/Orchestration-Airflow-017CEE) ![PostgreSQL](https://img.shields.io/badge/DB-PostgreSQL-336791) ![Docker](https://img.shields.io/badge/Deploy-Docker-2496ED)

> Team project with five contributors (see the end of this file). My contribution is the model, the pipeline and the services listed under *Author*.

## Architecture

```
                         ┌────────────────────────────┐
 CSV files ─► raw_data ─►│ Airflow: data_ingestion    │─► good_data ─┐
                         │  read → validate (Great    │              │
                         │  Expectations) → move →    │─► bad_data   │
                         │  Teams alert + statistics  │              │
                         └────────────────────────────┘              ▼
                         ┌────────────────────────────┐      ┌───────────────┐
                         │ Airflow: data_prediction   │─────►│ FastAPI model │──► PostgreSQL
                         │  detect new files → score  │      │   service     │   (past predictions)
                         └────────────────────────────┘      └───────────────┘
                                                                    ▲
                                                Streamlit app ──────┘
                                      (single input, CSV batch, history)
```

## Components

| Component | What it does | Where |
|---|---|---|
| Model service | FastAPI `POST /prediction` for one or many applications | `streamlit_app/fast_api.py`, `airflow_loan/fastapi_app/` |
| Web application | Streamlit pages: prediction (manual form or CSV upload) and past predictions | `streamlit_app/pages/` |
| Database | PostgreSQL table of predictions with date, source (manual or batch) and inputs | `streamlit_app/database.py` |
| Ingestion DAG | Reads a raw file, validates it with Great Expectations, routes it to `good_data` or `bad_data`, sends a Teams alert on failure, stores statistics | `airflow_loan/dags/data_ingestion.py` |
| Prediction DAG | Detects newly validated files and sends them to the model service | `airflow_loan/dags/data_prediction.py` |
| Data issue generator | Notebook that injects missing values, outliers and wrong types to test the pipeline | `notebook/issues_generation.ipynb` |
| Data splitter | Splits the dataset into many CSV files to simulate real-time submissions | `scripts/split_dataset.py` |

## Model

Features used by the service: number of dependents, education, employment status, annual income, loan amount, loan term and CIBIL score. Inputs are encoded and scaled, then scored by a logistic regression model (`models/`).

Model selection was done in `Laon_approval.ipynb` on a held-out test set of 854 applications:

| Model | Test accuracy |
|---|---:|
| Logistic regression | 0.917 |
| Random forest | 0.963 |
| Gradient boosting | 0.966 |
| XGBoost | 0.958 |

Tree-based models clearly outperform the linear baseline in the notebook. The deployed service currently loads the logistic regression artefact. Replacing it with a tree-based model is a one-file change and the first improvement on the list below.

## Run it

```bash
git clone https://github.com/Thierry-Celestin/loan-prediction.git
cd loan-prediction
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

Model service and web application:

```bash
cd streamlit_app
uvicorn fast_api:app --port 8000
streamlit run pages/prediction_page.py
```

Pipelines (Airflow with Docker, from `airflow_loan/`):

```bash
docker compose up --build
```

The Airflow interface lets you trigger and monitor `data_ingestion` and `data_prediction`.
Set `TEAMS_WEBHOOK_URL` in `.env` to receive validation alerts in Microsoft Teams; without it, alerts are skipped.

## Limitations and next steps

- Connection settings in `streamlit_app/database.py` are local development values. Move them to environment variables before any deployment.
- Deploy the best-performing tree-based model from the comparison above, with tracked experiments.
- Add automated tests for the API and for the validation rules.

## Author

Thierry Célestin Légué Doho: [GitHub](https://github.com/Thierry-Celestin)

Contributors: Sravan Kumar Mudireddy, Niveda Nadarassin, Madhukesava Natava, Thierry Célestin Légué Doho, Ananya Gownivari Ravindrareddy.
