# Fare audit • which receipts deserve a second look?

Rank completed trips by absolute difference between fare and the expected fare for similar mileage, hour, weekday and taxi colour. Exclude tips, tolls and total paid from predictors. The fixed review budget is 12 receipts.

A JFK to JFK record lists 1.8 miles and a $69.06 fare against a $10.90 estimate. Ask for the original meter record and tariff code. A flat fare or incorrect mileage could explain the gap. Never use the estimate to accuse a driver or issue a refund.

[Review queue](review.csv) · [SQL audit](audit.csv). A lower prediction error does not establish anomaly detection accuracy. Collect confirmed discrepancies per 12 reviews and compare with random sampling before expanding.
