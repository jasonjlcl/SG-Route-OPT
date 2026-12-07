# API reference

For interactive schemas, start the [local backend](CONFIGURATION.md) and open `http://localhost:8000/docs`. The worker callback belongs to cloud job orchestration. Use [the deployment archive](DEPLOYMENT.md) for its historical configuration.

## API Endpoints

- `POST /api/v1/datasets/upload`
- `GET /api/v1/datasets/{dataset_id}`
- `GET /api/v1/datasets/{dataset_id}/stops?status=...`
- `POST /api/v1/datasets/{dataset_id}/geocode?failed_only=true|false`
- `POST /api/v1/stops/{stop_id}/geocode/manual`
- `POST /api/v1/datasets/{dataset_id}/optimize`
- `POST /api/v1/datasets/{dataset_id}/optimize/ab-test`
- `POST /api/v1/jobs/optimize`
- `GET /api/v1/jobs/{job_id}`
- `GET /api/v1/jobs/{job_id}/events`
- `GET /api/v1/jobs/{job_id}/file`
- `POST /tasks/handle` (Cloud Tasks worker callback with OIDC auth)
- `GET /api/v1/plans/{plan_id}`
- `POST /api/v1/plans/{plan_id}/routes/{route_id}/resequence`
- `GET /api/v1/plans/{plan_id}/export?format=csv|pdf`
- `POST /api/v1/plans/{plan_id}/export?format=pdf`
- `GET /api/v1/plans/{plan_id}/export/driver-csv`
- `GET /api/v1/plans/{plan_id}/map-snapshot`
- `GET /api/v1/plans/{plan_id}/map.png`
- `POST /api/v1/plans/{plan_id}/map.png`
- `GET /api/v1/ml/models`
- `GET /api/v1/ml/config`
- `POST /api/v1/ml/config`
- `POST /api/v1/ml/models/train`
- `POST /api/v1/ml/models/train/vertex`
- `POST /api/v1/ml/rollout`
- `POST /api/v1/ml/actuals/upload`
- `GET /api/v1/ml/metrics/latest`
- `POST /api/v1/ml/drift-report`
- `GET /api/v1/ml/evaluation/compare`
- `POST /api/v1/ml/evaluation/run`
- `GET /api/v1/health`
- `GET /health/live`
- `GET /health/ready`

## Curl Examples

Use the dataset ID returned by upload. These examples assume a fresh local database where the first dataset has ID 1. Set `JOBS_FORCE_INLINE=true` for a key-free local demo without a worker.

### Upload

```bash
curl -X POST "http://localhost:8000/api/v1/datasets/upload" \
  -F "file=@./sample_stops.csv" \
  -F "exclude_invalid=true"
```

### Run Geocode

```bash
curl -X POST "http://localhost:8000/api/v1/datasets/1/geocode"
# => { "job_id": "...", ... }
curl "http://localhost:8000/api/v1/jobs/<job_id>"
```

### Optimize

```bash
curl -X POST "http://localhost:8000/api/v1/datasets/1/optimize" \
  -H "Content-Type: application/json" \
  -d '{
    "depot_lat": 1.3521,
    "depot_lon": 103.8198,
    "fleet": {"num_vehicles": 2, "capacity": 25},
    "workday_start": "08:00",
    "workday_end": "18:00",
    "solver": {"solver_time_limit_s": 15, "allow_drop_visits": true},
    "use_live_traffic": false
  }'
# => { "job_id": "...", ... }
curl "http://localhost:8000/api/v1/jobs/<job_id>"
```

### Start Optimize Pipeline via Jobs API

```bash
curl -X POST "http://localhost:8000/api/v1/jobs/optimize" \
  -H "Content-Type: application/json" \
  -d '{
    "dataset_id": 1,
    "depot_lat": 1.3521,
    "depot_lon": 103.8198,
    "fleet_config": {"num_vehicles": 2, "capacity": 25},
    "workday_start": "08:00",
    "workday_end": "18:00",
    "solver": {"solver_time_limit_s": 20, "allow_drop_visits": true},
    "use_live_traffic": false
  }'
```

## Driver Pack Exports

Backend exports now include:

- `GET /api/v1/plans/{plan_id}/export?format=pdf&profile=driver`
  - Combined Driver Route Pack PDF
- `GET /api/v1/plans/{plan_id}/export?format=pdf&profile=driver&vehicle_idx={i}`
  - Per-vehicle Driver PDF
- `GET /api/v1/plans/{plan_id}/export?format=csv`
  - Planner CSV
- `GET /api/v1/plans/{plan_id}/export/driver-csv`
  - Driver CSV
- `GET /api/v1/plans/{plan_id}/map-snapshot?vehicle_idx={i}`
  - Cached route map snapshot (SVG)
- `GET /api/v1/plans/{plan_id}/map.png?mode=all|single&route_id=...`
  - Cached route map image (PNG)
- `POST /api/v1/plans/{plan_id}/export?format=pdf...`
  - Async PDF generation job
- `POST /api/v1/plans/{plan_id}/map.png?mode=...`
  - Async map PNG generation job

PDF notes:

- HTML template: `backend/app/templates/driver_pack.html`
- Renderer: WeasyPrint when native libs are present
- Safe fallback: ReportLab PDF if WeasyPrint runtime libs are unavailable
- Map embedding prefers Playwright-rendered PNG (`/print/map`) when available
- Phone actions are direct `tel:` links only (no Twilio dependency)

### View Job Progress

- Poll: `GET /api/v1/jobs/{job_id}`
- Stream: `GET /api/v1/jobs/{job_id}/events` (SSE)
- Download generated artifact: `GET /api/v1/jobs/{job_id}/file`
- Job payload includes `progress_pct`, `current_step`, step state map, and error metadata (`error_code`, `error_detail`).
