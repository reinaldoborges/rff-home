# Transition execution

The optional runtime persists the processing of an accepted request to move an
entity from its committed state to a selected target state. It does not own
application domain data or require event sourcing.

## Acceptance and state changes

- A transition execution is separate from the application's deterministic
  state machine. The framework defines a versioned record and typed persistence
  port; the host selects and injects an adapter.
- Acceptance atomically persists the execution snapshot, idempotency mapping,
  and one-active-execution reservation. Acknowledgment means this write is
  durable, not that the target state is committed.
- The typed Go FSM uses application-owned entity IDs, states, events, and
  inputs. Pure synchronous selectors run once over prepared immutable input;
  initialization has a separate selector and no synthetic event. Selection
  pins the target, effective policy, and notification default.
- The application owns the committed `current` state. The execution records
  `previous` and `next`; target-state work runs before `next` becomes current.
  Initialization invokes the initial state's entry hook.
- Only one execution may be active per entity. A different concurrent request
  receives a busy/conflict result. A matching idempotency key returns its
  existing execution only when all semantic request fields match.
- A renewable persisted lease issues a monotonically increasing per-entity
  fencing generation. The host's authoritative commit boundary rejects stale
  generations, including when runtime and domain data use separate stores.
- Machine ID/version pins selectors, hooks, and failure classification.
  Versioned codecs preserve the minimal retry input using stable semantic
  identity or a durable immutable reference. Transition-record schema versions
  are distinct from machine and domain-schema versions.
- A host-authorized, audited migration may convert quiesced pre-commit work
  before the work-success marker. It preserves request and operation identity,
  history, reservation, deadlines, notification choice, and policy meaning
  without rerunning selection. The host coordinates any domain-store cutover;
  commit-pending and later phases settle under their original version. See
  [ADR 0009](../adr/0009-persisted-execution-compatibility.md).
- Missing pinned behavior or an incompatible state blocks only the affected
  execution without changing its phase or releasing its reservation. An
  unreadable or unmigratable record schema fails adapter initialization
  without writes.

## Commit and recovery

- Before host commit, persist a work-success/commit-pending marker and stable
  operation ID. The host commits `next` only after successful work, checking
  `previous` and the current fence, and writes a durable receipt with domain
  state. Reconcile a lost response from that receipt; never rerun successful
  work just because the response is unknown.
- A host may record a definitive rejection when the expected source or a
  current invariant no longer holds. Under the current fence, it records a
  durable rejection receipt without changing domain state or creating
  notification intent. Unknown outcomes, transient failures, and stale fences
  are not rejections. A rejected execution enters `CommitRejected`; that
  receipt authorizes recovery, while the rejected commit and successful hook
  are not retried. See [ADR 0010](../adr/0010-definitive-commit-rejection.md)
  and [ADR 0011](../adr/0011-recovery-control-cycles.md).
- The pinned policy defines attempt count, per-attempt and overall timeouts,
  retry delays, and failure classification. All started hooks in a control
  cycle share its attempt budget. Authorized retry or abort starts a fresh
  budget and deadline while preserving prior deadlines and history.
- Recovery is application-defined; `Aborted` means recovery completed, not
  that external effects were reversed. External effects may remain.
- Successful domain commit precedes notification. When enabled, a durable
  notification intent is handed off by execution ID; completion waits for
  durable handoff, not consumer delivery. A handoff failure needs repair or an
  authorized durable waiver, never rollback of committed domain state.
- Notification delivery has its own worker activity and retry lifecycle; it
  does not rerun transition hooks or change committed domain state. The
  per-execution notification override is tri-state: inherit the selected
  default, enable, or disable.

For detailed host obligations, see the
[FSM/runtime guide](../agents/fsm-runtime.md) and
[implementation contract](../fsm-runtime-implementation-contract.md).
Durable Continuation and tracked downstream operations are separate,
optional capabilities; see [ADR 0012](../adr/0012-durable-transition-continuation.md)
and [ADR 0013](../adr/0013-track-downstream-operations-within-transitions.md).
