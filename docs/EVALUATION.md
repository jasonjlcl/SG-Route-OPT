# Evaluation evidence

The Chapter 6 experiments compare the application’s fallback travel-time matrix (`fallback_v1`) with ML-assisted matrices using the same solver and operational settings within each pair. Makespan is the interval between the earliest planned route departure and the latest planned route finish. Percentage change is computed per dataset against its fallback value before taking the arithmetic mean across datasets.

## March 15 study

| Test | Conditions | Recorded outcome |
| --- | --- | --- |
| Initial model regression | Dataset 3, 12 geocoded stops and 156/156 cached origin–destination pairs in the tested departure bucket. Five operating scenarios. | The initial model performed worse in all five. In the nominal scenario, estimated makespan rose 62.44% and distance rose 80.87%. Its mean predicted-to-fallback duration ratio across the evaluated legs was 7.40×. |
| Recalibrated Dataset 3 | Same five scenarios, using a model selected from four retraining candidates screened on the nominal scenario. | Makespan fell 0.33%–0.69% in 5/5 scenarios. Route distance stayed unchanged in all five. Both variants served 12/12 stops on time in each scenario. |
| Authenticated OneMap follow-up | Ten additional datasets, nominal scenario only. Two vehicles, capacity 20 each, 08:00–18:00, drops allowed, eight seconds per solve. The recorded run used authenticated OneMap routing. | Calibrated makespan fell 5.50% on average, with wins in 10/10 datasets and a range of 1.39%–17.20%. Distance rose 14.71% on average. The initial model won 4/10, with mean makespan 1.78% lower and distance 14.84% higher. |

The selected model (`v20260315063821017757`) was trained on 1,292 rows derived from the local route cache, with the cached duration used as both predictor input and label and records repeated across four representative hours. This was a calibration exercise. Small offline error on these surrogate labels cannot establish accuracy on measured trips.

The OneMap follow-up imported 79 stops. One failed geocoding and 78 were eligible for routing. The recorded plans report all eligible stops served within their planned windows, with zero unserved eligible stops. OneMap supplied road-network estimates. The study records simulated plans, including the trade-off between completion time and distance.

[Chapter 6 draft](../backend/ch6_outputs/ch6_dissertation_draft_2026-03-15.md) · [Recalibration detail](../backend/ch6_outputs/ch6_retraining_rerun_summary_2026-03-15.md) · [Ten-dataset summary](../backend/ch6_outputs/ch6_new_datasets_evaluation_2026-03-15.md) · [Raw results JSON](../backend/ch6_outputs/ch6_new_datasets_evaluation_2026-03-15.json) · [Published charts](../backend/ch6_outputs/figures/README.md)

## April 3 sensitivity analysis

This separate Dataset 3 run varied fleet size, capacity, workday, stop service time and delivery-window tightness one factor at a time. It paired fallback and calibrated estimates for 13 scenario rows, including settings that repeat the nominal value. The solver budget was eight seconds per run.

- The calibrated model reduced estimated makespan in **12/13** pairs by an average of **207.85 seconds**, and improved route distance in **0/13** pairs. Mean distance increased by **82.69 metres**.
- In the tighter-window case, calibrated makespan was **2,270 seconds longer** and distance **900 metres higher** than fallback. Both served all 12 stops on time in the simulation.
- The reported solve time covers OR-Tools only. Matrix construction and model inference have separate costs.

[Scenario table](../backend/ch6_outputs/sensitivity_dataset3_2026-04-02/sensitivity_summary.md) · [Raw CSV](../backend/ch6_outputs/sensitivity_dataset3_2026-04-02/sensitivity_results.csv) · [Raw JSON](../backend/ch6_outputs/sensitivity_dataset3_2026-04-02/sensitivity_results.json) · [Scenario runner](../backend/app/services/sensitivity_analysis.py)

## Reproducibility and limits

The saved JSON and CSV let a reviewer recompute the published aggregates without an API key. To check the ten-dataset means from the repository root:

```bash
python - <<'PYCODE'
import json
from pathlib import Path
from statistics import mean

report = Path("backend/ch6_outputs/ch6_new_datasets_evaluation_2026-03-15.json")
rows = json.loads(report.read_text())["summary"]["nominal_summary"]
for variant in ("initial", "calibrated"):
    makespan = [row[f"{variant}_makespan_improvement_pct"] for row in rows]
    distance = [row[f"{variant}_distance_improvement_pct"] for row in rows]
    wins = sum(value > 0 for value in makespan)
    print(f"{variant}: {wins}/{len(rows)} makespan wins, "
          f"{mean(makespan):.2f}% mean reduction, {-mean(distance):.2f}% mean distance increase")
PYCODE
```

Rerunning the exact March study requires the original CSV inputs, the base SQLite snapshot and cache, the named local model artifacts, and authenticated OneMap. The [runner](../backend/ch6_outputs/run_ch6_new_datasets_eval.py) uses a machine-specific list of CSV paths. Some inputs and fitted artifacts are outside the tracked repository. The April runner accepts a source dataset or ID, a base database and a named calibrated model. Use the archived outputs to verify the calculations and [sample data](../sample_data/README.md) to reproduce the application workflow.

The study uses the application’s fallback timing as the comparison baseline. It leaves manual dispatch and nearest-neighbour comparisons, measured trip prediction error, uplift-model validation and realised operational savings open. The ten-dataset check uses one operating scenario, and the April sensitivity run uses one dataset.
