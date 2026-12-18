# Capacity planning • when should the operator keep the old rule?

Estimate hourly bike rentals from calendar fields and elapsed days. Keep realised weather and rider subtotals out of the predictors. The queue ranks forecasts before looking at actuals.

From 18:00 through 23:59, predicted demand averaged 359.38 against 266.31 observed. The simple median beat the forest on evening absolute error, 69.16 versus 100.72. Keep the existing rule for evenings while testing a revised model on a fresh period. This segment was found during evaluation.

[Peak windows](review.csv) · [Shift audit](audit.csv). Check weather alerts and vehicle availability before allocating capacity. These are system-level rental counts. Station-level rebalancing needs inventory and origin data.
