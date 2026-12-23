# Performance tests

JMeter tests for the order flow of the SUT. Results stream live to InfluxDB, so the "SUT overview" Grafana dashboard shows client-side (JMeter) and server-side metrics on one timeline.

# How to run

Requires:
- JMeter 5.6.3
- JMeter plugins (install with the Plugins Manager):
  - [Custom Thread Groups](https://jmeter-plugins.org/wiki/ConcurrencyThreadGroup/) (`jpgc-casutg`): Concurrency Thread Group
  - [Throughput Shaping Timer](https://jmeter-plugins.org/wiki/ThroughputShapingTimer/) (`jpgc-tst`): the Shaper and `__tstFeedback`
- the PostgreSQL JDBC driver in JMeter's `lib/`, used to set stock before the test

Start the stack first (see the [root README](../README.md)), then pick the test's plan and load profile and run:

| Test | Plan | Load profile |
|---|---|---|
| Capacity | `place-order.jmx` | `capacity-load-profile.properties` |
| Load | `order-flow.jmx` | `load-profile.properties` |

```bash
PLAN=performance/plans/place-order.jmx
PROFILE=performance/profiles/capacity-load-profile.properties
RUN=performance/results/$(date +%Y%m%d_%H%M%S)
jmeter -n -t "$PLAN" \
  -q performance/env/local.properties \
  -q "$PROFILE" \
  -l "$RUN/results.jtl" -j "$RUN/jmeter.log"
```

Watch the run in Grafana (http://localhost:3000, "SUT overview"). `performance/results/` is gitignored.

Build HTML report afterwards, ideally once the stack is stopped:

```bash
jmeter -g "$RUN/results.jtl" -o "$RUN/report"
```

Then open `$RUN/report/index.html`. In a new terminal, replace `$RUN` with the run's folder, e.g. `performance/results/20261219_181655`.

To leave out the ramps and warm-up, build a second report for a time range (format `yyyyMMddHHmmss`, read the exact times in Grafana):

```bash
jmeter -g "$RUN/results.jtl" -o "$RUN/report-peak" \
  -Jjmeter.reportgenerator.start_date=20261222205937 \
  -Jjmeter.reportgenerator.end_date=20261222210922
```

# Restrictions

As this is a learning project, there are some restrictions to consider:
- No SLAs, usage patterns or production statistics. In a real project they define the test strategy, but a learning app running locally has none.
- No workload model from production.
- Results are relative, since the hardware is limited to the local machine. A baseline run serves as the reference for comparison.
- JMeter and the SUT run on the same machine and compete for resources, so JMeter itself can become the bottleneck.
- The app is very simplified (backend only), with only three endpoints: place an order, get an order and read the analytics metrics.

# Test plan

1. Identify requirements (there are none, so derive them from measurements)
   - Run a smoke test to validate the test itself and to get the average response time
   - Run a capacity load test to find the saturation point: the maximum load the SUT can sustain
     - use the average response time to calculate the number of JMeter threads needed
     - run it multiple times to define a thread cap for the Shaper
     - check that repeated runs give similar results
     - define criteria to capture a saturation point
     - use the saturation point to propose the acceptable load, and agree on requirements/ACs/SLOs
2. Model realistic load
   - write a workload model: peak orders/s, how often a customer checks the order status, how many reporting services poll analytics (assumed numbers, with the reasoning)
   - build user journeys from it, each in a Transaction Controller to calculate TPS, not only RPS
     - customer: place an order and check its status
     - reporting service: polls the analytics metrics periodically
   - spread orders across products and customers (CSV DataSet), so they don't all update the same stock row
3. Run other performance test types based on the requirements
   - create different load profiles
     - load: the expected load, to check the SLOs
     - spike: a short burst above capacity, to check recovery and how fast consumer lag drains
     - soak: the expected load for 20 min, to check for growing heap, DB connections or lag
4. Analyse the results
   - include both general performance metrics and Kafka events analysis
   - after each run, check that the analytics counters match the orders JMeter placed, so no events were lost
   - find a bottleneck, change one thing (if possible), rerun and compare
5. Automate
   - run a short load test on every PR in CI, with pass/fail thresholds (p95, error rate)
6. Report
   - Decide on a report format and create it, including all the observations and recommendations.
