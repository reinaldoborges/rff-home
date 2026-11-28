# Continuation implementation contract

Continuation is optional per committed state, including initialization. The
host owns machine behavior, domain state, persistence, authorization, policy,
and recovery. Continuation is not a general-purpose scheduler.

## Intent and evaluation

- At transition acceptance, pin eligibility, machine behavior, and an explicit
  Continuation policy for the target state. A successful opted-in commit creates
  one logical intent identified by originating execution and commit operation.
  Definitive rejection or a non-opted-in commit creates none.
- With a shared transaction, persist domain change, receipt, and intent
  atomically. With separate stores, the host atomically retains a discoverable
  marker with the successful commit and receipt. Reconcile replayable markers
  into the runtime; acknowledge or advance a cursor only after persistence.
  Failed pagination gaps remain durably retryable. Duplicate and conflicting
  markers are respectively replayed or reported explicitly.
- Reconcile a lost host-commit response and wait for the originating
  reservation to be released, including notification repair or handoff. No
  Continuation attempt or deadline is consumed while waiting. Disabling
  notification does not disable Continuation.
- Use a fenced evaluator with the pinned machine behavior. It is
  side-effect-free and may read current durable data. Before a decision is
  recorded, a crash may cause reevaluation against changed data. Afterwards,
  replay the first durably recorded next event or no-continuation decision.
  Missing behavior blocks visibly; never substitute another version.

Decision: [durable discovery](https://github.com/reinaldoborges/rff-home/issues/33#issuecomment-7106968085).

## Successor acceptance

- Bind one stable successor request identity to the originating intent and
  commit, entity, event, and semantic inputs. Matching replay returns the same
  accepted execution; changed semantics conflict. Reconcile acceptance by
  identity before checking stale origin. A matching acceptance receipt wins
  even after the entity changes.
- The host supplies a non-reused origin identity or revision that changes on
  every committed FSM-state change, including changes by writers outside the
  runtime. Compare it atomically at acceptance and establish a durable fence
  respected by all such writers. State-value equality alone cannot detect
  A-to-B-to-A. A proven unaccepted request with a changed origin is
  superseded; pending, conflicting, or unverifiable evidence remains visible.
- For separate stores, the runtime prepares under its entity reservation; the
  host atomically validates origin and records the authorized acceptance
  receipt and fence; the runtime finalizes the same successor. The host receipt
  is authoritative if finalization or the response is lost. Persist sufficient
  evidence to recover that execution. A shared store can do this atomically.
- Provisional claims are not accepted executions. A lost response is not proof
  of absence. Release a host fence only after safe release by the accepted
  execution or fenced cancellation proving the prepared request can no longer
  be accepted. Stuck claims require observable repair. A host unable to enforce
  the fence must explicitly block or reject acceptance.
- Authenticate and authorize the host workload principal for each new
  acceptance. Record principal and authorization decision with the receipt;
  later credential rotation or policy changes do not undo acceptance. A
  definitive denial requires intervention; a temporary authorization failure
  can retry. Host authorization separately controls replay and inspection
  disclosure and must not prevent internal recovery.

Decision: [acceptance and origin races](https://github.com/reinaldoborges/rff-home/issues/35#issuecomment-7108260407).

## Policy and controls

- The host supplies maximum attempts, per-attempt timeout, overall active-time
  deadline, and retry delays; there are no implicit defaults. One started
  drive counts even if its outcome is unknown. A claim lost before start does
  not count. A subsequent drive reuses a recorded decision. Delays progress
  through the schedule, repeating the last; an empty schedule requires
  intervention.
- Start the first cycle when the successful origin receipt and original
  reservation release are durably observed. Queueing, retry delays, downtime,
  and compatibility blocks consume its deadline. A recorded reservation wait
  parks the same drive and pauses its remaining per-attempt and overall time
  across restart, without charging another attempt. Do not park over an
  unresolved in-flight acceptance or refund an elapsed timeout.
- Exhaustion, deadline expiry, or definitive non-stale rejection requires
  intervention. Acceptance lookup and finalization of already accepted work
  remain allowed after exhaustion; they do not authorize a new delivery.
  Restored pinned behavior resumes within the existing budget.
- An authorized retry from intervention starts a fresh cycle with the pinned
  policy and preserves history. Reuse an existing decision and identity; if no
  decision was recorded, reevaluate. Reconcile unknown acceptance before
  another delivery.
- An authorized waiver may be requested before acceptance, including while
  waiting or compatibility-blocked. Finalize it only after pending evaluation
  and acceptance are reconciled or fenced so they cannot later record or
  accept. Unknown acceptance remains pending or rejects the waiver. An
  accepted successor uses its own recovery; waiver never undoes the origin
  commit or bypasses notification repair. Terminal no-continuation,
  superseded, or accepted outcomes cannot be rewritten as waived.
- Retry and waiver are fenced, serialized, authorized, audited with principal
  and safe reason, and deduplicated by stable control-request identity.
  Identical replay returns the prior result without renewing the budget;
  changed semantics conflict. Inspection exposes safe policy, phase, pause,
  history, decision, successor, diagnostics, and control outcomes.

Decision: [policy and intervention](https://github.com/reinaldoborges/rff-home/issues/37#issuecomment-7108937709).
