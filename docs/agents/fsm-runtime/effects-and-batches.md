# Downstream effects and batches

## Downstream calls

**Untracked calls:** Hook delivery is at least once. Make downstream effects
idempotent with stable identities, and store needed operation receipts or
checkpoints in host-owned durable storage. A timeout or crash can leave an
unknown outcome; reconcile with the downstream system before repeating an
unsafe call. If no safe reconciliation or repeat is possible, surface the
uncertainty for intervention. Leases fence runtime reports, not external
systems.

**Optional tracking:** Call `runtime.TrackOperation` from an active hook using
a stable key and host-supplied behavior, comparison, result codecs, and
provider evidence. Tracking persists intent and confirmed results; a repeat
of an unknown effect requires definitive reconciliation or a verified provider
guarantee that covers possible late calls. A confirmed success with an
unavailable required result blocks progression. Declare compensation
prerequisites and use a distinct key; operator resolution and retry or abort
are separate authorized actions. Tracking is not a general-purpose activity
lifecycle or an exactly-once guarantee.

See [ADR 0013](../../adr/0013-track-downstream-operations-within-transitions.md),
the [detailed implementation contract](../../fsm-runtime-implementation-contract.md),
and the Go [host wiring guide](https://github.com/reinaldoborges/rff-go/blob/master/README.md#transition-acceptance).

## One transition for a batch

For a renewal run, the host may use one batch entity and one target-state hook
to process many records:

1. Give the run a stable identity; persist its membership or a restart-safe
   enumeration cursor and durable per-record progress in host storage.
2. Use a stable business operation key for each record. Reconcile unknown
   downstream outcomes before repeating an effect, and persist a result or
   checkpoint after confirmed work. A crash between an external effect and
   its checkpoint still requires downstream idempotency or reconciliation.
3. On retry, resume unfinished records. Return an error for the host classifier
   when the batch cannot complete under its policy. Commit the target batch
   state only after the hook succeeds and host invariants hold. Decide
   explicitly how partial failure, cancellation, and compensation work.
4. Protect records against concurrent runs in the host: the runtime
   reservation covers the batch entity, not each record. Size timeouts for the
   workload or split it into smaller domain milestones.

Alternatively, give each record an entity and independent transition
execution; the host still owns durable fan-out and batch aggregation. Neither
approach supplies a built-in batch lifecycle or exactly-once external effects.
See the
[renewal example](https://github.com/reinaldoborges/rff-go/tree/master/examples/renewal)
and [conformance checks](https://github.com/reinaldoborges/rff-go/blob/master/docs/testing-runtime-conformance.md).
