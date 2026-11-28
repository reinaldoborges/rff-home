# Tracked downstream-operation contract

Operation tracking is optional per call and bound to the active hook attempt.
Hooks await calls within their existing budget; requesting tracking without
the capability fails explicitly rather than falling back to untracked calls.

## Identity, dispatch, and replay

- Identity is `(transition execution ID, host stable operation key)`, shared
  across Enter, Transition, Retry, and Recover. The first use binds operation
  kind, behavior version, and semantic input through a versioned comparator
  or durable immutable reference. Changed semantics conflict; unverifiable
  equality or missing pinned behavior blocks. Batch keys use stable record
  identity and purpose; compensation uses a distinct key.
- The host deterministically maps identity to a provider-compatible idempotency
  identity without collisions and reuses it across attempts. Cross-execution
  business deduplication remains host/provider-owned.
- Preflight behavior, input, and codecs. Durably record intent and mark
  dispatch as possibly started before invoking the adapter. Persist confirmed
  success and its safe, typed, versioned result or immutable reference before
  reporting success. Explicit no-result success is distinct from missing data.
  Matching replay returns the same result without invoking the provider again.
- Serialize valid claims per identity with durable generations. Stale scopes
  and reports fail explicitly; matching callers may wait or receive pending.
  Different keys may run concurrently under host limits. Transition work
  cannot succeed while started tracked calls are in flight or unresolved; the
  host may intentionally handle a known failure.

Decision: [identity and replay](https://github.com/reinaldoborges/rff-home/issues/34#issuecomment-7107313781).

## Unknown outcomes and intervention

- The host adapter classifies confirmed success, definitive failure, or
  unknown and supplies provider-specific lookup, evidence validation, and
  safe-repeat assessment. Timeout, cancellation, lost response, ambiguous
  error, or process loss is unknown without contrary evidence. A known failure
  is not automatically safe to repeat: automatic retry requires host
  classification as retryable and proof that repeating is safe, including
  partial effects and earlier calls.
- A lookup proves absence only if authoritative for the exact operation and
  earlier dispatches cannot still take effect. A not-found response, expired
  lease, or cancelled context alone is insufficient. Stale responses can be
  used only as evidence validated through current reconciliation.
- Repeat an unknown mutation only when exact provider identity, scope, and
  semantic request are covered by a verified idempotency guarantee throughout
  the period in which old and repeated dispatches could both take effect.
  Recheck evidence and validity at use. A tracked read must also preserve its
  original result semantics. Known success with an unavailable required
  result blocks; do not fabricate or blindly repeat it.
- Reconciliation uses the existing hook attempt and transition policy.
  Temporary lookup failures can retry within that policy. An irreconcilable
  unknown requires intervention and blocks dependent progression.
- During intervention, an authorized operator may submit an evidence-backed
  resolution for the exact unresolved operation. Atomically fence stale
  claims, append the validated outcome and safe audit, and deduplicate by
  stable resolution-request identity. Absence evidence must address late calls;
  success must provide the required result. Resolution does not resume work:
  a separate authorized retry or abort follows existing phase gates.
  Conflicting later evidence requires visible intervention, not history rewrite.

Decision: [unknown-outcome reconciliation](https://github.com/reinaldoborges/rff-home/issues/36#issuecomment-7108450162).

## Recovery and compensation

- Recover is host-defined and uses the existing recovery budget. Ordinary
  retry does not automatically compensate. Tracked compensation has a distinct
  stable key and follows the same tracking and reconciliation rules.
- The host declares and durably binds tracked compensation prerequisites.
  Before dispatch and replay, block on unresolved, missing, unverifiable,
  conflicting, or cyclic prerequisites; incomplete declarations fail closed
  against unresolved effects. A claim that an operation never started needs
  reliable evidence under the fencing rules. The host interprets settled
  outcomes and owns equivalent safety for untracked compensation.
- Authorized abort may enter recovery while an operation is unknown; declared
  independent compensation can proceed, while dependent compensation waits.
  Do not record Aborted while any started tracked operation remains in flight
  or unresolved. Host recovery may intentionally handle a known partial
  effect; Aborted means recovery completed, not that every effect was reversed.
- A separate authorized retry or abort starts the existing fresh control
  cycle and pinned deadline, preserving history; identical replay does not
  renew it. Recovery exhaustion returns to intervention. Definitive commit
  rejection retains its automatic-recovery rule.

Decision: [recovery and compensation](https://github.com/reinaldoborges/rff-home/issues/38#issuecomment-7109072659).
