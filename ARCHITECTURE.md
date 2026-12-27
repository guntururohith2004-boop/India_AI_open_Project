# Tomato Live — System Architecture

## 1. High-Level Architecture Diagram

```mermaid
flowchart LR
    Client["Customer / Restaurant / Rider / Evaluator"] --> API["FastAPI Order & Rider API\n(JWT + Rate Limiter + Validation)"]
    API -->|"Idempotent Order + State Machine"| PG[("PostgreSQL\n(Orders, Riders, Offers, Events)")]
    API -->|"POST /api/riders/:id/location (5s pings)"| GEO[("Redis GEO + 60s TTL\n(In-memory Haversine fallback)")]
    API -->|"Enqueue READY order_id"| Q["Async Dispatch Queue\n(4 Concurrent Workers)"]
    Q -->|"GEOSEARCH nearest online rider"| GEO
    Q -->|"Atomic conditional UPDATE + 30s timeout"| PG
    Q -->|"Publish status / location / ETA"| HUB["Realtime TrackingHub\n(SSE + WebSocket)"]
    API -->|"Publish status / location / ETA"| HUB
    HUB -->|"GET /api/orders/:id/track (SSE)\n/ws/orders/:id"| Client
    PG -->|"Tool calls (order, tracking, dispatch)"| AI["AI Support Agent\n(POST /api/support/ask)"]
```

---

## 2. Data Model

| Table | Purpose | Key Columns |
| :--- | :--- | :--- |
| `users` | Auth & RBAC (`customer`, `restaurant`, `rider`, `admin`) | `id`, `email` (unique), `hashed_password`, `role` |
| `restaurants` | Restaurant locations for dispatch & ETA | `id`, `user_id` (FK), `name`, `lat`, `lng` |
| `riders` | Rider capacity & active load tracking | `id`, `user_id` (FK), `capacity`, `active_orders`, `lat`, `lng`, `last_seen_at` |
| `orders` | Core order lifecycle, totals, surge & batching | `id`, `customer_id`, `restaurant_id`, `rider_id`, `status`, `payment_status`, `total`, `surge_multiplier`, `batch_group_id` |
| `order_events` | Immutable audit trail for state changes, dispatch, & AI ops | `id`, `order_id`, `event_type`, `from_status`, `to_status`, `details_json` |
| `dispatch_offers` | 30-second rider offers & expiry tracking | `id`, `order_id`, `rider_id`, `status`, `attempt_number`, `distance_km`, `expires_at` |
| `idempotency_records` | Deduplicates `POST /api/orders` via `Idempotency-Key` | `id`, `actor_id`, `idempotency_key`, `request_hash`, `response_status`, `response_body` |
| `webhook_events` | Deduplicates `POST /api/payments/webhook` by event `id` | `id`, `event_id` (unique), `event_type`, `order_id`, `processed_at` |

---

## 3. Key Design Decisions & Trade-offs

1. **Preventing Double Assignment & Capacity Overflow (Atomic Conditional SQL)**
   * *Choice:* `DispatchWorker.accept_offer` runs three conditional `UPDATE`s inside a single DB transaction (`active_orders < capacity`, `rider_id IS NULL AND status = 'READY'`, and `offer.status = 'PENDING'`), guarded by an async lock.
   * *Trade-off:* Slightly higher DB transaction contention vs. optimistic Redis-only locks, but eliminates split-brain between cache and database invariants.

2. **Offer Timeout & Late Acceptance**
   * *Choice:* Each offer records `expires_at = created_at + 30s` and schedules a background timeout task. On expiry, the offer is atomically marked `EXPIRED` and the order is re-enqueued for the next nearest rider. Any `/accept` after `expires_at` is rejected with `410 Gone` (`OFFER_EXPIRED`).
   * *Trade-off:* In-process timeout tasks are fast and zero-dependency; for multi-node horizontal scaling, these would move to Redis delayed queues / Celery beat.

3. **Scaling High-Frequency Location Writes**
   * *Choice:* `POST /api/riders/{id}/location` writes immediately to **Redis GEO** (`GEOADD`) + a 60-second TTL key (`SETEX`) in `O(log N)` time, while debouncing cold SQL checkpoints to every 15 seconds.
   * *Trade-off:* Avoids saturating PostgreSQL with 10,000+ location writes/minute (50k orders/day city scale) while keeping `GEOSEARCH` nearest-rider queries sub-millisecond.
