# Select durable work through projections with bounded integrity guarantees

Repeatedly scanning serialized history for eligible work is costly, so adapters
maintain minimal transactional projections and validate selected candidates
against authoritative records. Because hidden projection corruption cannot be
detected by candidate validation, selection does not promise global
completeness under corruption; integrity sweeps are optional and report only
their inspected coverage. Detected findings quarantine the smallest safely
identified dependent scope, allowing independently validated work to continue.
This trades guaranteed detection on every poll for efficient selection while
retaining explicit failure and authorized repair paths. See the resolved
[queryable metadata](https://github.com/reinaldoborges/rff-home/issues/62),
[selection semantics](https://github.com/reinaldoborges/rff-home/issues/66),
[integrity supervision](https://github.com/reinaldoborges/rff-home/issues/67),
and [quarantine scope](https://github.com/reinaldoborges/rff-home/issues/68)
decisions.
