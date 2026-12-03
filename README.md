# Real-Time Payment Fraud & Risk Scoring Engine

An end-to-end real-time payment fraud detection and risk decisioning system built with streaming ingestion, low-latency online features, cost-aware modeling, SHAP explainability, immutable audit logging, and drift monitoring.

## Overview

Payment risk systems fail in production not because of weak offline models alone, but because of stale features, training-serving skew, unexplained blocks, and shifting fraud patterns. This project simulates realistic payment traffic and delayed chargeback feedback to demonstrate a production-style ML workflow:

- **Event Ingestion & Streaming:** Generates normal and adversarial payment events (card testing, velocity bursts, device/location shifts) into Redpanda/Kafka alongside delayed fraud/chargeback labels.
- **Online & Point-in-Time Features:** Computes sliding-window velocity and behavioral features (5m, 1h, 24h) in Redis while enforcing strict point-in-time historical feature generation and offline-to-online parity checks.
- **Cost-Aware Modeling & Decisioning:** Trains a LightGBM classifier and anomaly model using chronological train/validation/test splits, tuning thresholds for expected financial loss and mapping scores to `APPROVE`, `CHALLENGE`, or `DECLINE`.
- **Scoring API, Explainability & Audit Log:** Serves real-time predictions via FastAPI with top SHAP reason codes, model version metadata, and append-only audit records in Postgres/Parquet.
- **Monitoring & Retraining:** Tracks score/feature drift (PSI/KS), latency percentiles (`p50`/`p95`/`p99`), and champion-vs-challenger retraining with a Streamlit dashboard.

## Repository Structure

```text
realtime-payment-fraud-engine/
├── configs/                # Feature windows, decision thresholds, generator profiles
├── dashboard/              # Streamlit UI for live traffic, scoring & drift monitoring
├── scripts/                # End-to-end demo runner, load test & backtest scripts
├── src/
│   ├── common/             # Shared Pydantic schemas, config loaders & logging
│   ├── generator/          # Synthetic payment & fraud attack event producer
│   ├── streaming/          # Stream consumer computing sliding windows into Redis
│   ├── features/           # Point-in-time historical builder & parity tests
│   ├── training/           # Out-of-time splits, model training & threshold tuning
│   ├── serving/            # FastAPI /score service, SHAP explainer & audit sink
│   └── monitoring/         # Drift checks (PSI/KS), latency metrics & retrain loop
├── tests/                  # Unit, leakage, feature-parity & API tests
├── docker-compose.yml      # Local infrastructure (Redpanda, Redis, Postgres)
└── pyproject.toml          # Dependencies, lint/test config & project metadata
```

## Quick Start (Local Development)
### Prerequisites
- Python 3.11+
- Docker and Docker Compose
- uv or pip

## 1. Start Infrastructure
```bash
docker compose up -d
```

### 2. Install Dependencies
```bash
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -e ".[dev]"
```

### 3. Run Tests & Core Workflows
```bash
# Run unit, leakage, and parity tests
pytest

# Generate sample stream & build point-in-time training dataset (example workflow)
python -m src.generator.run --events 10000
python -m src.features.build_offline
python -m src.training.train

# Start the scoring API
uvicorn src.serving.app:app --reload --port 8000
```
