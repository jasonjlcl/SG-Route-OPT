# ML operations reference

## ML Lifecycle (MVP)

Frontend admin page: `/ml`

Capabilities:

- Model registry listing and metrics
- Train model as background job (`POST /api/v1/ml/models/train`)
- Set active/canary rollout (`POST /api/v1/ml/rollout`)
- Upload actuals CSV (`POST /api/v1/ml/actuals/upload`)
- Latest MAE/MAPE + drift snapshot (`GET /api/v1/ml/metrics/latest`)
- Baseline vs ML formal evaluation (`GET /api/v1/ml/evaluation/compare`)
- Evaluation report package generation (`POST /api/v1/ml/evaluation/run`)
- Local/dev scheduler thread for monitoring + retrain checks
- Cloud production scheduler via Cloud Scheduler -> `POST /api/v1/ml/drift-report`

Evaluation dashboard page: `/evaluation` (requires `FEATURE_EVAL_DASHBOARD=true`)

API endpoints:

- `GET /api/v1/evaluation/prediction?limit=5000`
- `POST /api/v1/evaluation/run`

### Formal Evaluation KPIs

The evaluation pipeline compares fallback baseline vs selected ML model across:

- `MAE (s)`
- `MAPE (%)`
- `RMSE (s)`
- `P90 Absolute Error (s)`
- `Within 15% Error Rate`

It also outputs segmented metrics (`peak/off-peak`, `short/long haul`) and uncertainty-aware prediction samples.

### Baseline vs ML Compare

```bash
curl "http://localhost:8000/api/v1/ml/evaluation/compare?days=30&limit=5000"
```

### Generate Evaluation Report Package

```bash
curl -X POST "http://localhost:8000/api/v1/ml/evaluation/run" \
  -H "Content-Type: application/json" \
  -d '{"days":30,"limit":5000,"model_version":null}'
```

### ML Training Script

Train a baseline model from historical OD data:

```bash
cd backend
python -m app.ml.train --input ./historical_routes.csv
```

Required columns:

- `origin_lat, origin_lon, dest_lat, dest_lon`
- `base_duration_s, timestamp, actual_duration_s`
- optional `distance_m`

Artifacts are saved in `backend/app/ml/artifacts/`.
Each run writes:

- `model.pkl`
- `metrics.json`
- `feature_schema.json`
- `version.txt`

### ML Uplift Data + Training Scripts

Collect cost-aware Google samples:

```bash
cd backend
python -m ml_uplift.collect_samples --dataset-id 1 --sample-elements 25
```

Train uplift model:

```bash
cd backend
python -m ml_uplift.train --min-rows 120
```

Uplift samples are stored at `backend/data/ml_uplift/samples.csv`.
Uplift artifacts are stored at `backend/app/ml_uplift/artifacts/`.

See the [training guide](ML_TRAINING_GUIDE.md) for practical model setup, [evaluation guide](EVALUATION.md) for reported evidence, and [cloud deployment archive](DEPLOYMENT.md) for historical infrastructure.
