# Run the runtime

The host can embed `runtime.NewLifecycle` to poll transition and commit work
and run bounded hook workers. Store support alone does not enable progress
paths. Configure Continuation, typed inputs, timers, and notifications before
`Start`; schedule required scans that the lifecycle does not manage, including
compatibility revalidation and separate-store successor recovery.

Monitor path errors and `Status()`. Readiness reflects successful checks and
running required paths, not an empty backlog or available worker capacity. An
optional integrity-sweep path does not affect readiness; monitor its progress,
health, and overdue status separately. Recoverable errors retry; correct
stopped paths and call `RestartPath`. Call `Shutdown` even if startup reports
an error, since independent paths may be running.

Shutdown stops claims and drains work while renewing active leases until its
deadline, then cancels and stops renewal. A deadline error does not mean an
external call that ignores cancellation has stopped. Ensure one logical
lifecycle coordinates a store; global capacity and multi-node coordination are
not provided.

Typed input and timer handlers can run under the lifecycle, but the host owns
external receivers, authentication, authorization, domain mapping, and
durable handler deduplication by input or timer ID. Timer scheduling is not
atomic with domain state: reconcile missing timers from durable host state.
Timers are not a recurring or batch scheduler. See the Go
[embedded lifecycle guide](https://github.com/reinaldoborges/rff-go/blob/master/README.md#embedded-transition-lifecycle).

## Durable storage and integrity

Execution IDs, including generated IDs, timer IDs, and input IDs, must be
nonempty valid UTF-8 of at most 256 bytes, including with custom adapters.
Their identity is byte-exact and case-sensitive, without Unicode
normalization. Other identifiers are not subject to this limit.

SQLite and MySQL reject unsupported adapter schemas without migrating or
rewriting them; plan explicitly for existing data before upgrading. MySQL
requires strict SQL mode on every pooled connection, which host transaction
callbacks must preserve. See the Go
[SQLite](https://github.com/reinaldoborges/rff-go/blob/master/README.md#sqlite-acceptance-store)
and [MySQL](https://github.com/reinaldoborges/rff-go/blob/master/README.md#mysql-acceptance-store)
adapter guidance.

Ordinary polling validates selected candidates, but corrupt projections can
hide work. Optional bounded sweeps report only their inspected coverage and do
not establish a current global integrity snapshot. For findings, use the
authorized worker-free maintenance API. It can rebuild derived projections
from readable records; unreadable authority requires trusted restoration, not
automatic rewriting. Execution restoration preserves original bytes and does
not resolve unknown external effects. For quarantine scope, audit, restoration,
and pending-input limitations, see
[integrity maintenance](https://github.com/reinaldoborges/rff-go/blob/master/README.md#timer-integrity-maintenance),
[pending input selection](https://github.com/reinaldoborges/rff-go/blob/master/README.md#pending-input-selection-integrity),
and [durable-work selection](../../architecture/durable-work-selection.md).
