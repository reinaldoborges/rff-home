# RF-DSF Architecture Baseline

This is the entry point to RF-DSF's agreed design. It is not a complete API
specification. The home repository owns the architecture, glossary, ADRs, and
[first-slice acceptance matrix](first-slice-acceptance.md); implementation
details live in the separate Go repository.

## Read by task

- **Model a domain:** start with [the glossary](../GLOSSARY.md) and
  [framework boundaries](architecture/framework.md).
- **Design a state change:** read
  [transition execution](architecture/transition-execution.md), then its
  relevant [ADRs](adr/).
- **Operate workflows:** read
  [runtime lifecycle](architecture/runtime-lifecycle.md) and the
  [host usage guide](agents/fsm-runtime.md).
- **Change durable selection or recovery:** read
  [durable-work selection and integrity](architecture/durable-work-selection.md),
  [ADR 0014](adr/0014-indexed-durable-work-selection.md), and the applicable
  [runtime contract](fsm-runtime-implementation-contract.md).
- **Work on the fixture or Go implementation:** read the
  [task-manager domain](architecture/task-manager.md),
  [implementation boundary](architecture/implementation.md), and the
  [acceptance matrix](first-slice-acceptance.md).

## Product shape

RF-DSF is a domain-neutral framework for building stateful, long-running
systems. It is language-neutral in concept, with Go as the first
implementation language, and may be paired with a self-hosted runtime.
Reliability, security, auditability, operability, resilience, and disaster
recovery are design goals, not blanket guarantees. Distribution plans remain
undecided.

## Logical areas

### Framework

Optional modeling and persistence capabilities support application-owned
domain models. See [framework boundaries](architecture/framework.md).

### Infrastructure

The optional runtime manages workflow progress and workers; it does not own
application domain data. Its transition, lifecycle, and durable-selection
boundaries are described in [transition execution](architecture/transition-execution.md),
[runtime lifecycle](architecture/runtime-lifecycle.md), and
[durable-work selection](architecture/durable-work-selection.md).

### Test Suite

The task manager is a conformance domain, not the product's first industry
vertical. See [its domain model](architecture/task-manager.md) and the
[acceptance matrix](first-slice-acceptance.md).

## First implementation slice

The first Go slice is a single-node runtime with typed state machines,
host-injected persistence, recovery polling, leased hook execution, and the
task-manager fixture. Its acceptance gate passed; this is not a
production-readiness claim. See [implementation boundary](architecture/implementation.md)
and the [acceptance matrix](first-slice-acceptance.md).

## First implementation repository

The implementation lives in
[`reinaldoborges/rff-go`](https://github.com/reinaldoborges/rff-go). See
[repository boundaries and deferred scope](architecture/implementation.md).

## Home repo responsibilities and deferred decisions

This repository is the source of definitions, architecture decisions, and
GitHub implementation-planning issues. The
[implementation-agent contract](implementation-agent-contract.md) specifies
issue handoff and verification.
