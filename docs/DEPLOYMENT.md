# Archived cloud deployment and operations

## Cloud Status

SG Route cloud hosting was decommissioned on May 2, 2026 to stop recurring cloud costs.

- The Cloud Run API/web service, migration job, Cloud Tasks queue, Cloud SQL instance, GCS buckets, BigQuery dataset, Container Registry image, domain mappings, and SG Route Secret Manager secrets were deleted.
- The custom domains `app.sgroute.com` and `api.sgroute.com` are no longer mapped to Cloud Run.
- A local decommission backup was written to `C:\sgroute_cloud_backup_20260502-152221`.
- The backup includes the `route_app` bucket contents, a Cloud SQL `routeapp` SQL export, and the BigQuery `eta_sg.onemap_eta_training` CSV export.
- Use local SQLite/Postgres for development unless you intentionally decide to re-enable paid cloud hosting.

## Archived GCP Deployment (Paid Cloud)

Do not run these scripts unless you intentionally want to recreate paid GCP resources.

Scripts:

- Deploy: `infra/gcp/deploy.sh`
- Deploy dedicated frontend (bash, optional): `infra/gcp/deploy_frontend.sh`
- Deploy dedicated frontend (PowerShell, optional): `infra/gcp/deploy_frontend.ps1`
- Teardown: `infra/gcp/teardown.sh`

Deploy example:

```bash
export GCP_PROJECT_ID=YOUR_GCP_PROJECT_ID
export GCP_REGION=asia-southeast1
export GCS_BUCKET=gs://route_app
export MAPS_STATIC_API_KEY=your_key
export ONEMAP_EMAIL=your_email
export ONEMAP_PASSWORD=your_password
export DATABASE_URL='postgresql+psycopg://USER:PASSWORD@HOST:5432/DBNAME'
export FEATURE_VERTEX_AI=false
export ENABLE_VERTEX_PLATFORM=false
export SERVICE_MEMORY=512Mi
export MAX_INSTANCES=1

bash infra/gcp/deploy.sh
```

`infra/gcp/deploy.sh` binds `DATABASE_URL` from Secret Manager into Cloud Run. On first deploy, provide `DATABASE_URL` to seed the secret version.

`infra/gcp/deploy.sh` now runs `alembic upgrade head` via a Cloud Run Job before deploying the service revision.
It also bundles the React frontend into the backend image and serves it from the same Cloud Run URL by default, so the cheapest deployment path is a single service.

Cheap deployment profile:

- Run only `infra/gcp/deploy.sh` and skip the dedicated frontend deploy scripts unless you need a second web service or separate domain mapping.
- Set `MAX_INSTANCES=1` for low-traffic environments.
- Use the default `SERVICE_MEMORY=512Mi`, `CONTAINER_CONCURRENCY=10`, and smaller optimize guardrails for the lowest Cloud Run request cost.
- Keep `FEATURE_VERTEX_AI=false` and `ENABLE_VERTEX_PLATFORM=false` unless you actively use Vertex jobs.
- Keep `ENABLE_DRIFT_SCHEDULER=false` unless you actively want the weekly ML drift/retrain check.
- Keep `FEATURE_ML_UPLIFT=false` in the lowest-cost profile; it avoids optional local uplift inference work.
- Use a lower-cost Postgres provider via `DATABASE_URL` if Cloud SQL is the main bill driver; the app already supports any standard Postgres DSN.

Controls:

- `RUN_DB_MIGRATIONS=true|false` (default `true`)
- `MIGRATION_JOB_NAME` (default `${SERVICE_NAME}-db-migrate`)
- `MAX_INSTANCES` (default `1`)
- `CONTAINER_CONCURRENCY` (default `10`)
- `SERVICE_MEMORY` (default `512Mi`)
- `SERVICE_CPU` (default `1`)
- `SERVICE_TIMEOUT` (default `900`)
- `ENABLE_VERTEX_PLATFORM=true|false` (default follows `FEATURE_VERTEX_AI`; only enables Vertex API + IAM when needed)
- `ENABLE_DRIFT_SCHEDULER=true|false` (default `false`; when false, an existing drift scheduler job is deleted)
- `RUN_PHASE7_MONITORING=true|false` (default `false`; apply Phase 7 alerts + dashboard)
- `MONITORING_NOTIFICATION_CHANNELS` (optional comma-separated channel IDs for policy notifications)

Build context controls:

- `.gcloudignore` trims Cloud Build uploads so local virtualenvs, local DB files, caches, and dissertation outputs are not shipped on every deploy.
- `.dockerignore` keeps the local Docker build context equally small.

Optional dedicated frontend deploy example (production static build):

```powershell
$env:GCP_PROJECT_ID="YOUR_GCP_PROJECT_ID"
$env:GCP_REGION="asia-southeast1"
powershell -NoProfile -ExecutionPolicy Bypass -File infra/gcp/deploy_frontend.ps1
```

or:

```bash
export GCP_PROJECT_ID=YOUR_GCP_PROJECT_ID
export GCP_REGION=asia-southeast1
bash infra/gcp/deploy_frontend.sh
```

Guardrails baked in:

- Cloud Run `min-instances=0`, `max-instances=1`, `concurrency=10`, `memory=512Mi`, startup CPU boost disabled
- Frontend can be served from the same backend Cloud Run service, avoiding a second always-available web service by default
- Cloud Tasks queue throttled (`max-concurrent-dispatches=1`)
- Cloud mode does not require Redis worker processes for async job execution
- Weekly Cloud Scheduler drift trigger is opt-in and deleted by default
- Cloud Run startup probe on `/health/ready` and liveness probe on `/health/live`
- Cloud Tasks OIDC callback path validated with production payload format (`/tasks/handle` 2xx)
- Signed URL generation for export artifacts hardened for Cloud Run service-account credentials

Monitoring/alerting:

- Policy file: `infra/gcp/monitoring/cloud_run_sg_route_opt_5xx_error_rate_policy.json`
- Former policy: `Cloud Run sg-route-opt-api - 5xx Error Rate > 5%`
- Created as: `projects/YOUR_GCP_PROJECT_ID/alertPolicies/4637109870947199083`

Phase 7 observability assets:

- Apply script: `infra/gcp/monitoring/apply_phase7_monitoring.sh`
- Alert templates: `infra/gcp/monitoring/phase7/alert_policies/*.json`
- Dashboard template: `infra/gcp/monitoring/phase7/dashboard/sg_route_opt_core_slo_dashboard.json`

Phase 7 signals covered:

- stuck jobs (Cloud Tasks queue depth + stale lock reclaim events)
- Cloud Tasks retry age and failure attempt rate
- DB lock retry spikes (`DB_LOCK_RETRY`)
- fallback event rate spikes (Google/OneMap fallbacks)
- signed URL failures
- slow optimize runs (`OPTIMIZE_LATENCY_SLOW`)

## Cloud Decommission Snapshot (May 2, 2026)

- Project: `YOUR_GCP_PROJECT_ID`
- Region: `asia-southeast1`
- Cloud Run SG Route services/jobs: deleted
- Cloud SQL `sg-route-opt-pg`: exported, then deleted
- Cloud Tasks `routeapp-queue`: deleted
- GCS `route_app` and Cloud Build buckets: backed up or emptied, then deleted
- BigQuery dataset `eta_sg`: exported, then deleted
- Container Registry SG Route images: deleted
- Domain mappings for `app.sgroute.com` and `api.sgroute.com`: deleted
- SG Route Secret Manager secrets: deleted
- Local backup: `C:\sgroute_cloud_backup_20260502-152221`

## Archived Production Ops Runbook (Cloud Disabled)

The commands below are historical references for the former GCP deployment. They will fail unless the deleted cloud resources are recreated.

Cloud SQL hardening baseline (production):

- Instance: `sg-route-opt-pg` (`YOUR_GCP_PROJECT_ID:asia-southeast1:sg-route-opt-pg`)
- Backups: enabled (`startTime=22:00`, retained backups `1`)
- Maintenance window: Sunday `03:00` (UTC)
- Deletion protection: enabled
- Connector enforcement: `REQUIRED`
- Network posture: public IP still enabled (`ipv4Enabled=true`)
- Effective org policy checks:
  - `constraints/sql.restrictPublicIp` -> `False`
  - `constraints/sql.restrictAuthorizedNetworks` -> `False`

Verification commands:

```bash
gcloud sql instances describe sg-route-opt-pg \
  --project YOUR_GCP_PROJECT_ID \
  --format="yaml(connectionName,settings.backupConfiguration,settings.maintenanceWindow,settings.deletionProtectionEnabled,settings.connectorEnforcement,settings.ipConfiguration)"

gcloud org-policies describe constraints/sql.restrictPublicIp \
  --project YOUR_GCP_PROJECT_ID --effective \
  --format="value(spec.rules[0].enforce)"

gcloud org-policies describe constraints/sql.restrictAuthorizedNetworks \
  --project YOUR_GCP_PROJECT_ID --effective \
  --format="value(spec.rules[0].enforce)"
```

Migration job procedure (production):

1. Run migrations:

```bash
gcloud run jobs execute sg-route-opt-api-db-migrate \
  --region asia-southeast1 \
  --project YOUR_GCP_PROJECT_ID \
  --wait
```

2. Verify latest execution:

```bash
gcloud run jobs describe sg-route-opt-api-db-migrate \
  --region asia-southeast1 \
  --project YOUR_GCP_PROJECT_ID \
  --format="yaml(status.latestCreatedExecution)"
```

3. Confirm service readiness after schema changes:

```bash
curl -sS https://api.sgroute.com/health/ready
curl -sS https://api.sgroute.com/api/v1/health
```

Model rollout and smoke verification (production):

```bash
curl -sS https://api.sgroute.com/api/v1/ml/config
curl -sS https://api.sgroute.com/api/v1/ml/models
```

Expected for the February 2026 rollout:

- `active_model_version` is non-empty and not `fallback_v1` (as of February 22, 2026: `v20260222104531868779`)
- `feature_vertex_ai=true`
- `feature_vertex_batch_override=true|false` (operator-controlled batch override gate for async matrix build)

Optimize smoke test check (real API output):

1. Upload + geocode a small dataset.
2. Run optimize with `use_live_traffic=false`.
3. Inspect `eta_source` and (jobs API) `result_ref.optimize.model_version`.

Interpretation:

- `eta_source=ml_baseline` or `ml_uplift` with non-fallback model version -> ML path active.
- `eta_source=onemap` and `model_version=fallback_v1` -> fallback path active; investigate ML artifact loading / Vertex batch prediction path.
- For async optimize jobs, inspect `result_ref.vertex`:
  - `vertex_batch_used=true` means Vertex batch override was applied in `BUILD_MATRIX`.
  - On success, `reason` may be omitted/null while `job_name` and `state` are still returned.
  - `vertex_batch_used=false` with `reason` (for example `batch_override_disabled`, `job_timeout`, `output_not_ready`, `row_mismatch`) explains why local baseline was kept.

## Operations Notes

- GCP Resource Manager tag binding (`environment`) requires org-level IAM permissions (`resourcemanager.tagKeys.create` and `resourcemanager.tagValueBindings.create`).
- If you want to enforce org tags from this project, run it using an org admin account or pre-create the tag key/value centrally, then bind it to:
  - `//cloudresourcemanager.googleapis.com/projects/YOUR_PROJECT_NUMBER`
