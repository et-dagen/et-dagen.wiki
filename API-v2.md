# API Migration: v1 → v2

**Status:** in progress · **Audience:** anyone contributing to the v2 API

> **New to web development?** Sections marked **Background** explain the underlying
> concepts from scratch. If you already know REST and access control, skip them —
> the rules and examples stand on their own.

Examples below use placeholder endpoint and permission names. Replace them with the
real ones as the v2 surface is settled.

---

## 1. Why we are rewriting

The v2 API is not a fresh set of features. It is a restructuring of what already
exists, driven by two problems in v1.

### 1.1 Code organisation

Parts of the source are being rewritten to follow **domain-driven design (DDD)**.

> **Background — what DDD means in practice**
>
> Code is grouped around the concepts the product is actually about — users,
> companies, events, résumés — rather than around technical layers (all controllers
> in one folder, all database queries in another). Each domain owns its own rules,
> and other domains talk to it through a defined interface instead of reaching into
> its tables directly.
>
> The practical benefit: when you change how events work, you change the event
> domain, and you can reason about what you broke without reading the whole codebase.

### 1.2 Access control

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

## 2. Permissions, roles, and entitlements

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

## 3. What a REST API is

> **Background — the short version**
>
> A REST API exposes the application's data as **resources** — events, companies,
> users — each reachable at its own URL. You act on a resource by sending an HTTP
> request to that URL, and the **method** says what you want to do:
>
> | Method | Means |
> | --- | --- |
> | `GET` | read it |
> | `POST` | create a new one |
> | `PATCH` | change part of it |
> | `PUT` | replace it entirely |
> | `DELETE` | remove it |
>
> The two ideas worth internalising:
>
> 1. **URLs name things, methods do things.** The URL is a noun and the method is the
>    verb, so `/events` plus `DELETE` is a deletion — there is never a `/deleteEvent`
>    URL. Once you know the noun, you already know all five operations on it.
> 2. **Every request stands alone.** The server keeps no memory of your last request,
>    so each one carries everything needed to handle it, including who you are.
>
> Data goes back and forth as JSON, and the response carries a **status code** saying
> how it went (see §4.5).

REST is a set of conventions, not a specification you can violate and get an error
from. Following them consistently is what makes an API predictable: a developer who
has used one of our endpoints should be able to guess the shape of the others.

---

## 4. Routes

### 4.1 Anatomy of a route

```
PATCH  /api/v2/events/17?include=organizer
  │      │   │    │    │  └── query string: shapes the response
  │      │   │    │    └───── path parameter: which event
  │      │   │    └────────── collection
  │      │   └─────────────── version
  │      └─────────────────── base path
  └────────────────────────── method
```

### 4.2 Naming rules

- **Collections are plural nouns.** `/events`, `/companies`, `/users`.
- **No verbs in paths.** `POST /events`, never `POST /createEvent`. The method is the
  verb.
- **kebab-case for multi-word segments**: `/job-listings`, not `/jobListings`.
- **camelCase for query parameters and JSON fields**, matching the TypeScript side.
- **Path parameters are documented as `{eventId}`**, named after what they identify.

### 4.3 Nesting

Sub-collections nest under their owner when the relationship is genuine ownership and
the child does not make sense on its own:

```
GET /api/v2/events/17/registrations     # registrations belong to event 17
GET /api/v2/companies/42/entitlements   # entitlements belong to company 42
```

When the child is a first-class resource and you only want to narrow the list, filter
instead:

```
GET /api/v2/events?companyId=42         # not /companies/42/events
```

Do not nest more than two levels. `/companies/42/events/17/registrations/3` should be
`/registrations/3` — once you have an identifier, you do not need the ancestry.

### 4.4 Route map

Illustrative, not final. Extend as endpoints are ported.

| Route | Methods | Notes |
| --- | --- | --- |
| `/api/v2/me` | `GET` | the authenticated user, with resolved permissions |
| `/api/v2/users` | `GET` | admin-only listing |
| `/api/v2/users/{userId}` | `GET` `PATCH` `DELETE` | |
| `/api/v2/users/{userId}/permissions` | `GET` `PATCH` | grants and revocations |
| `/api/v2/companies` | `GET` `POST` | |
| `/api/v2/companies/{companyId}` | `GET` `PATCH` | |
| `/api/v2/companies/{companyId}/entitlements` | `GET` `PATCH` | |
| `/api/v2/events` | `GET` `POST` | |
| `/api/v2/events/{eventId}` | `GET` `PATCH` `DELETE` | |
| `/api/v2/events/{eventId}/registrations` | `GET` `POST` | |

### 4.5 Status codes

The response code is part of the contract. Use the narrow set:

| Code | When |
| --- | --- |
| `200 OK` | successful read or update, body returned |
| `201 Created` | successful `POST`, with a `Location` header pointing at the new resource |
| `204 No Content` | successful `DELETE`, or an update with nothing to return |
| `400 Bad Request` | malformed request — unparseable body, bad parameter type |
| `401 Unauthorized` | **not authenticated.** We do not know who you are |
| `403 Forbidden` | **authenticated but not allowed.** Missing permission or entitlement |
| `404 Not Found` | no such resource |
| `409 Conflict` | the request clashes with current state (duplicate, already registered) |
| `422 Unprocessable Entity` | well-formed but semantically invalid — validation failures |

The `401` / `403` split maps directly onto §2: `401` means authentication failed,
`403` means the permission or entitlement check did.

> Returning `404` instead of `403` to hide a resource's existence is a legitimate
> choice, but it must be deliberate and consistent. Decide per domain, not per endpoint.

---

## 5. Query parameters vs. the request body

v1 is inconsistent about where a request carries its data — some endpoints accept the
same information as a query parameter in one place and in the body in another. v2
standardises this.

> **Background — the parts of a request**
>
> ```
> GET /api/v2/events?status=published
> └┬┘ └─── path ───┘└───── query ────┘
>
> POST /api/v2/events
> { "title": "Career Day", "startsAt": "2026-09-01T09:00:00Z" }
> └─────────────────────── body ──────────────────────────────┘
> ```
>
> - **Query string** — the `?key=value&key=value` part. Visible in the URL, written to
>   server logs and browser history, and easy to bookmark or share.
> - **Body** — the payload. Not part of the URL, can be arbitrarily large and nested.
>
> Because query strings end up in logs, they are the wrong place for anything sensitive.

### 5.1 The rule

Three places, three jobs:

- **The path identifies the resource.** Identifiers are path segments, never query
  parameters.
- **The query string shapes a collection response**: filtering, sorting, pagination,
  field selection. It never identifies a single resource and never carries data to be
  stored.
- **The body carries the data being written**, and only on `POST`, `PUT`, and `PATCH`.

| Method | Addresses | Body | Purpose |
| --- | --- | --- | --- |
| `GET` | collection or single | no | read |
| `POST` | collection | yes | create a new member of it |
| `PUT` | single | yes | replace it entirely |
| `PATCH` | single | yes | change some of its fields |
| `DELETE` | single | no | remove it |

A `PATCH` addresses *which* record via the path and carries *what* changes in the body.
The two never overlap: the body must not select a target, and should not restate the
identifier already in the path.

> `GET` and `DELETE` must not require a body. Some HTTP clients, proxies, and caches
> silently drop bodies on these methods, so an endpoint depending on one will fail in
> ways that are hard to reproduce.

### 5.2 Prefer `PATCH` over `PUT`

`PUT` replaces the whole resource, which means the client must send every field —
including ones it does not care about and may not have. In practice this causes lost
updates when two clients hold different snapshots.

**Default to `PATCH`** with a partial object: send only the fields that change, and
omitted fields are left alone. Reserve `PUT` for the rare case where the client
genuinely holds the complete resource and replacement is the intent.

An explicit `null` clears a field; an absent key means "leave it". Document this per
endpoint, because the distinction is invisible in most client code.

### 5.3 Query parameter vocabulary

Use the same names everywhere. One filter per field, flat — not `filter[status]`.

| Parameter | Purpose | Example |
| --- | --- | --- |
| *field name* | filter by that field | `?status=published&companyId=42` |
| `sort` | ordering; `-` prefix means descending | `?sort=-startsAt` |
| `limit` | page size | `?limit=20` |
| `cursor` | opaque pointer to the next page | `?cursor=ZXZlbnQ6MTc` |
| `include` | expand related resources inline | `?include=organizer` |
| `fields` | return only these fields | `?fields=id,title,startsAt` |

Conventions within that:

- **Multi-value filters are comma-separated**: `?status=published,draft`. Do not repeat
  the key.
- **Ranges use `From` / `To` suffixes**: `?startsAtFrom=2026-09-01&startsAtTo=2026-09-30`.
- **Booleans are `true` / `false`**, never `1` / `0` or a bare present key.
- **Timestamps are ISO 8601 in UTC**, in both query parameters and bodies.

**Pagination is cursor-based by default.** Offset pagination (`?offset=40`) skips and
duplicates rows when the underlying data changes between pages, and gets slow on large
tables. Offset is acceptable for small, stable collections; cursor is the default for
anything user-generated and growing.

### 5.4 The escape hatch: `POST` for search

Some reads cannot use a query string — the filter set is large enough to hit URL length
limits, deeply structured, or contains personal data that must not be logged (searching
résumés by name or email, for example).

For those, `POST` to a search sub-resource with the criteria in the body:

```http
POST /api/v2/resumes/search

{ "skills": ["rust", "typescript"], "graduationYear": 2027 }
```

This is a deliberate, documented exception. It is not a licence to move ordinary
filters into bodies — if it fits in a query string safely, it belongs there.

### 5.5 Examples

```http
GET /api/v2/events?companyId=42&status=published&sort=-startsAt&limit=20
```
Collection, narrowed and ordered. No body.

```http
GET /api/v2/events/17?include=organizer
```
One resource by path; the query string only shapes the response.

```http
POST /api/v2/events

{ "title": "Career Day", "startsAt": "2026-09-01T09:00:00Z", "companyId": 42 }
```
→ `201 Created`, `Location: /api/v2/events/18`

```http
PATCH /api/v2/events/17

{ "title": "Career Day 2026", "cancelledAt": null }
```
Path selects the target, body carries the change. `cancelledAt` is explicitly cleared;
every unmentioned field is untouched.

```http
DELETE /api/v2/events/17
```
→ `204 No Content`

---

## 6. Open questions

Not settled — resolve before the conventions are treated as final.

1. **Bulk operations.** `DELETE /events/17` removes one record. Decide whether bulk
   removal happens through repeated calls, a filtered `DELETE /events?status=draft`, or
   a dedicated endpoint. Same question for bulk updates.
2. **Actions that are not CRUD.** Some operations do not map onto a method and a noun
   (publishing an event, sending an invitation, accepting one). The usual REST answer
   is to model the action as a sub-resource — `POST /events/17/publication` — but the
   codebase should agree on one pattern rather than inventing it per endpoint.
3. **Error body shape.** Status codes say what went wrong at the protocol level;
   clients also need a machine-readable error code and a human-readable message. Agree
   on one envelope (RFC 9457 `application/problem+json` is the current standard) before
   the first endpoints ship.
4. **`404` vs. `403` for hidden resources.** See §4.5 — decide per domain.
