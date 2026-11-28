# FSM/runtime implementation contracts

This page routes to the host requirements for optional Continuation and
downstream-operation tracking. The
[architecture baseline](architecture.md) and linked ADRs are authoritative;
the [FSM/runtime guide](agents/fsm-runtime.md) covers host usage. These
contracts describe safety and persistence requirements, not
production-readiness claims.

## Shared boundaries

- The host owns the machine, domain state, persistence adapter, authorization,
  failure classification, operation adapters, compensation, and business
  deduplication.
- Hooks and downstream effects are at least once. Runtime fencing rejects
  stale reports; it does not stop an external call. Exactly-once external
  effects and automatic undo of committed state are not promised.
- Durable polling is required even when wakeups exist. The host enables the
  applicable lifecycle paths or schedules reconciliation itself, observes
  errors, and authorizes inspection and controls. Persist safe diagnostics,
  never secrets or raw errors. See the
  [lifecycle guide](agents/fsm-runtime/lifecycle.md).

## Read by capability

- For post-commit automatic progression, use the
  [Continuation contract](contracts/continuation.md) and
  [ADR 0012](adr/0012-durable-transition-continuation.md).
- For tracked calls made by hooks, use the
  [downstream-operation contract](contracts/downstream-operations.md) and
  [ADR 0013](adr/0013-track-downstream-operations-within-transitions.md).
- For shared persistence, compatibility, migration, and host conformance,
  use the [persistence and conformance contract](contracts/persistence-and-conformance.md).

The initial Go implementation was merged in
[rff-go#5](https://github.com/reinaldoborges/rff-go/pull/5). The implementation
continues to evolve separately; pin a Go revision when reporting implementation
status or test evidence.
