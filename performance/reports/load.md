# Load test

**Question:** does the system meet the [SLOs](../requirements.md) at the expected peak load?

**Scope:** my assumed [workload model](../requirements.md), based on the capacity test: 
- customers buy with a saved card and check the order (300/s)
- reporting services read the analytics (1/s).

**Answer:** 3 of 4 SLOs pass. The API is fast with 0 errors and no orders are lost, but processing time misses the 2s target.

![Every SLO passes except processing time](images/load.png)

## Results

Load profile of the final run: [load-profile.properties](../profiles/load-profile.properties).

| SLO | Objective | Result | Pass? |
|---|---|---|---|
| Response time | p95 < 200ms for every request | slowest request: 9ms (analytics) | Yes |
| Errors | < 0.1% | 0% | Yes |
| Processing time | 95% of orders processed within ~2s | < 1% of orders pass | **No** |
| No lost orders | All orders COMPLETED or CANCELLED 1min after the test | ~200k orders created, all finished | Yes |

Note: The numbers are from the 10min at peak (the ramps excluded).

Observations:
1. The API handles the load (0 errors, p95 under 10ms).
2. Almost all orders are still `CREATED` at the ~2s check.
3. Resources are fine, every service stays under ~20% CPU.

There is a limitation in order-service: it sends events to Kafka only every 5s. I'd report it to the developers and rerun the test after their fix.

## Notes & Lessons learned

- **No variables in sampler names.** I copied the path with `${orderId}` by mistake into the sampler's name, so every order got its own label, flooding InfluxDB.

- **Don't use an assertion for an SLO.** If you do, it will be shown as an error. Use a label instead (mine was "- not final").

- **Transaction Controllers cause double counting.** Each transaction is also recorded as a sample, so totals like "all" count the same work twice (requests + their transaction). Filter the transactions out in Grafana.

- **Check for queued events after the load stops.** Orders can still be in the outbox or Kafka when the test ends, so the tearDown waits up to 1min until every order is COMPLETED or CANCELLED.

- **Stop the thread group before the Shaper's profile ends.** Otherwise the Shaper stops JMeter at once and the tearDown never runs.
