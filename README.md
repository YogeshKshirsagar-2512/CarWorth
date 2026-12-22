# CarWorth — Used Car Resale Price Prediction System

[![Live Demo](https://img.shields.io/badge/Live_Demo-car--worth.vercel.app-2563EB?style=flat-square&logo=vercel&logoColor=white)](https://car-worth.vercel.app/)
[![Python](https://img.shields.io/badge/Python-3.11+-0F1F3A?style=flat-square&logo=python&logoColor=38BDF8)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.110+-0F1F3A?style=flat-square&logo=fastapi&logoColor=06B6D4)](https://fastapi.tiangolo.com/)
[![Next.js](https://img.shields.io/badge/Next.js-16.4-0F1F3A?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-0F1F3A?style=flat-square)](./LICENSE)

> **Important Architecture & Evaluation Notice**  
> - **R² is NOT "accuracy":** The headline score (`R² = 0.9245` in the notebook) measures the proportion of price variance explained on the holdout split — not classification accuracy.  
> - **Production Deployment Mode:** The FastAPI backend serves the serialized `XGBRegressor` (`artifacts/xgb_model.pkl`). When `BACKEND_API_URL` is not configured, the Vercel Next.js API route (`/api/predict`) currently falls back to a **linear 81-feature weight approximation** (`frontend/src/lib/ml_weights.json`), and non-XGBoost engine selections apply static calibration multipliers rather than separate serialized estimators.  
> - **Planned Pipeline Fix:** Preprocessing (`SimpleImputer`, `OneHotEncoder`, `TargetEncoder`) is currently fit before `train_test_split` in `generate_artifacts.py` and the notebook; refactoring into a leak-free `sklearn.pipeline.Pipeline` is tracked under Future Improvements.

## Overview
**CarWorth** is a full-stack machine learning web application estimating used-car resale values (in INR, ₹) across Indian metropolitan listings. It combines a Jupyter experimentation notebook (`7,400` listings, `81` engineered features), a **FastAPI + Pydantic v2** inference service with Pytest checks and Dockerfiles, and a **Next.js 16 + TypeScript** frontend deployed on Vercel.

## Problem Statement
Used-car buyers and sellers face opaque pricing shaped by model, age, kilometers driven, transmission, fuel type, ownership count, and registration city. CarWorth provides a data-driven valuation estimate and an indicative price range to support fair resale pricing research.

## Live Demo
- **Web App:** [https://car-worth.vercel.app](https://car-worth.vercel.app) *(HTTP `200 OK`; runs standalone Next.js serverless edge mode when no external FastAPI URL is configured)*

## Application Screenshots
[![CarWorth AI Live Web Application](docs/screenshot.png)](https://car-worth.vercel.app/)

## Key Features
- **Dependent Vehicle Form:** 27 makes mapped to models, `1995–2026` manufacture years, kms driven, fuel, transmission, body type, owners, listing city, state, RTO city, and condition rating.
- **INR Formatting & Price Ranges:** Indian lakh/crore formatting (`₹4,60,000` / `₹4.60 Lakh`) with an explicit `±8%` *indicative range* (labeled as *not* a statistical confidence interval).
- **FastAPI Microservice:** Typed Pydantic v2 validation (`/health`, `/options`, `/predict`), structured JSON logging, Dockerfile, and Pytest unit tests (`backend/tests/test_pipeline.py`).
- **Dual-Mode Frontend API:** Next.js API routes proxy to `BACKEND_API_URL` when deployed externally, falling back seamlessly to serverless edge inference (`ml_weights.json`) on Vercel.

## Technology Stack
- **ML & Data:** Python `3.11+`, Pandas, NumPy, Scikit-learn, XGBoost, LightGBM *(notebook)*, CatBoost *(notebook)*, Matplotlib, Seaborn
- **Backend:** FastAPI, Uvicorn, Pydantic v2, Pytest, `httpx`, Docker
- **Frontend:** Next.js `16.4` (App Router), React `19`, TypeScript `5`, Tailwind CSS `4`, Lucide React
- **Hosting:** Vercel (frontend + serverless routes); Dockerfiles included for container hosting

## Dataset
- **File:** `Used_Car_Price_Prediction.csv` (`7,400` rows, `29` raw columns)
- **Target Variable:** `sale_price` (INR integer)
- **Dropped Columns (`8`):** `emi_starts_from`, `booking_down_pymnt`, `broker_quote`, `rto`, `variant`, `ad_created_on`, `car_name`, `original_price`
- **Features Used:** `19` raw attributes (e.g., `yr_mfr`, `kms_run`, `times_viewed`, `total_owners`, `fuel_type`, `transmission`, `body_type`, `city`, `registered_state`, `registered_city`, `make`, `model`, `car_rating`, `source`, `car_availability`, boolean inspection flags)

## Data Preprocessing & Feature Engineering (`81` Dimensions)
Implemented in [`generate_artifacts.py`](./generate_artifacts.py) and replicated at inference in [`backend/app/pipeline.py`](./backend/app/pipeline.py):
1. `SimpleImputer(strategy="mean")` on numerical columns and `SimpleImputer(strategy="most_frequent")` on categorical/boolean columns.
2. `OneHotEncoder(drop="first", handle_unknown="ignore")` on `14` low-cardinality columns.
3. `TargetEncoder(smooth="auto", cv=5, target_type="continuous", random_state=42)` on high-cardinality `registered_city` and `model`.
4. Concatenation and strict reindexing to the exact `81`-column `feature_order` saved in `artifacts/meta.json`.

## Algorithms Used & Model Evaluation (Verified Notebook Outputs)
All values below are copied **verbatim** from executed cells in [`CarPriceValidation.ipynb`](./CarPriceValidation.ipynb) (`80/20` split, `5,920` train / `1,480` test, `random_state=42`).

| Model | Notebook Train R² | Notebook Test R² | Notes |
|---|---:|---:|---|
| **`XGBRegressor`** (`n_estimators=1001, lr=0.03, max_depth=6`) | `0.9927` | **`0.9245`** | Champion serialized artifact (`xgb_model.pkl`) |
| `VotingRegressor` (RF, LGBM, GB, CatBoost, XGB) | `0.9760` | `0.9202` | Notebook ensemble benchmark |
| `GradientBoostingRegressor` (`n_estimators=3000, lr=0.1`) | `0.9941` | `0.9144` | Notebook benchmark (high train–test gap) |
| `CatBoostRegressor` (`iterations=1000, depth=6`) | `0.9523` | `0.9102` | Notebook benchmark |
| `LGBMRegressor` (`n_estimators=1000, lr=0.03, max_depth=6`) | `0.9690` | `0.9054` | Notebook benchmark |
| `StackingRegressor` (final=`XGBRegressor`) | `0.9434` | `0.8797` | Notebook benchmark |
| `RandomForestRegressor` (`n_estimators=101`) | `0.8868` | `0.8793` | Notebook benchmark |
| `RidgeCV` (`cv=10`) | `0.8328` | `0.8521` | L2 regularized linear baseline |
| `LinearRegression` (OLS) | `0.8330` | `0.8516` | Baseline linear model |
| `DecisionTreeRegressor` (tuned: `max_depth=10, leaf=8`) | `0.8680` | `0.8515` | Unpruned tree: Train `1.0000` / Test `0.7868` |
| `SVR` (scaled `X` and `y`) | `0.8565` | `0.8511` | Evaluated on scaled target |
| `BaggingRegressor` (`RidgeCV`, `n_estimators=101`) | `0.8194` | `0.8506` | `OOB = 0.8004` |
| `KNeighborsRegressor` (`k=31` via GridSearchCV) | `0.7470` | `0.7568` | Default `k=5` scored Test `R² = 0.7194` |
| `ElasticNetCV` (`cv=10, l1_ratio=0.5`) | `0.7150` | `0.7448` | Linear baseline |
| `LassoCV` (`cv=10`) | `0.7151` | `0.7448` | Linear baseline |
| `AdaBoostRegressor` (`n_estimators=1000`, scaled) | `-0.3046` | `-0.5943` | Performed worse than mean baseline in notebook |

> **Metrics Pending Recomputation:** Earlier README/UI drafts listed `MAE`, `RMSE`, `Adjusted R²`, `Extra Trees`, and `Huber` figures that are **not** computed in the checked-in `CarPriceValidation.ipynb`. They have been removed from this README until recomputed and logged reproducibly inside a leak-free training script.

## Project Architecture
```mermaid
flowchart LR
    Data["Used_Car_Price_Prediction.csv<br/>(7,400 rows)"] --> Train["generate_artifacts.py<br/>(81-Feature Pipeline + XGBoost)"]
    Train --> Art["artifacts/*.pkl + meta.json"]
    Art --> API["FastAPI Backend<br/>(backend/app/main.py)"]
    UI["Next.js 16 Frontend<br/>(car-worth.vercel.app)"] --> Route["/api/predict Route Handler"]
    Route -->|If BACKEND_API_URL set| API
    Route -->|Standalone Vercel fallback| Edge["ml_weights.json<br/>(Linear Approximation)"]
```

## Repository Structure
```text
CarWorth/
├── artifacts/                    # Serialized imputers, encoders, xgb_model.pkl, meta.json
├── backend/
│   ├── app/                      # config.py, main.py, pipeline.py, schemas.py
│   ├── tests/test_pipeline.py    # Pytest pipeline & API validation tests
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── src/app/api/              # health, options, predict Next.js route handlers
│   ├── src/components/           # Form, ResultCard, ModelBenchmark, etc.
│   ├── src/lib/                  # api.ts, models.ts, meta.json, ml_weights.json
│   ├── Dockerfile
│   └── package.json
├── docs/                         # UI screenshots & benchmark graphics
├── CarPriceValidation.ipynb      # Model exploration notebook (94 cells)
├── generate_artifacts.py         # Training & artifact export script
├── Used_Car_Price_Prediction.csv # Dataset (7,400 rows, 29 columns)
├── LICENSE                       # MIT License
└── README.md
```

## Installation & Local Setup
### Backend (FastAPI)
```bash
git clone https://github.com/YogeshKshirsagar-2512/CarWorth.git
cd CarWorth
python -m venv .venv
# Windows: .venv\Scripts\activate   |   Linux/macOS: source .venv/bin/activate
pip install -r backend/requirements.txt
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000 --reload
```
### Frontend (Next.js)
```bash
cd frontend
npm install
# Optional: set BACKEND_API_URL=http://127.0.0.1:8000 in .env.local to use FastAPI directly
npm run dev
```
*(Note: Local venv install and `npm run dev` were not executed during this audit; `car-worth.vercel.app` live endpoints `/api/health` and `/api/predict` were verified `200 OK`.)*

## REST API Usage
```bash
curl -X POST http://127.0.0.1:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"make":"maruti","model":"swift","yr_mfr":2019,"kms_run":42000,"fuel_type":"petrol","transmission":"manual","body_type":"hatchback","total_owners":1,"city":"new delhi","registered_state":"delhi","registered_city":"delhi","car_rating":"great","model_id":"xgboost"}'
```

## Testing
```bash
pytest backend/tests/test_pipeline.py -v
```
Tests verify `(5, 81)` transform output shape, exact `meta.json` column alignment, positive finite predictions, `format_inr()`, `/health`, `/options`, `/predict`, and `422` validation failures.

## Limitations
- **Pre-split Preprocessing Leakage:** Imputers, one-hot encoder, and `TargetEncoder` are currently fit before `train_test_split`, which can optimistically inflate test $R^2$.
- **Fallback Inference Gap:** Without a live hosted FastAPI URL, Vercel serves a linear dot-product approximation rather than the tree-based XGBoost model (live test: `Maruti Swift 2019` preset displayed `₹5,34,000` while `/api/predict` returned `₹4,60,000`).
- **Simulated Model Switcher:** Switching between models applies static multipliers to one model output instead of loading 15 separate trained artifacts.
- **Dirty Raw Strings in Dropdowns:** `registered_city` retains uncleaned strings (`-do`, `banglore-cafe dly`) and mixed casing (`Bmw`, `Mg`).
- **Minor UI Copy Mismatch:** Hero displays `13 Models` while the selector lists `15 algorithms`.
- **Static Market Snapshot:** Does not reflect real-time 2026+ resale depreciation, insurance, or regional supply shifts.

## Future Improvements
1. Wrap all preprocessing inside `sklearn.pipeline.Pipeline` + `ColumnTransformer` fit strictly on `X_train, y_train`, and recompute/log real `MAE`, `RMSE`, and `Adjusted R²`.
2. Deploy the FastAPI Docker container (Render / Fly.io) and wire `BACKEND_API_URL` on Vercel so production executes true `xgb_model.pkl` inference.
3. Either serialize the top 3 real models (XGBoost, RidgeCV, DecisionTree) or remove simulated model multipliers from the UI.
4. Clean raw `registered_city` / casing values, reconcile `13 vs 15` copy, and pin exact dependency versions in `backend/requirements.txt`.
5. Add a GitHub Actions CI workflow running `pytest` and `npm run lint`.

## Author
**Yogesh Kshirsagar** — B.Tech CSE (AI/ML) '29, MIT Academy of Engineering, Pune  
[GitHub](https://github.com/YogeshKshirsagar-2512) · [LinkedIn](https://www.linkedin.com/in/yogesh-kshirsagar-5a612a3b1)

## License
[MIT License](./LICENSE)
