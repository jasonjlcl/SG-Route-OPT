# Two-minute demo

Start the [local backend and frontend](CONFIGURATION.md) and use the [eight-stop sample CSV](../sample_data/stops_valid_quick_8.csv). Use the credential-free OneMap mock mode for the walkthrough. The source badge can display “OneMap” for a fallback plan in this mode. The sample results are separate from the authenticated Chapter 6 evaluation.

| Time | Show | Explain |
| --- | --- | --- |
| 0:00–0:25 | Open **Upload**, select the sample CSV and review **Validate**. | “The dispatcher starts with a spreadsheet. Validation catches malformed stops before they enter the plan.” |
| 0:25–0:45 | Open **Geocode** and start geocoding. | “Addresses become map coordinates. Unresolved stops can be retried or fixed before routing.” |
| 0:45–1:10 | Open **Optimize**. Use two vehicles, capacity 20, an 08:00–18:00 workday and an eight-second solver limit. Start the job. | “The solver sequences stops within the fleet’s limits and the delivery windows. The solver limit covers the search. The full workflow also builds the matrix, saves the plan and generates exports.” |
| 1:10–1:40 | Cut to the prepared plan in **Results → Planner View**. Show the service count, distance, planned times, map and **Edit Mode**. | “The planner can review the route and recompute arrival estimates after resequencing stops.” |
| 1:40–1:55 | Switch to **Driver View**, then point out the CSV and PDF exports. | “Dispatch can hand off an ordered stop list and route pack for the shift.” |
| 1:55–2:00 | Show the [evaluation summary](EVALUATION.md). | “In the ten-dataset simulation, recalibration shortened estimated makespan by 5.50% on average, with 14.71% more distance.” |

Prepare the plan ahead of the live walkthrough if using SQLite. Background job progress writes can wait on the plan-writing transaction, adding time beyond the solver limit.

## Local screenshots

**Planner results**

![SG Route Optimization planner with all eight sample stops served and numbered map markers](screenshots/planner-view.jpg)

**Driver exports**

![SG Route Optimization export center with PDF pack and CSV options](screenshots/driver-exports.jpg)
