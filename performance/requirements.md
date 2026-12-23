# Requirements: workload model and SLOs

As there is no SLA and no production data, the numbers are based on the [capacity test](reports/capacity.md) and my assumptions.

In a real project, I would take the load from real traffic or business plans. Then I would agree on the SLOs with the team.

## Workload model

The load at the busiest time of the day (peak):

| Who | Transaction | Requests | Rate (TPS) |
|---|---|---|---|
| Customer | Buy with a saved card and see the result | `POST /api/v1/orders`, think time 1.5-2.5s, `GET /api/v1/orders/{orderId}` | 300/s |
| Reporting service | Read the analytics | `GET /api/v1/analytics/metrics` | 1/s |

In requests, this is about 600 RPS.

Why these numbers:
- **300 orders/s:** half of the measured [capacity](reports/capacity.md) (600 orders/s). This leaves room for a 2x spike. A real shop doesn't have this many orders, but let's imagine this is Amazon on an ordinary day :)
- **1 status check per order:** the customer opens the order page once to see the result.
- **1 analytics request/s:** let's assume 5 reporting services, each polling every 5s. It's almost no load, but it checks that analytics stays correct while the counters change.

## SLOs

Pass/fail criteria for one load test run at the peak load.

| What | Objective | How measured | Why |
|---|---|---|---|
| Response time | p95 < 200ms for every request | JMeter HTML report, Statistics table | Below 200ms, a user doesn't notice any wait |
| Errors | < 0.1% (5xx and timeouts) | JMeter HTML report, Errors table | A failed order is lost money |
| Processing time | 95% of orders are processed within ~2s | Status COMPLETED/CANCELLED after the think time | The customer sees the result, not "processing" |
| No lost orders | All orders are COMPLETED or CANCELLED 1 min after the test ends | Placed orders vs COMPLETED/CANCELLED in DB | A correctness check. A stuck order means a lost sale |

> **Note:** I know 2s processing time is too strict. Let's assume it's our competitive advantage.
