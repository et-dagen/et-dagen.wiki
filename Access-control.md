# Access control

How the site decides whether you may do something. This is the concept most
worth understanding before you touch anything on the server, and the one the
generated reference cannot teach you — it can tell you that an endpoint needs
`event:update`, not why permissions exist in the first place.

---

## Where we are coming from

v1 stores a single **role** string on each user — `user`, `company`, or `admin` — and
derives every permission decision from it. This has two limitations:

- **No granularity.** A role is all-or-nothing. There is no way to grant one company
  user the ability to edit event details without also granting everything else that
  role implies, and no way to take a single capability away from one user.
- **No company-level dimension.** Many capabilities logically belong to the *company*,
  not to the individual employee using the account. A role string on a user cannot
  express "this company has purchased access to résumés."

v2 replaces the role-based check with an approach closer to **attribute-based access
control (ABAC)**: decisions are made from attributes of the user, the resource being
accessed, and the company context — not from a role name alone.

> **Background — RBAC vs. ABAC**
>
> *Role-based access control (RBAC)* asks: **who is this user?** The answer is a role,
> and the role determines what is allowed.
>
> *Attribute-based access control (ABAC)* asks: **may this specific user perform this
> specific action on this specific resource, right now?** The answer is computed from
> facts (attributes) about all three. This is more code up front, but it scales: new
> capabilities become new attributes rather than new roles.

---

## Permissions, roles, and entitlements

Three concepts carry the new model. They are easy to confuse, so the distinctions
matter.

### Permission (user-level)

A **permission** states that a user may perform an action on a resource — for example
`event:update`, `resume:read`, `company:update`. Permissions are what the API actually
checks when a request comes in. Nothing else is.

### Role (a preset, not an identity)

A **role** is a named bundle of permissions used to assign them in bulk. Roles are
repurposed in v2: they are a convenience for *granting* permissions, not the thing
consulted at request time.

Because the check happens against permissions, an individual permission can be revoked
from a single user while they keep the role — something v1 could not express.

> **Naming change:** the `company` role is renamed **`coordinator`**. A coordinator is
> a *person* who acts on behalf of a company. The company itself is a separate entity
> and is where entitlements live. Do not use "company user" to mean the role.

### Entitlement (company-level)

An **entitlement** is held by a *company* and determines what that company's
coordinators are able to do. Entitlements are roughly the company-side counterpart to
roles, and typically map to what a company has been granted or has purchased.

Examples of what an entitlement can unlock:

- reading applicant résumés
- modifying the company's own information
- correcting details on events the company owns

### How the three combine

At request time the API asks two questions:

1. Does this **user** hold the required permission?
2. Where the capability is company-scoped, does their **company** hold the backing
   entitlement?

Both must pass. A coordinator with `resume:read` at a company without the résumé
entitlement is denied — and so is a coordinator at an entitled company who has had
`resume:read` individually revoked.

Note that resource ownership is part of the decision: "correct event details" means
*their own* company's events, not any event.

---

## Why this is written down here

Access control is a decision model, not a list of endpoints. The rules on this
page hold whether an endpoint exists yet or not, which is exactly why they live
in the wiki while the endpoint list lives in the
[generated reference](https://docs.etdagen.no).

See also: [API conventions](API-conventions) for how the model shows up in
status codes, and [API v2 decisions](API-v2-decisions) for what is still open.
