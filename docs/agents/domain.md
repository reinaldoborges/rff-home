# Domain Docs

How engineering skills should consume this repo's domain documentation.

## Before domain work, read these

- Always read the root `GLOSSARY.md` and the relevant ADRs in `docs/adr/`.
- For product or domain-model work, use the topic pages linked from
  `docs/architecture.md`; load only the pages that match the area.
- For host workflow, transition, retry, or runtime work, read
  `docs/agents/fsm-runtime.md` and its linked references.

If these files do not exist, proceed silently. The domain-modeling skill creates them lazily when terms or decisions are resolved.

## File structure

This is a single-context design repository. Go implementation code lives in
`reinaldoborges/rff-go`.

```text
/
├── GLOSSARY.md
└── docs/
    ├── architecture.md
    ├── architecture/
    ├── agents/
    ├── contracts/
    └── adr/
```

## Use the glossary's vocabulary

When naming a domain concept in an issue, refactor proposal, or test, use the term defined in `GLOSSARY.md`. If a needed concept is absent, note the gap for domain modeling.

## Flag ADR conflicts

If output contradicts an existing ADR, surface it explicitly rather than silently overriding.

## Implementation revisions

The Go implementation lives in `reinaldoborges/rff-go`, not this repository.
Before tracing it, resolve the revision requested by the task and compare it
with the checkout's `git rev-parse HEAD` and `git status --short --branch`.
For the default branch, `gh api repos/reinaldoborges/rff-go/commits/master --jq .sha`
resolves the remote revision; use the requested branch or commit instead when
one is specified.

Record the dirty state, including relevant uncommitted changes. Pass it, the
resolved commit, and checkout path to delegated explorers, and require them to
confirm the checkout before reporting. If it does not match, use a matching
isolated worktree or report the mismatch; do not silently review a different
revision or alter an existing checkout.
