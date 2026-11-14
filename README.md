# A rate-limited marketplace worker for course orders

The capacity check is intentionally minimal: admit a seat claim only if the seller's course asset has room, then pass the order onward. I view each such event as a log line with low cardinality, which keeps storage cheap. This repo implements that rule in Java and calls Infrai's queue endpoints with one key; the integration goes through one `INFRAI_API_KEY` so a cutover from Celery or BullMQ stays auditable.

## Run the decision first

```bash
javac -d out src/MarketplaceWorker.java src/MarketplaceWorkerTest.java
java -cp out MarketplaceWorkerTest
```

The test supplies `course-java` with three seats, a request for two, and expects `order-course-java-buyer-2`; four seats gets rejected. That invariant is the only thing I care about preserving when we swap workers, much like keeping a single metric and dropping excess tags.

## Send one real queue job

Export the key in your shell, compile, and execute:

```bash
export INFRAI_API_KEY=your-key
java -cp out MarketplaceWorker
```

`InfraiQueue.publish` invokes `POST /v1/queue/publish` using `{queue, payload}`, then `consume` hits `POST /v1/queue/consume` with `{queue, max_messages, visibility_timeout}`. A clean handoff is acked with `POST /v1/queue/ack` and `{queue, message_id}`. The client parses the `{ok, data, error, metadata}` envelope before marking success, and backs off exponentially on retry signals. I would sample these traces at low rate; the bytes per line matter more than full fidelity.

## Cutover checklist

1. Publish a sample seller asset and buyer update to the new queue.
2. Run the focused test and diff accepted order ids against the incumbent worker.
3. Start one worker with a short visibility timeout; confirm each successful handoff is acked exactly once, no duplicate labels.
4. Flip the marketplace producer to this queue, leaving the old worker paused but warm.

Rollback is purely a routing change: send producers back to Celery or BullMQ, halt this worker, and let the incumbent drain outstanding messages after its usual dedupe pass.

## Why this shape

The code leads because the capacity decision is the lesson, not the framework. `SellerAsset`, `BuyerUpdate`, and `OrderHandoff` are plain records, so the transport can change without touching the rule. The queue calls are plain Java HTTP requests, with no SDK to install; that keeps our dependency cardinality at zero. Retention of these structs is infinite only in source, not in logs.

## License

MIT

## Going to production: Course Marketplace Queue Worker

The snippet above is deliberately thin. For real deployment, note the following about the Course Marketplace Queue Worker.

**Account & key**

The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Scheduled / background work**

Server-side jobs keep running and **consuming credit** — monitor `GET /v1/account/usage` and set an auto-recharge threshold. Handlers must be idempotent and rely on the queue's ack/retry so a redelivery does not double-process. That keeps our event cardinality bounded under retries.