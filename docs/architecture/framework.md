# Framework

RF-DSF is a domain-neutral framework for application and platform engineers
building stateful, long-running systems. The framework is language-neutral in
concept; Go is its first implementation language. Coding agents are first-class
users of its documentation and examples.

Reliability, security, auditability, operability, resilience, and disaster
recovery are design goals, not blanket guarantees. Both repositories use Apache
License 2.0; distribution plans remain undecided.

## Modeling capabilities

- Offer composable patterns for types, invariants, validation, and transitions
  without requiring a particular DDD layering, ORM, or base class.
- Let applications own domain data and persistence choices. Persistence ports
  are optional; there is no mandatory ORM or universal data model.
- Define deterministic domain state machines using typed states, events,
  guards, and transitions. Execution statuses such as retrying or notifying
  are not domain states. Nested business statecharts are deferred.

## Security capabilities

Security groups distinct capabilities:

- **Authentication** may consume cryptography and key-management ports.
- **Authorization** determines whether a principal may act. Applications own
  end-user accounts, identity sources, and domain permissions.
- **Cryptography** protects information or verifies integrity and origin.
- **Key management** governs custody and key lifecycle, separately from
  cryptographic operations.
- **Workload identity** represents runtime workers and software components;
  it is separate from end-user identity.

Define capability boundaries and safe cryptographic integration principles
before adding concrete crypto APIs, key-management adapters, production
identity providers, MFA, or SPIFFE integrations. Those await validated use
cases.
