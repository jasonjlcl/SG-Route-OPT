# SG Route Optimization

**Last-mile delivery planning for Singapore**

## Executive summary

Delivery planners need to assign stops to vehicles while respecting delivery windows, load limits and driver schedules. SG Route Optimization turns a spreadsheet of stops into mapped routes and driver packs. Planners can review the proposed order, adjust it and recompute arrival estimates before dispatch.

**Simulated result:** Across **10 additional datasets**, the recalibrated travel-time model produced **5.50% shorter estimated makespan** and **14.71% longer total route distance** on average, compared with the application’s fallback travel-time estimates. Each dataset contributed equally to these averages. Field savings require measurements from actual deliveries. [Two-minute local demo](docs/DEMO.md)

## Problem and intended users

A dispatcher planning from a spreadsheet must reconcile uncertain travel times, delivery promises, service time at each stop and finite fleet capacity. The cost of finishing earlier can include longer routes.

- **Dispatchers** can upload CSV or XLSX stop lists, fix invalid or unresolved addresses and build a route plan.
- **Operations managers** can compare scenarios such as smaller fleets or tighter delivery windows and review planned completion time, distance and service feasibility together.
- **Drivers** can use a route sheet or exported CSV or PDF with ordered stops and planned arrivals.

## Evaluation

| Experiment | Estimated makespan | Total route distance |
| --- | --- | --- |
| 10 additional datasets, authenticated OneMap routing, nominal settings | **5.50% lower on average**, with improvement in **10/10** datasets | **14.71% higher on average** |
| Dataset 3, 12 stops, complete cached origin–destination pairs, five March scenarios | Initial model was **62.44% slower** in the nominal scenario. After recalibration, estimated makespan fell **0.33%–0.69%** across **5/5** scenarios. | Initial nominal distance was **80.87% higher**. Calibrated distance was unchanged across **5/5** scenarios. |
| Separate April sensitivity analysis on Dataset 3 | **12/13** paired scenarios improved. The tighter-window case was **2,270 seconds slower** with the calibrated model. | Improved in **0/13** paired scenarios. |

**Makespan** is the time from the first planned route departure to the last planned route finish. In the 10-dataset run, the solver had eight seconds per solve, two vehicles with capacity 20 each, an 08:00–18:00 workday and permission to drop stops. The recorded plans served **78/78 eligible stops** on time. One of **79 imported stops** could not be geocoded and was outside the solver’s denominator.

The first model overestimated travel times on the cached Dataset 3 matrix. The experiment screened four recalibration datasets and selected the model trained against local cached travel times. These surrogate labels help assess model fit to the planning inputs. They provide limited evidence about performance on new routes and leave real-world ETA error, fuel use and labour savings unmeasured. [Chapter 6 results and reproducibility](docs/EVALUATION.md)

## How it works

```mermaid
flowchart LR
    Planner["Dispatcher uploads stops"] --> Web["React planner and driver views"]
    Web --> API["FastAPI: validate stops and track jobs"]
    API --> Work["Geocode, build matrix, optimize and export"]
    Work --> Map["OneMap; optional Google traffic"]
    Work --> ETA["Fallback estimates or ML travel-time model"]
    Work --> Solver["OR-Tools route solver"]
    API --> DB[("SQLite locally or PostgreSQL in cloud")]
    Work --> DB
    Work --> Output["Route maps, driver sheets, CSV and PDF"]
    Output --> Web
```

The solver tackles a **vehicle routing problem with time windows (VRPTW)**. It chooses which vehicle visits each stop and in what order, while accounting for delivery windows, vehicle capacity, service time and the workday. Arrival estimates come from the selected travel-time matrix. The planner can resequence stops and see updated arrival estimates and constraint violations.

## Engineering choices and trade-offs

| Choice | Why it matters |
| --- | --- |
| OR-Tools with a time limit | The search minimizes modeled travel and service time, with a penalty when dropping stops is allowed. A short search limit supports responsiveness and can leave better solutions unexplored. Makespan is measured from the resulting plan. |
| OneMap, optional Google Routes and cached estimates | Supports Singapore address lookup and route distances and times. The local mock path makes the workflow repeatable. Optional traffic queries improve input detail and add quota, latency and cost constraints. |
| Separate scikit-learn ETA model and routing solver | Travel-time models can be compared without changing the underlying routing constraints. The registry, rollout controls, drift checks and optional Vertex AI integration support machine-learning operations. Better offline error can still lead to worse routes. |
| FastAPI jobs and persistent job state | The UI can check progress while background steps run. Redis/RQ supports local workers. The archived cloud deployment used Cloud Tasks. Production-style job orchestration adds queue, storage and monitoring dependencies. |

## Individual contributions

- **Repository-attributed work.** Commits recorded under `jasonjlcl` document the [planner and driver interface](https://github.com/jasonjlcl/SG-Route-OPT/commit/b4cab54), [driver exports](https://github.com/jasonjlcl/SG-Route-OPT/commit/00ea0c8) and [asynchronous jobs, model operations and cloud scripts](https://github.com/jasonjlcl/SG-Route-OPT/commit/9feb1b7).
- **Later evaluation work.** The same account committed the [Chapter 6 experimental report](https://github.com/jasonjlcl/SG-Route-OPT/commit/992e18f), [authenticated OneMap rerun results](https://github.com/jasonjlcl/SG-Route-OPT/commit/eaf5085) and [sensitivity analysis workflow](https://github.com/jasonjlcl/SG-Route-OPT/commit/2ae2c2f).
- **Confirm before publication.** The history starts with an existing planner. Confirm the original project’s team structure, Jason’s role, and which upstream work or datasets were shared. Commit attribution supports the follow-on repository work.

## Demo

[Two-minute walkthrough and local screenshots](docs/DEMO.md). The project records that its Google Cloud hosting was decommissioned on **May 2, 2026**. The demo uses the local application.

## Engineering documentation

[Architecture](ARCHITECTURE.md) · [Configuration and local development](docs/CONFIGURATION.md) · [Archived deployment](docs/DEPLOYMENT.md) · [API reference](docs/API.md) · [Planner guide](docs/PLANNER_GUIDE.md) · [ML training](docs/ML_TRAINING_GUIDE.md) · [ML operations](docs/ML_OPERATIONS.md) · [Evaluation evidence](docs/EVALUATION.md)
