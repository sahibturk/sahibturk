# Dispatch • where did trips run long?

A dispatcher needs a short list of journeys to investigate before changing buffers. The model uses pickup hour, weekday, taxi colour and recorded miles. It reduces overall absolute error by 13.1% in a retrospective comparison.

The JFK to Central Park trip took 72.13 minutes versus 44.10 estimated. Check the route log and waiting time before adding a buffer. A single delay cannot establish congestion. Repeated delays on comparable journeys would justify testing a route-specific buffer.

Review the [largest overruns](review.csv) and [shift performance](audit.csv). For live dispatch replace measured miles with planned route miles, retrain and validate on future pickups. Monitor missed pickups alongside added idle minutes.
