# Capacity test

**Question:** what order rate can the system sustain, and what limits it?

**Scope:** `POST /api/v1/orders` only. Mixed traffic with status checks is the next test.

**Answer: about 550 RPS on my machine.** The API itself is fine even at 700 RPS, but above 550 the order service can't publish events to Kafka as fast as orders arrive, so they queue up.

## Results

Final run, 2 min per step:

| Orders sent/s | p95 | Errors | Events published/s | Keeps up? |
|---|---|---|---|---|
| 500 | 6 ms | 0% | ~500 | Yes |
| **550** | 6 ms | 0% | ~550 | **Yes** |
| 600 | 6 ms | 0% | ~570 | No |
| 650 | 6 ms | 0% | ~610 | No |
| 700 | 7 ms | 0% | ~640 | No |
| 500 (recovery) | 5 ms | 0% | ~680 | Catches up |

- **No orders lost:** all ~502K orders were completed after the run.
- **Two services fall behind:** first order-service, publishing events (from 600 RPS), then inventory-service, reading them (from about 650 RPS, lag up to ~15K messages).
- **Root cause not confirmed:** JMeter and the whole system share one machine, so it could be the services themselves or the hardware.

## Pass criteria

There is no SLA, so I defined my own. Capacity is the last step where:
- JMeter reaches the target rate
- errors < 1%
- p95 stays close to the warm-up step (max 2x)
- events are published as fast as orders arrive, and consumer lag doesn't keep growing

## How I got there

Load profile of the final run: [capacity-load-profile.properties](../profiles/capacity-load-profile.properties)

| Run | RPS steps | Capacity | What happened |
|---|---|---|---|
| 1 | 100, 300, 500, 700 | — | Invalid Setup: the JMeter thread cap was too low to reach the target rate. |
| 2 | 100, 300, 500, 700 | 300 | Raised the cap. Connection resets from 500 RPS. |
| 3 | 300 → 550, +50 | 400 | Narrowed the range. The machine froze from 450 RPS. |
| 4 | 300 → 550, +50 | ≥ 550 | Turned on "Same user on each iteration", so connections are reused: no more resets, every step passed. |
| 5 | 550 → 1050, +100 | < 650 | Looked for the limit. The API accepted 1050 RPS, but events levelled off at ~600–650/s. The machine ran out of memory and froze twice. |
| 6 | 500 → 700, +50 | **550** | Final run: no freezes, 0 errors. |

## Lessons learned

- **Don't start or end a load profile at 0 RPS.** JMeter's Throughput Shaping Timer fails at the start, or hangs at the end and never builds the report.

- **Consumer lag is not enough.** It only counts events that already reached Kafka. The backlog was in the order service's outbox table, so I also compare the event rate with the request rates.

- **Keep connections alive.** JMeter opened a new connection for 1 in 5 requests, and the server reset them from 500 RPS. I was measuring connection setup, not the app.

- **Size the thread cap for slow responses.** I used the smoke test's 6 ms, the best case, and the cap limited the load. Now: peak RPS × slowest acceptable response time × 1.5 + spare thread

- **Define stop criteria before the first run.** My PC became unresponsive and I had to stop JMeter by hand. In a shared environment I would set an automatic stop, e.g. errors > 20% for 30 s

- **Read the mean over a step, not the peaks.** After a freeze JMeter catches up, so throughput briefly goes above the target.
