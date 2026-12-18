# Mobility operations • three applied analytics projects

[Dispatch timing](dispatch/) · [Fare audit](fares/) · [Rental capacity](demand/)

Open **dashboard.html** locally after downloading this folder. Compare shift errors, review the 12 highest-priority cases per project and export your decisions. Work stays in the browser tab until you export. These are historical portfolio backtests on public data. No client outcomes or local revenue gains are claimed.

| Decision | Unit of mean absolute error | Median baseline | Random forest |
| --- | --- | ---: | ---: |
| Trip duration review | minutes | 3.966 | 3.447 |
| Fare review | USD | 1.804 | 1.660 |
| Hourly bike rentals | rentals | 73.958 | 67.181 |

## Rebuild from source

Use Python 3.12 in a fresh virtual environment. Run inside mobility. Network access is needed on first run. Rebuilding overwrites generated reports. Save edited reviews separately.

```bash
python -m pip install -r requirements.txt
python run.py
python checks.py
python render.py
```

[Taxi sample](https://github.com/mwaskom/seaborn-data/blob/master/taxis.csv) · [Bike data](https://github.com/justmarkham/DAT8/blob/master/data/bikeshare.csv). Raw records are fetched on demand and verified against SHA-256 hashes. Check upstream usage terms before commercial reuse. No prospect records are included.

The taxi sample has 6,433 rows. Keep positive fares and distances with durations above zero and at most three hours. Train on 5,013 trips completed before 25 March 2019 and evaluate on 1,369 later pickups. Distance is recorded after the trip, so these are retrospective audits. Compare with median fare or time by taxi colour and rounded mileage, capped at 20 miles for grouping.

For bikes use all 10,886 observed hours. Train before October 2012 and evaluate 1,367 hours from October through December. Only part of each month is present. Missing hours are unknown. Baseline groups by hour and workday. Unseen groups fall back to the training median.

A seeded 80-tree random forest uses a minimum of six observations per leaf. SQL reconciles predictions by six-hour shift. Positive gaps mean actual exceeded estimate. These single temporal splits need rolling validation before rollout. Review decisions are human annotations, never automatic overrides.

## Adapting this to a fleet

Request anonymised booking IDs, trip legs, available vehicle days, quotes, cancellations and itemised costs. Reconcile totals with the operator, define the local tariff and compare against their current planning rule in shadow mode. No direct transfer of US prices or demand levels to India.
Run `node smoke.cjs` with Node 20+ to test tab changes and CSV export using a DOM stub.
