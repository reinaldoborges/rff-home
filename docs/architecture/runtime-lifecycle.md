# Runtime lifecycle

The optional runtime coordinates durable workflows, timers, and workers. The
host owns domain state, authorization, policies, adapters, and business audit.
The first runtime is a single-node baseline; multi-node coordination remains
deferred.

## Work and ingress

- Commands start workflows. Typed, durable, idempotent inputs carry external
  events or human decisions; the host owns receivers, authentication,
  authorization, and domain mapping.
- Timers are durable, but persisted deadlines—not timer delivery time—determine
  whether time has elapsed. Timer scheduling is not atomic with domain state;
  the host reconciles missing timers from durable domain data.
- In the framework model, activities are application-defined operations
  outside deterministic state-machine logic. In the first Go slice, the
  runtime dispatches transition hooks within their authoritative transition
  execution; it does not provide a general free-standing activity API or
  arbitrary typed activity results.
- Hook delivery is at least once. Handlers and side effects need stable
  idempotency identities; cross-store exactly-once effects are not promised.
- Persist transition, attempt, and worker history needed for recovery and
  diagnosis. Applications own business audit records. Do not persist secrets
  in workflow payloads or logs; retention periods are deployment-specific.

## Workers and supervision

- A single logical coordinator schedules work, manages leases and retries, and
  observes worker health. Workers claim leased hooks, renew leases while active,
  and report outcomes; they do not commit domain state.
- The coordinator's per-entity transition generation fences host commits.
  Separate worker-activity generations fence claims, renewals, and reports.
  Neither fence stops an external call already in progress.
- The in-memory `WakeupQueue` carries coalescible hints, not durable work.
  Polling and reconciliation recover discoverable work after a lost hint or
  restart. It is distinct from the task-manager fixture's transient
  invitation-notification channel.
- The optional embedded lifecycle polls transition and commit work and
  supervises bounded hook workers. Continuation, typed input, timer delivery,
  and notification paths require explicit configuration; the host schedules
  any required reconciliation not managed by the lifecycle.
- A durable notification intent is dispatched as a separate worker activity
  with stable identity and idempotency. Its delivery retries independently
  from transition hooks; execution completion waits for handoff, not consumer
  delivery.
- Readiness is distinct from worker capacity. A stopped or failed configured
  path must be visible and recoverable. Graceful shutdown drains work until its
  deadline; cancellation cannot guarantee an external call has stopped.
- Report coordinator/persistence health separately from worker health and
  capacity. Include structured logs, health/readiness checks, and basic
  workflow/worker metrics; defer distributed tracing and advanced dashboards
  until deployment needs justify them.
- The Go API is embeddable and typed. The first slice has no built-in HTTP
  server, webhook receiver, external scheduler ingress, or production control
  plane. A local fixture CLI is test-only and uses fixture authorization.

SQLite and MySQL adapters are implemented; neither is an exclusive storage
commitment. PostgreSQL, object storage, caches, secrets stores, cloud
connectors, and dedicated brokers remain candidates, not commitments.

For executable lifecycle configuration, see the
[lifecycle guide](../agents/fsm-runtime/lifecycle.md).
For host-controlled retry, recovery, continuation, and downstream effects, see
the [implementation contract](../fsm-runtime-implementation-contract.md).
