# Retry and recovery

## Configure a transition policy

The host selector supplies `fsm.Policy`; the runtime pins it at acceptance.
Set `MaxAttempts`, `AttemptTimeout`, `OverallTimeout`, and `RetryDelays`
explicitly. There are no framework defaults. These values are illustrative,
not recommended defaults:

```go
short := fsm.Policy{
    MaxAttempts: 3, AttemptTimeout: 5 * time.Second,
    OverallTimeout: 30 * time.Second,
    RetryDelays: []time.Duration{time.Second},
}
long := fsm.Policy{
    MaxAttempts: 3, AttemptTimeout: 20 * time.Minute,
    OverallTimeout: 2 * time.Hour,
    RetryDelays: []time.Duration{2 * time.Minute},
}
```

- `MaxAttempts` includes the first attempt and all started hooks in a control
  cycle, including `Retry` and `Recover`. A started attempt with an unknown
  outcome also counts.
- `AttemptTimeout` limits one attempt. `OverallTimeout` starts at acceptance
  and includes queueing, work, retry hooks, and delays. Lease expiry is
  separate; a timed-out hook that ignores cancellation may still cause effects.
- Configure at least one retry delay for automatic retries. The last delay
  repeats after the schedule is exhausted; an empty schedule requires
  intervention. Attempt or deadline exhaustion does not silently abort.

For renewed budgets and preserved history, see
[ADR 0011](../../adr/0011-recovery-control-cycles.md) and the
[acceptance matrix](../../first-slice-acceptance.md#requests-concurrency-and-retries).

## Retry, recover, or abort

```mermaid
flowchart TD
    A[Target hook starts] -->|success| C[Fenced domain commit]
    A -->|retryable failure| R[Retry hook, then original hook]
    R -->|within policy| A
    A -->|exhausted or intervention| I[NeedsIntervention]
    R -->|exhausted or intervention| I
    I -->|authorized retry| S[Resume blocked hook]
    S -->|Enter or Transition| A
    S -->|Retry| R
    I -->|authorized abort| B[Recover hook]
    C -->|definitive rejection| B
    B -->|success| X[Aborted]
    B -->|exhausted| IR[NeedsIntervention during recovery]
    IR -->|authorized retry| B
```

An authorized retry or abort starts a fresh attempt budget and deadline;
identical control replay does not renew them. Retry resumes the blocked stage.
A definitive commit rejection automatically starts recovery; an unknown commit
outcome is reconciled, not treated as rejection. Recovery cannot guarantee
external effects are undone. A post-commit notification failure uses
notification repair or waiver, not transition abort.

For phase gates and unknown attempts, read the
[architecture baseline](../../architecture/transition-execution.md) and
[first-slice acceptance matrix](../../first-slice-acceptance.md#requests-concurrency-and-retries).
