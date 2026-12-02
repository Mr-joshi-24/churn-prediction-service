# Churn Prediction Service

An end-to-end Machine Learning project designed to predict customer churn for telecom and SaaS businesses, explain the key factors driving each prediction, and serve insights through a **FastAPI** backend and an interactive **Streamlit** dashboard.

> **Project Status:** Initial repository setup complete. All modules, models, API endpoints, and UI components are planned and will be implemented step by step.

---

## Problem Statement

Subscription-based businesses (such as telecom providers and SaaS platforms) experience revenue loss whenever customers cancel their subscriptions or stop using the service (**customer churn**). Acquiring a new customer is typically much more expensive than retaining an existing one, yet teams often notice churn only after a customer has already left.

Without an automated way to identify at-risk customers early—and understand *why* they are likely to leave—retention teams struggle to take timely, targeted action.

---

## Business Objective

Build a reliable, explainable, and production-ready churn prediction system that helps businesses:

- **Identify at-risk customers early** by scoring customer profiles with churn probability.
- **Understand churn drivers** using model explainability (SHAP) so retention teams know *why* a customer is flagged.
- **Support proactive retention strategies** through a clean API for system integration and an interactive dashboard for business stakeholders.
- **Maintain model quality over time** through reproducible pipelines, experiment tracking, automated tests, and monitoring.

---

## Planned Features

- **Exploratory Data Analysis (EDA):** Understand customer behavior, class imbalance, missing values, and feature correlations in Jupyter notebooks.
- **Modular Data Pipeline:** Clean, validate, encode, and engineer features in reusable preprocessing modules.
- **Model Training & Experiment Tracking:** Train baseline and gradient-boosted models (e.g., Scikit-learn, XGBoost) and log parameters, metrics, and artifacts with MLflow.
- **Model Evaluation:** Assess classification performance with appropriate churn metrics (such as precision, recall, F1-score, ROC-AUC, and PR-AUC) and threshold tuning.
- **Explainable Predictions:** Generate global and per-customer feature attributions using SHAP.
- **REST API Service:** Serve real-time and batch churn predictions (along with top churn reasons) via FastAPI.
- **Interactive Dashboard:** Provide a beginner-friendly Streamlit interface for exploring churn risk, testing individual customer scenarios, and viewing explanations.
- **Testing & CI/CD:** Automate unit/integration tests with `pytest` and GitHub Actions workflows.
- **Monitoring:** Track prediction logs, data drift, and model performance degradation over time.

---

## Technology Stack

| Category | Tools / Libraries |
| --- | --- |
| **Language** | Python 3.10+ |
| **Data Processing** | `pandas`, `numpy` |
| **Visualization** | `matplotlib`, `seaborn` |
| **Machine Learning** | `scikit-learn`, `xgboost` |
| **Explainability** | `shap` |
| **Experiment Tracking & Serialization** | `mlflow`, `joblib` |
| **Backend API** | `fastapi`, `uvicorn` |
| **Frontend Dashboard** | `streamlit` |
| **Testing & Automation** | `pytest`, GitHub Actions |

---

## Project Architecture Overview

The system is organized to cleanly separate experimentation, core ML pipelines, serving layers, and operations:

```text
Raw Data (data/raw/)
   │
   ▼
Preprocessing & Feature Engineering (src/preprocessing/) ──▶ Processed Data (data/processed/)
   │
   ▼
Model Training & MLflow Tracking (src/training/) ──────────▶ Saved Models (models/)
   │
   ▼
Evaluation & SHAP Explainability (src/evaluation/)
   │
   ▼
Inference Pipeline (src/inference/)
   ├──▶ FastAPI Backend (api/)
   ├──▶ Streamlit Dashboard (dashboard/)
   └──▶ Monitoring & Drift Checks (monitoring/)
```

### Folder Structure & Purpose

| Path | Purpose |
| --- | --- |
| `data/` | Root directory for all project datasets (ignored from Git except `.gitkeep` placeholders). |
| `data/raw/` | Stores original, immutable raw datasets exactly as obtained before any cleaning or transformation. |
| `data/processed/` | Stores cleaned, transformed, and feature-engineered datasets ready for model training and evaluation. |
| `notebooks/` | Jupyter notebooks for exploratory data analysis (EDA), data profiling, and quick prototyping. |
| `src/` | Core, modular Python source code for the machine learning lifecycle. |
| `src/preprocessing/` | Data cleaning, missing-value handling, encoding, scaling, and feature engineering logic. |
| `src/training/` | Training pipelines, cross-validation, hyperparameter tuning, and MLflow experiment logging. |
| `src/evaluation/` | Model evaluation metrics, threshold analysis, error analysis, and SHAP explainability utilities. |
| `src/inference/` | Reusable prediction logic that loads trained artifacts and outputs churn probabilities and explanations. |
| `api/` | FastAPI application code, request/response schemas, and prediction endpoints. |
| `dashboard/` | Streamlit web application for visualizing customer churn risk and prediction explanations. |
| `models/` | Serialized trained models and preprocessing artifacts (e.g., `.joblib` / `.pkl` files, excluded from Git). |
| `tests/` | Automated unit and integration tests using `pytest` for pipelines, inference, and API endpoints. |
| `monitoring/` | Scripts and utilities for logging predictions, checking data drift, and monitoring model health. |
| `.github/` | GitHub repository configuration files. |
| `.github/workflows/` | CI/CD workflow definitions (e.g., automated linting and `pytest` runs on push/pull requests). |
| `README.md` | Project overview, architecture documentation, setup guide, and roadmap. |
| `requirements.txt` | Python package dependencies required for the project. |
| `.gitignore` | Rules preventing datasets, virtual environments, model binaries, caches, and secrets from being committed. |

---

## Development Roadmap

- [x] **Phase 0 — Repository Initialization:** Set up folder structure, `.gitignore`, `requirements.txt`, and `README.md`.
- [ ] **Phase 1 — Data Acquisition & EDA:** Add a telecom/SaaS churn dataset to `data/raw/` and explore distributions, missing values, and churn drivers in `notebooks/`.
- [ ] **Phase 2 — Preprocessing Pipeline:** Build reproducible data cleaning and feature engineering modules in `src/preprocessing/`.
- [ ] **Phase 3 — Baseline & Advanced Modeling:** Implement training scripts in `src/training/` using Scikit-learn and XGBoost, tracked via MLflow.
- [ ] **Phase 4 — Evaluation & Explainability:** Add classification evaluation and SHAP explanation generation in `src/evaluation/`.
- [ ] **Phase 5 — Inference Module:** Create a clean prediction interface in `src/inference/` for single and batch scoring.
- [ ] **Phase 6 — FastAPI Backend:** Expose prediction and health-check endpoints in `api/`.
- [ ] **Phase 7 — Streamlit Dashboard:** Build an interactive UI in `dashboard/` connected to the inference/API layer.
- [ ] **Phase 8 — Testing, CI & Monitoring:** Write `pytest` suites in `tests/`, configure `.github/workflows/`, and add drift checks in `monitoring/`.

---

## Installation Instructions (For Future Development)

Follow these steps once you are ready to begin implementing and running the project locally:

1. **Clone the repository** (or navigate into the project root):
   ```bash
   cd churn-prediction-service
   ```

2. **Create a Python virtual environment:**
   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Upgrade `pip` and install dependencies:**
   ```bash
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

*(API server and dashboard launch commands will be added here once `api/` and `dashboard/` are implemented.)*

---

## Future Improvements

- **Containerization:** Package the FastAPI backend and Streamlit dashboard with Docker and Docker Compose for consistent local and cloud deployment.
- **Automated Retraining:** Schedule periodic retraining pipelines triggered when data or concept drift exceeds a threshold.
- **Model Registry & Versioning:** Promote validated models through staging and production stages using MLflow Model Registry.
- **Authentication & Rate Limiting:** Secure API endpoints with API keys or OAuth2 before production deployment.
- **Batch & Streaming Integration:** Support scheduled batch scoring jobs or event-driven CRM/billing webhooks.
