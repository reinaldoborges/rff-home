# Task-manager conformance domain

The task manager is a small conformance domain, not RF-DSF's first industry
vertical. It exercises membership lifecycles, authorization, domain
invariants, and workflow recovery without implying a product-specific model.

## Groups, memberships, and tasks

- Users may belong to multiple groups. Membership and permissions are scoped
  to one group; access in one group grants no access to another.
- A group has exactly one owner, who is also a member. The owner cannot leave
  or be removed before transfer or group closure.
- Membership is a lifecycle record with `Invited`, `Active`, `Declined`,
  `Expired`, `Revoked`, or `Removed` outcomes. An invitation grants no access.
  Pending invitation outcomes are terminal; removing an Active Membership
  produces `Removed`, ends access atomically, and retains the record and
  historical task references.
- At most one `Invited` or `Active` membership exists per group/user.
  Re-inviting after a terminal outcome creates a new record; terminal records
  remain immutable history.
- Invitations expire at their persisted deadline, not timer delivery time.
  Acceptance is valid only before that deadline. Competing terminal decisions
  serialize; an identical keyed replay returns its prior outcome.
- An owner may remove an Active member only after their assigned tasks are
  unassigned or reassigned. The business audit records the actor and time.
- Tasks belong to one group and may be unassigned or assigned to a current
  group member. Any current member may create, update, assign, complete, or
  cancel tasks. Tasks progress from open to in progress to done, or may be
  cancelled before completion.
- Closing a group revokes pending invitations with a group-closed reason,
  blocks further membership and task changes, and retains records. A closed
  group grants no access.

## Ownership transfer

The current owner may transfer ownership to another Active member of the same
open group without recipient acceptance. Self-transfer is invalid. The former
owner remains an Active ordinary member; memberships and task assignments do
not change.

The authoritative domain transaction rechecks the group and memberships,
switches ownership, and persists the actor, former owner, new owner, time, and
idempotency outcome atomically. It serializes against transfer, removal, and
closure. The authenticated original actor may replay an identical request by
actor-and-group-scoped key after losing access; changed parameters conflict.
Already accepted owner work is not deauthorized by transfer, but its commit
must recheck current domain invariants.

The fixture uses seeded opaque user identities, not a login or account system.
It tests both allowed and denied actions; crypto is tested separately rather
than added artificially to this domain. Full observable scenarios are in the
[first-slice acceptance matrix](../first-slice-acceptance.md#domain-behavior).
