# Planner workflow

## Workflow Usage (Planner)

1. Upload (`/upload`)
- Drag/drop CSV/XLSX
- Review validation summary
- Use `Proceed with valid stops` when partial errors exist
- Download `error log CSV` for offline fixes

2. Validate (`/validate`)
- Check dataset-level readiness and geocode counts before routing

3. Geocode (`/geocoding`)
- Run geocoding in batch (background job)
- Use `Retry failed stops`
- Resolve failures with corrected address or manual lat/lon
- Watch live job progress (SSE/poll) and resume after navigation

4. Optimize (`/optimization`)
- Configure depot, fleet, workday, solver options
- Optional toggle: `Use live traffic (Google)` (shown only when backend feature flag is enabled)
- Run optimization (background pipeline job with steps: `GEOCODE -> BUILD_MATRIX -> OPTIMIZE -> GENERATE_EXPORTS`)
- If infeasible, apply suggestion chips and rerun
- Watch solver/matrix progress and resume after navigation
- Run A/B simulation mode (baseline fallback vs ML-enhanced travel times)
- Download A/B report package (CSV + plot + JSON)

5. Results (`/results`)
- Planner View: map + route cards + stop sequence
- ETA source badge: `Google traffic / ML uplift / ML baseline / OneMap`
- Traffic timestamp shown when Google traffic ETAs are used
- Non-blocking warning when Google traffic falls back to baseline ETAs
- Planner Edit Mode: drag-drop stop resequencing + ETA recompute + violations
- Driver View: mobile-friendly route sheet (large text/tap targets)
- Exports tab: PDF/CSV outputs

6. Evaluation (`/evaluation`, feature-flagged)
- Prediction-level metrics: compare `static_duration` baseline vs `ML uplift` against Google traffic reference samples
- Planning-level metrics: compare baseline vs ML uplift plans under Google-reference simulation
- KPI report package download (JSON + CSV in ZIP)

## Google Traffic Awareness

Enable traffic-aware ETAs (server-side only):

```bash
export FEATURE_GOOGLE_TRAFFIC=true
export GOOGLE_ROUTES_API_KEY=your_server_side_key
export GOOGLE_ROUTING_PREFERENCE=TRAFFIC_AWARE
```

Recommended API key restrictions:

- Restrict key to **Routes API** only.
- Restrict by service account/IP/network perimeter where possible.
- Do not expose Google API keys to frontend env vars.

Demo script:

1. Turn `Use live traffic (Google)` ON in `/optimization` and run optimize.
2. Open `/results` and confirm badge shows `ETA source: Google traffic`.
3. Turn toggle OFF, rerun optimize, confirm badge changes to baseline source.
4. Simulate quota/timeout and verify non-blocking fallback warning appears.

Operational notes:

- If secret values are edited manually, avoid trailing whitespace/newline in `GOOGLE_ROUTES_API_KEY`.
- Fallback logs now include structured `details=` payload to speed up runtime diagnosis:
  - `Google ETA fallback activated (..., details=...)`
  - `Google resequence fallback activated (..., details=...)`
  - `Google Routes request error after retries (details=...)`

ETA source/model selection order:

1. If `use_live_traffic=true` and Google traffic is enabled/available, use `google_traffic`.
2. Otherwise use baseline ML inference (`ml_baseline`) based on active/canary rollout.
3. If uplift is enabled and artifact exists, apply uplift factor (`ml_uplift`) on top of baseline.
4. If prediction path fails or model is unavailable, fallback to `onemap`/heuristic baseline.

### Optimize A/B Simulation (Baseline vs ML)

```bash
curl -X POST "http://localhost:8000/api/v1/datasets/1/optimize/ab-test" \
  -H "Content-Type: application/json" \
  -d '{
    "depot_lat": 1.3521,
    "depot_lon": 103.8198,
    "fleet": {"num_vehicles": 2, "capacity": 25},
    "workday_start": "08:00",
    "workday_end": "18:00",
    "solver": {"solver_time_limit_s": 15, "allow_drop_visits": true},
    "model_version": null
  }'
```

### Get Plan + Exports

```bash
curl "http://localhost:8000/api/v1/plans/1"
curl -OJ "http://localhost:8000/api/v1/plans/1/export?format=csv"
curl -OJ "http://localhost:8000/api/v1/plans/1/export?format=pdf"
```

### Resequence Route

```bash
curl -X POST "http://localhost:8000/api/v1/plans/1/routes/10/resequence" \
  -H "Content-Type: application/json" \
  -d '{"ordered_stop_ids":[23,19,21],"apply":false}'
```

For baseline versus ML experiments, see the [evaluation guide](EVALUATION.md) and [ML training guide](ML_TRAINING_GUIDE.md). For asynchronous job status and export endpoints, see the [API reference](API.md).
