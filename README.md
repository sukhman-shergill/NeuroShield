# NeuroShield NIDS

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/release/python-3100/)
[![TensorFlow 2.15](https://img.shields.io/badge/TensorFlow-2.15-FF6F00.svg?logo=tensorflow)](https://www.tensorflow.org/)
[![React 19](https://img.shields.io/badge/React-19-61DAFB.svg?logo=react)](https://react.dev/)
[![Flask 3.0](https://img.shields.io/badge/Flask-3.0-white.svg?logo=flask)](https://flask.palletsprojects.com/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg?logo=docker)](https://docs.docker.com/compose/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

**NeuroShield** is a real-time Network Intrusion Detection System (NIDS) powered by a hybrid **CNN-BiLSTM-Attention** deep learning classifier. It features a live Security Operations Center (SOC) dashboard, an 18-endpoint REST API for real-time classification, and a built-in explainability engine that surfaces *why* a connection was flagged.

> **Project Context:** Developed as a Summer Training Project by **Sukhman Singh** at **C-DAC Mohali**.
> - 📄 **Full Technical Report:** [NEUROSHIELD_PROJECT_REPORT.pdf](NEUROSHIELD_PROJECT_REPORT.pdf)
> - 🗺️ **Detailed Architecture Guide:** [project_explanation.md](project_explanation.md)
> - 🔬 **Design Decision Log (ADR):** [RESEARCH_NOTES.md](RESEARCH_NOTES.md)

---

## 🧠 System Architecture

```mermaid
graph TD
    A[Raw Packet Stream] --> B(Flask API Engine)
    B --> V{Input Validator}
    V --> C{Data Preprocessor}
    C -->|Log Scales & Category Encodings| D[CNN: Spatial Feature Extraction]
    D --> E[Bi-LSTM: Temporal Trend Analysis]
    E --> F[Bahdanau Attention Layer]
    F --> G[Dense Softmax Classifier]
    G -->|Threat Probabilities| H(SOC Telemetry Queue)
    G --> X[Explainability Engine]
    X -->|Attention Weights + Feature Importance| H
    H --> I[React SOC Dashboard]
```

### Deep Learning Pipeline *(matches `config.py`, `src/model.py`, `run_pipeline.py`)*

```
Input:      (10, 42)                                 ← 10-record window × 42 features
Conv1D(128, k=3) → BN → ReLU → SpatialDropout1D(0.2) → (10, 128)
Conv1D(256, k=3) → BN → ReLU → MaxPool1D(2)          → (5, 256)
→ SpatialDropout1D(0.2)
BiLSTM(256) → Dropout(0.15)                          → (5, 512)
AttentionLayer (Bahdanau-style)                      → (512,)
Dense(256, relu) → Dropout(0.15)                     → (256,)
Dense(128, relu) → Dropout(0.15)                     → (128,)
Dense(5, softmax)                                    → (5,)

Total Parameters: ~1.6M (1,595,013 total: 1,594,245 trainable, 768 non-trainable)
Loss:   FocalLoss(γ=1.5, α=sqrt_class_weights, ε=0.05) ← improves minority-class recall
        Recorded α (models/model_metadata.json): [1.38, 0.66, 0.72, 0.97, 2.94] for [DoS, Normal, Probe, R2L, U2R]
Metric: MacroF1Score (EarlyStopping monitor: val_macro_f1)
```

**Why this architecture?** See [RESEARCH_NOTES.md](RESEARCH_NOTES.md) for detailed justifications of every design decision.

---

## 📊 Training Results (UNSW-NB15)

> Model trained on Google Colab T4 GPU (`34` epochs, `~255 s`, batch size `256`, Adam `lr=0.001`). Training: `~82,000` records (`15%` validation split), Test: `~175,000` records.

| Metric | Score |
|--------|-------|
| **Overall Accuracy** | 78.11% |
| **Weighted F1** | 78.54% |
| **Macro F1** | 60.29% |

| Class | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| **DoS** | 0.31 | 0.51 | 0.39 | 12,264 |
| **Normal** | 0.91 | 0.92 | 0.92 | 55,991 |
| **Probe** | 0.85 | 0.85 | 0.85 | 70,675 |
| **R2L** | 0.72 | 0.52 | 0.60 | 35,139 |
| **U2R** | 0.21 | 0.33 | 0.26 | 1,263 |

> *Note:* Square-root frequency class weights (`np.sqrt(counts)` in `run_pipeline.py`) paired with Focal Loss (`γ=1.5`) and label smoothing (`ε=0.05`) are used to improve minority-class recall (`DoS`, `U2R`) without synthetic oversampling.

---

## 🛡️ Traffic Classification Categories (UNSW-NB15 → 5-Class Schema)

UNSW-NB15 contains 9 attack categories plus `Normal`. To preserve a compact 5-class SOC severity schema (compatible with classic NIDS taxonomies), `config.py` applies the exact mapping below:

| Output Class | Mapped UNSW-NB15 Categories (`config.py`) | Description | Severity |
|--------------|-------------------------------------------|-------------|----------|
| **Normal** | `Normal` | Safe, standard connection profiles | Benign |
| **DoS** | `DoS` | Denial of Service resource exhaustion | Critical |
| **Probe** | `Fuzzers`, `Reconnaissance`, `Analysis`, `Generic` | Scanning, fuzzing, analysis, and generic probes | High |
| **R2L** | `Exploits`, `Backdoor` / `Backdoors` | Remote vulnerability exploitation and backdoors | High |
| **U2R** | `Shellcode`, `Worm` / `Worms` | Shellcode execution and worm propagation | Critical |

---

## 🗂️ Dataset Support

NeuroShield is configured for **UNSW-NB15**, a realistic modern network traffic dataset:

```bash
# 1. Download CSV files from:
#    https://research.unsw.edu.au/projects/unsw-nb15-dataset
#    or https://www.kaggle.com/datasets/mrwellsdavid/unsw-nb15

# 2. Place in data/raw/:
#    UNSW_NB15_training-set.csv
#    UNSW_NB15_testing-set.csv
```

---

## 📂 Repository Layout

```
NeuroShield/
├── .github/
│   ├── CONTRIBUTING.md           # Development setup and code style
│   ├── ISSUE_TEMPLATE/           # Bug report and feature request templates
│   └── PULL_REQUEST_TEMPLATE.md
├── api/
│   └── engine.py                 # Flask REST API (18 endpoints)
├── frontend/
│   └── src/components/           # React SOC Dashboard (10 views)
├── src/
│   ├── model.py                  # CNN-BiLSTM-Attention architecture
│   ├── losses.py                 # FocalLoss implementation
│   ├── metrics.py                # MacroF1Score custom metric
│   ├── explainer.py              # Attention + feature importance explainability
│   ├── data_loader.py            # UNSW-NB15 loader
│   ├── preprocessor.py           # Feature engineering pipeline
│   ├── sequence_builder.py       # Sliding window sequence construction
│   ├── predictor.py              # Inference engine
│   └── evaluator.py              # Evaluation + visualization generation
├── tests/                        # Unit tests (pytest)
├── utils/                        # Logger + visualization helpers
├── RESEARCH_NOTES.md             # Architecture decision record (ADR)
├── docker-compose.yml            # One-command Docker deployment
├── Dockerfile.api                # Flask API container
├── run_pipeline.py               # Training / evaluation / predict CLI
├── simulate_attacks.py           # Real-time attack traffic simulator
└── start.py                      # Unified dev launcher (Flask + Vite)
```

---

## 🚀 Quick Start

### Option A: Docker (Recommended for Demos)

```bash
# Requires trained model in models/
docker compose up --build
```

- **SOC Dashboard**: `http://localhost:3000`
- **Flask API**: `http://localhost:5000`
- **Health Check**: `http://localhost:5000/health`

### Option B: Local Development

#### 1. Backend Setup

```bash
git clone https://github.com/sukhman-shergill/NeuroShield.git
cd NeuroShield

python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

#### 2. Frontend Setup

```bash
cd frontend && npm install && cd ..
```

#### 3. Train the Model

```bash
# Validate pipeline first (no training):
python run_pipeline.py --mode train --dry-run

# Train the model (requires UNSW-NB15 files in data/raw/):
python run_pipeline.py --mode train
```

#### 4. Launch the SOC Dashboard

```bash
python start.py
```

---

## 🔌 API Reference

### Classify a Connection

```bash
POST /predict
Content-Type: application/json

{
  "dur": 0.12, "proto": "tcp", "service": "http",
  "state": "FIN", "spkts": 4, "dpkts": 2,
  ...  # all 42 UNSW-NB15 features
}
```

Response:
```json
{
  "status": "success",
  "prediction": {
    "predicted_class": "Normal",
    "confidence": 0.9823,
    "all_probabilities": {"Normal": 0.9823, "DoS": 0.012, ...}
  }
}
```

### Explain a Prediction

```bash
POST /explain
Content-Type: application/json
{ ... same as /predict ... }
```

Response:
```json
{
  "prediction": { "predicted_class": "DoS", "confidence": 0.97 },
  "attention_explanation": {
    "top_time_steps": [{"step": 9, "weight": 0.42, "relative_importance": 1.0}],
    "summary": "Model focused primarily on the most recent connection (weight: 0.42)"
  },
  "feature_explanation": {
    "top_features": [
      {"feature": "sbytes", "importance": 0.31, "direction": "increases_risk"},
      {"feature": "rate", "importance": 0.28, "direction": "increases_risk"}
    ],
    "summary": "Top drivers: sbytes, rate. Baseline confidence: 97.0%"
  }
}
```

---

## ⚡ Real-Time Attack Simulation

```bash
# Interactive menu
python simulate_attacks.py

# Automated continuous stream (90% Normal, 10% attacks)
python simulate_attacks.py --attack auto

# Targeted attack type with duration
python simulate_attacks.py --attack DoS --duration 60
```

---

## ⚙️ CI/CD & Testing

```bash
# Run all Python unit tests
python -m pytest tests/ -v

# Validate pipeline without training
python run_pipeline.py --mode train --dry-run

# TypeScript lint + production build
cd frontend && npm run lint && npm run build
```
