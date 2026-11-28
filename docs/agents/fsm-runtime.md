# Using the FSM and runtime

Use this page to choose an execution model and inspect transition progress.
Load the linked reference only for the concern being designed or implemented.
The [architecture baseline](../architecture.md) and its linked ADRs are
authoritative; the [Go README](https://github.com/reinaldoborges/rff-go/blob/master/README.md)
documents the current implementation. The Go framework is experimental, not
production-ready by virtue of passing its first-slice gate.

**Status:** Manual transitions, durable Continuation, optional Downstream
operation tracking, indexed durable-work selection, Integrity findings,
authorized maintenance, and an optional embedded lifecycle are implemented in
the experimental Go runtime. The host supplies domain persistence,
authorization, policies, and downstream adapters. See the
[implementation contract](../fsm-runtime-implementation-contract.md).

## Choose the execution model

1. Define application-owned entity IDs, states, events, and inputs, plus a
   versioned machine. Keep selectors and guards pure; define a target-state
   handler for each state and classify failures using safe data. Initialization
   selects an initial state separately, without a synthetic event. A one-state
   machine is valid; terminal states are optional. Model reopening explicitly.
2. Use the FSM alone when the host will execute work, persist state, and handle
   recovery. The machine selects; it does not run hooks or commit state. See
   the [standalone example](https://github.com/reinaldoborges/rff-go/tree/master/examples/fsm).
3. Use the runtime when accepted transitions need durable progress, worker
   retries, and recovery. Supply the persistence adapter, versioned codecs,
   host domain commit, and authorization. Embed the lifecycle or schedule
   workers and reconciliation yourself; wakeups are hints, so poll and recover
   after errors. The host still owns domain state, side-effect idempotency, and
   audit.
4. Choose domain states for meaningful committed milestones or waiting points.
   Put work for a milestone in its **target** handler, before that target is
   current. Split processes when milestones need separate retry or recovery;
   do not make `Retrying` a domain state. Reversing a committed milestone is an
   application-defined transition, not automatic rollback.

```mermaid
sequenceDiagram
    participant H as Host
    participant R as Runtime
    participant W as Worker
    participant D as Host domain store
    H->>R: Request event with stable key
    R->>R: Select target and reserve entity durably
    R->>W: Run target-state hook
    W-->>R: Success or classified failure
    alt Hook succeeded
        R->>D: Fenced domain commit
        D-->>R: Durable success or rejection receipt
    else Hook failed
        R->>R: Retry or require intervention
    end
    R-->>H: Inspect progress and committed outcome
```

Hooks receive an immutable execution context with entity identity, source and
target, accepted input, idempotency key, and attempt metadata. Initialization
has no source or event. Retry and recovery hooks also receive persisted safe
failure data.

Acceptance means the execution was recorded, **not** that the new state was
committed. Only one transition execution may be active per entity; a different
request while reserved is busy. The host commit checks the expected state and
fence. With separate stores, reconcile a durable receipt rather than rerunning
successful work. See [ADR 0004](../adr/0004-host-supplied-transition-persistence.md).

## Inspect transition execution

Execution status is distinct from committed domain state:

| Status | Meaning |
| --- | --- |
| `Waiting` | Accepted work is waiting to run or retry. |
| `Running` | Transition work or its commit is in progress. |
| `Notifying` | The target is committed and notification intent is being handed off. |
| `NotificationRepair` | The target is committed, but handoff needs retry or an authorized waiver. |
| `NeedsIntervention` | Pre-commit work or recovery needs an authorized decision; the reservation remains held. |
| `CommitRejected` | The host durably rejected the commit; automatic recovery follows with the reservation held. |
| `Aborting` | Recovery for an abort or definitive rejection is in progress. |
| `Complete` | The execution is settled after commit and any required notification handoff. |
| `Aborted` | Recovery completed without this execution committing its target; external effects may remain. |

Attempts, errors, retry counters, and lease ownership are execution metadata,
not domain states. Post-acceptance failures are recorded on the execution;
acceptance alone does not report the eventual outcome.

```mermaid
stateDiagram-v2
    [*] --> Waiting: transition accepted
    Waiting --> Running: attempt starts
    Running --> Waiting: app policy authorizes retry
    Running --> Notifying: work succeeds, state committed, notification enabled
    Running --> Complete: work succeeds, state committed, notification disabled
    Notifying --> Complete: notification intent durably handed off
    Notifying --> Notifying: outbox handoff retry
    Notifying --> NotificationRepair: handoff requires a decision
    NotificationRepair --> Notifying: authorized handoff retry
    NotificationRepair --> Complete: authorized waiver durably recorded
    Running --> NeedsIntervention: policy exhausted or requires a decision
    Running --> CommitRejected: host records definitive commit rejection
    CommitRejected --> Aborting: definitive rejection authorizes recovery
    Waiting --> NeedsIntervention: deadline policy requires a decision
    NeedsIntervention --> Waiting: authorized retry of same transition
    NeedsIntervention --> Aborting: explicit pre-commit abort
    NeedsIntervention --> Aborting: authorized retry of recovery
    Aborting --> NeedsIntervention: recovery policy exhausted or deadline elapsed
    Aborting --> Aborted: recovery outcome durably recorded
    Complete --> [*]
    Aborted --> [*]
```

This is a protocol overview, not an exhaustive transition map. See
[retry and recovery](fsm-runtime/recovery.md) for phase gates and budget
semantics.

## Advance the workflow

- **Explicit request or human decision:** After the prior execution completes
  and releases its reservation, submit the next event with a stable key. For a
  human wait, commit a meaningful waiting state, then use typed human-decision
  ingress. The host authorizes and maps input; the runtime provides no UI or
  receiver.
- **Runtime-managed Continuation:** Opt in per committed state and supply
  version-pinned, side-effect-free behavior and a separate explicit policy.
  Configure durable discovery and a host acceptance fence that detects changed
  revisions, including A-to-B-to-A. The runtime reconciles unknown acceptance
  and supports authorized retry or waiver. A target hook is too early: its
  target is not yet committed and the entity is reserved. See
  [ADR 0012](../adr/0012-durable-transition-continuation.md).
- **Host-managed progression:** The host may durably discover a committed
  milestone, persist a stable next request, and reconcile delivery itself,
  including reservation waits and unknown acceptance.

## Run workers and accept inputs

Use the [lifecycle guide](fsm-runtime/lifecycle.md) for embedded supervision,
inputs, timers, storage constraints, and integrity maintenance. Configure
progress paths explicitly; the host schedules required scans not managed by the
lifecycle.

## Configure durable storage and integrity maintenance

See the [durable-work selection reference](fsm-runtime/lifecycle.md#durable-storage-and-integrity)
for identifier limits, adapter schema behavior, optional integrity sweeps,
authorized repair, and their limits.

## Set a policy for each transition

See [retry and recovery](fsm-runtime/recovery.md#configure-a-transition-policy)
for attempt budgets, timeouts, retry delays, and the absence of implicit
defaults.

## Retry, recover, or abort

The host defines compensation; recovery cannot guarantee external effects are
undone. A post-commit notification failure uses repair or waiver, not transition
abort. See [retry and recovery](fsm-runtime/recovery.md).

## Downstream calls

Hook calls are at least once. The host owns idempotency and reconciliation;
optional runtime tracking does not provide exactly-once effects. See
[downstream effects and batches](fsm-runtime/effects-and-batches.md).

## One transition for a batch

The host owns batch membership, fan-out, per-record progress, and concurrency.
The runtime reservation covers the batch entity, not its records. See
[batch patterns](fsm-runtime/effects-and-batches.md#one-transition-for-a-batch).
