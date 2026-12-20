# Capacity test

**Question:** what order rate can the system sustain, and what limits it?

**Scope:** `POST /api/v1/orders` only. Mixed traffic with status checks is the next test.

**Answer:** about **600 RPS** on my machine. Above that, order-service can't publish events to Kafka as fast as orders arrive, so orders queue up.

![The API keeps up, but events fall behind](images/capacity.png)

## Saturation criteria

No SLA to test against, so capacity is the last step where the system still keeps up:
- JMeter reaches the target rate (to check the test is valid)
- 5xx and timeouts < 1% (other errors mean the test needs fixing first)
- p95 stays within 2x of the first step (response time rises sharply when the system saturates, 2x also ignores normal noise)
- the outbox backlog and consumer lag don't keep growing (otherwise orders wait longer and longer)

## Results

Load profile of the final run: [capacity-load-profile.properties](../profiles/capacity-load-profile.properties)

| Orders sent/s | p95 | Errors | Events published/s | Keeps up? |
|---|---|---|---|---|
| 500 (baseline) | 6 ms | 0% | ~540 | Yes |
| 550 | 5 ms | 0% | ~540 | Yes |
| **600** | 6 ms | 0% | ~600 | **Yes** |
| 650 | 6 ms | 0% | ~620 | No |
| 700 | 6 ms | 0% | ~660 | No |
| 500 (recovery) | 5 ms | 0% | ~640 | Catches up |

Notes:
- Each row is a 2 min step without its first 30s, while the system adjusts. This makes no difference here, but helps when a step starts with a spike.
- The 60s ramp to 500 isn't included.
- At the 500 baseline, published is higher than sent because order-service was still sending orders that queued during the ramp.

Observations:
1. The API isn't the limit: 0 errors and a flat response time at every step.
2. Above 600 orders/s, order-service can't publish events as fast as orders arrive, so orders queue. Then inventory-service falls behind too.
3. No service is short of CPU, GC time or DB connections, so the limit is likely in how order-service's outbox publisher works. 

On a real project I'd report this to the developers with the evidence, then rerun the test after their fix to confirm it.

## How I got there

I started with a rough profile, refined it while fixing setup issues, and repeated the final run to confirm the results.

| Run | RPS steps | Capacity | What happened |
|---|---|---|---|
| 1 | 100, 300, 500, 700 | - | Invalid setup: the JMeter thread cap was too low to reach the target rate. |
| 2 | 100, 300, 500, 700 | - | Invalid setup: raised the cap, but connection resets from 500 RPS (`java.net.SocketException: Connection reset`). |
| 3 | 300-550, +50 | - | Invalid setup: same connection resets, and the machine froze from 450 RPS. |
| 4 | 300-550, +50 | >= 550 | Turned on "Same user on each iteration", so connections are reused: no more resets, every step passed. |
| 5 | 550-1050, +100 | < 650 | Tested the limit. The API took in 1050 req/s, but only handled about 600-650 events/s. The machine ran out of memory and froze twice. |
| 6 | 500-700, +50 | 550 | No freezes, 0 errors. Events fell behind from 600 RPS. |
| 7 | 500-700, +50 | **600** | Final run: repeat of run 6. Same publisher limit, but 600 kept up this time. |


## Notes & Lessons learned

- **Don't start or end a load profile at 0 RPS.** JMeter's Throughput Shaping Timer fails at the start, or hangs at the end.

- **Size the thread cap for slow responses.** I used the smoke test's 6 ms, the best case, and the cap limited the load. Now: peak RPS x slowest acceptable response time x 1.5 + spare threads.

- **Define stop criteria before the first run.** My PC became unresponsive and I had to stop JMeter by hand. In a shared environment I would need to set an automatic stop.

- **Throughput above the target doesn't mean the test is broken.** Grafana once showed 739 RPS on a 700 RPS step, and my first thought was that the test was invalid. It was a short freeze: requests piled up, then JMeter sent them all at once to catch up.

- **Consumer lag alone doesn't show if the event-driven system keeps up.** Lag only counts events already in Kafka. In my case orders piled up earlier, in the order service's outbox, while lag looked fine.

- **Read metrics together, not one by one.** In the final run, events published at 650 RPS were only about 5% lower than orders accepted, and I thought it was noise. But published stayed lower at 700 too, consumer lag kept growing, and in recovery published was much higher than accepted. Together, these showed a real limit.

Local setup notes (issues specific to running everything on one machine):

- **Turn on "Same user on each iteration".** It was off, so JMeter acted as a new user on every iteration and kept opening new connections. From 500 RPS the JMeter report showed `java.net.SocketException: Connection reset`, which looked like the app's limit. After I turned it on, the errors were gone.

- **Restart the Docker stack before each run** (`docker compose down`, then `up`). One run on a stack that had been up for over an hour ran out of memory, and Linux killed JMeter mid-test. A restart gives every run the same start: empty databases and queues, and freed memory.
