# Configuration and local development

## Environment

Copy the configuration template. The backend reads `.env` from its working directory, so also make settings available when you start it from `backend/` (for example by exporting the values in the shell).

```bash
cp .sample.env .env
```

Core env vars:

- `GCP_PROJECT_ID`
- `GCP_REGION` (default `asia-southeast1`)
- `GCS_BUCKET` (for example `gs://route_app`)
- `MAPS_STATIC_API_KEY`
- `ONEMAP_EMAIL`
- `ONEMAP_PASSWORD`
- `FEATURE_GOOGLE_TRAFFIC` (`true`/`false`, default `false`)
- `FEATURE_ML_UPLIFT` (`true`/`false`, default `false`)
- `FEATURE_EVAL_DASHBOARD` (`true`/`false`, default `false`)
- `GOOGLE_ROUTES_API_KEY` (server-side only; preferred)
- `GOOGLE_MAPS_API_KEY` (legacy alias; server-side only)
- `GOOGLE_ROUTES_REGION` (label/config, default `asia-southeast1`)
- `GOOGLE_ROUTING_PREFERENCE` (`TRAFFIC_AWARE` or `TRAFFIC_AWARE_OPTIMAL`)
- `GOOGLE_MATRIX_MAX_ELEMENTS` (default `25`, matrix guardrail)
- `GOOGLE_CACHE_TTL_SECONDS` (default `600`)
- `GOOGLE_TRAFFIC_MODE` (legacy alias for routing preference)
- `GOOGLE_MAX_ELEMENTS_PER_JOB` (legacy alias for matrix cap)
- `GOOGLE_TIMEOUT_SECONDS` (default `20`)
- `GOOGLE_RATE_LIMIT_QPS` (default `5`)

ML and rollout options:

- `FEATURE_VERTEX_AI` (`true`/`false`, default `false`)
- `FEATURE_VERTEX_BATCH_OVERRIDE` (`true`/`false`, default `false`; controls async matrix override via Vertex batch prediction)
- `VERTEX_MODEL_DISPLAY_NAME` (default `route-time-regressor`)
- `VERTEX_BATCH_MACHINE_TYPE` (default `n1-standard-4` for custom-model batch prediction)
- `VERTEX_BATCH_STARTING_REPLICA_COUNT` (default `1`)
- `VERTEX_BATCH_MAX_REPLICA_COUNT` (default `1`)
- `VERTEX_BATCH_TIMEOUT_SECONDS` (default `300`, max wait for Vertex batch job before falling back)
- `VERTEX_BATCH_POLL_INTERVAL_SECONDS` (default `5`)
- `VERTEX_BATCH_OUTPUT_WAIT_SECONDS` (default `30`, extra wait after batch success for JSONL outputs to appear in GCS)
- `ML_DRIFT_THRESHOLD`
- `ML_RETRAIN_MIN_ROWS`

Queue/scheduler/security options:

- `CLOUD_TASKS_QUEUE` (default `routeapp-queue`)
- `CLOUD_TASKS_SERVICE_ACCOUNT` (used for OIDC on `/tasks/handle`)
- `CLOUD_TASKS_AUDIENCE` (optional, defaults to `${APP_BASE_URL}/tasks/handle`)
- `API_SERVICE_ACCOUNT_EMAIL` (service account email used for IAM signed URL fallback in Cloud Run)
- `TASKS_AUTH_REQUIRED` (default `true`)
- `SCHEDULER_TOKEN` (optional unless the weekly drift scheduler is enabled; shared secret for `/api/v1/ml/drift-report`)

General runtime options:

- `REDIS_URL` (default `redis://redis:6379/0`)
- `DATABASE_URL` (default `sqlite:///./app.db`; for cloud use Postgres, e.g. `postgresql+psycopg://...`)
- `ALLOWED_ORIGINS` (default `http://localhost:5173`)
- `APP_BASE_URL` (default `http://localhost:8000`)
- `FRONTEND_BASE_URL` (default `http://localhost:5173`; set to the dedicated frontend URL only when not serving the bundled UI from backend Cloud Run)
- `JOBS_FORCE_INLINE` (set `true` for local/test to execute queued steps inline)
- `SIGNED_URL_TTL_SECONDS` (default `3600`)
- `OPTIMIZE_LATENCY_WARN_SECONDS` (default `1200`, emits slow-optimize warning log marker for alerting)
- `OPTIMIZE_MAX_STOPS` (default `50`, tuned for the 512Mi single-instance cloud profile; rejects oversized optimize/ab-test requests early)
- `OPTIMIZE_MAX_MATRIX_ELEMENTS` (default `2500`, tuned O(N^2) cap; rejects requests with infeasible matrix size early)

If OneMap credentials are empty, backend automatically uses deterministic mock geocoding/routing for local development.

## Local Run

### Backend

Use Python 3.11. Create a virtual environment before installing dependencies. For a no-Redis local demo, export `JOBS_FORCE_INLINE=true` before launching the API. Without OneMap credentials, the workflow uses deterministic mock geocoding and routing. Bind to loopback when running sample datasets on your machine.

```bash
cd backend
python -m pip install -r requirements.txt
python -m alembic -c alembic.ini upgrade head
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

If you already have a legacy local SQLite DB created before Alembic was added, stamp it once before upgrading:

```bash
cd backend
python -m alembic -c alembic.ini stamp 4a6adfe08937
python -m alembic -c alembic.ini upgrade head
```

### Worker (for async queue)

```bash
cd backend
rq worker default --url redis://localhost:6379/0
```

Queue behavior:
- Local mode (`APP_ENV=dev`): async jobs are queued to Redis/RQ.
- Cloud mode (`APP_ENV=prod`/`staging`): async jobs are queued to Cloud Tasks.
- `JOBS_FORCE_INLINE=true` is only for tests/dev overrides.

### Frontend

```bash
cd frontend
npm install
npm run dev -- --host 127.0.0.1 --port 5173
```

Open `http://localhost:5173`. If you use a different frontend port, add its origin to `ALLOWED_ORIGINS`.

## Docker

```bash
docker compose up --build
```

Services:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:8000`
- Redis: `localhost:6379`
- Worker: RQ queue worker for async jobs

## Input File Format

CSV or XLSX. Columns are case-insensitive.

Required:

- `stop_ref`
- `address` or `postal_code` (at least one)

Optional:

- `demand` (default 0)
- `service_time_min` (default 0)
- `tw_start` (`HH:MM`)
- `tw_end` (`HH:MM`)
- `phone`
- `contact_name`

### Sample CSV

```csv
stop_ref,address,postal_code,demand,service_time_min,tw_start,tw_end,phone,contact_name
S1,10 Bayfront Avenue,,1,5,09:00,12:00,,Demo Stop A
S2,1 Raffles Place,,2,8,10:00,15:30,,
S3,,768024,1,6,09:30,16:00,,Demo Stop C
```

### Sample Data Pack

Ready-to-use datasets are in `sample_data/`:

- `sample_data/stops_valid_small.csv` (12-stop clean dataset)
- `sample_data/stops_valid_30.csv` (30-stop valid dataset)
- `sample_data/stops_mixed_invalid.csv` (intentional validation failures)
- `sample_data/README.md` (quick test flow)

## Tests

Run `npm test` in `frontend/` for the frontend suite.

```bash
cd backend
pytest
```

Included tests:

- validation rules
- OneMap client (mocked behavior)
- VRPTW synthetic feasibility
- API smoke flow (upload -> geocode -> optimize -> results -> exports)

See the [sample data guide](../sample_data/README.md) and [ML training guide](ML_TRAINING_GUIDE.md) for additional workflows.
