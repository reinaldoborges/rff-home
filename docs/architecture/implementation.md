# Implementation boundary

The first Go slice lives in
[`reinaldoborges/rff-go`](https://github.com/reinaldoborges/rff-go), separate
from this home repository, in the experimental module
`github.com/reinaldoborges/rff-go`. This home repository remains authoritative
for the glossary, architecture, ADRs, and [acceptance matrix](../first-slice-acceptance.md).

## First slice

The first slice is a single-node end-to-end implementation: typed deterministic
state machines, host-injected transition persistence (SQLite was the first
adapter), transient wakeups with recovery polling, leased hook execution, and
the task-manager fixture. The [first-slice acceptance gate](https://github.com/reinaldoborges/rff-home/issues/22)
passed. This is not a production-readiness claim.

The Go repository exposes `fsm` and `runtime` packages; adapters implement
runtime contracts under `adapters/`. Reusable code does not depend on concrete
adapters or the task-manager fixture. Keep coordinator/worker internals
private where possible. The fixture and conformance harness stay internal;
provide a runnable local/test CLI under `cmd/`.

Do not create packages for deferred capabilities merely to fill the conceptual
architecture. Split modules or repositories only when independent ownership,
dependency, or release needs justify it.

## Deferred

The first slice excludes multi-node coordination, cloud-specific adapters,
production identity-provider integrations, concrete crypto/KMS APIs, MCP, and
a production control plane. Also deferred are the permanent project name,
distribution plans, a real first-adopter workflow, additional storage,
messaging, and identity adapters, general Pub/Sub helpers, numeric RTO/RPO and
availability targets, and stable API compatibility guarantees.

The [implementation-agent contract](../implementation-agent-contract.md)
covers issue handoffs, repository guidance, examples, and verification.
