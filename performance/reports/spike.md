# Spike test

**Question:** does the system survive a sudden spike to 2x the peak and recover on its own?

**Scope:** the [workload model](../requirements.md) from the load test, with a jump from 300 to 600 orders/s for 2min, then back to 300.

**Answer:** Yes. 0 errors, fast responses and no lost orders. Events queue up during the spike and are all sent ~2min after it, as expected for an async system.

![The system survives the spike, events catch up after it](images/spike.png)

## Results

Load profile of the representative run: [spike-profile.properties](../profiles/spike-profile.properties).

| Criteria | Objective | Result | Pass? |
|---|---|---|---|
| Response time | p95 < 200ms for every request, also during the spike | slowest request: 15ms (POST) | Yes |
| Errors | < 0.1% | 0% | Yes |
| Recovery | Back to normal on its own after the spike | Recovers ~2min after the spike | Yes |
| No lost orders | All orders COMPLETED or CANCELLED 1min after the test | ~245k orders created, all finished | Yes |

Notes:
- Response time and errors are from the [SLOs](../requirements.md). Response time is from the 2min of the spike.
- Processing time isn't checked here, as it already fails at the peak ([load test](load.md)).

Observations:
1. The API handles 2x the peak (0 errors, p95 under 20ms).
2. During the spike, orders come in at 600/s, but events go out at only ~300-500/s.
3. After the spike, the queued events go out in a burst, consumer lag jumps and goes back to its usual level.
4. Resources are fine, every service stays under ~20% CPU.

While busy with 600 orders/s, order-service sends only ~300-500 events/s, so a longer spike means a longer catch-up.
