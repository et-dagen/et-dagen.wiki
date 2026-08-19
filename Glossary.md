# Glossary

The vocabulary the codebase assumes you already have. Half of onboarding is
words, not code.

**E&T-dagen** — Electronics & Technology day; the career fair this site exists
for. Sometimes written *E&T-dagene* in the plural when it runs over several days.

**MTELSYS** — the Electronics Systems Design programme at the Department of Electronic Systems at NTNU, where the student
committee behind the fair sits.

**Company** — an organisation taking part in the fair. Companies have events,
job listings and, under v2, entitlements.

**Coordinator** — a *person* acting on behalf of a company. Replaces the v1
term "company user". The company is a separate entity; a coordinator is someone
with the right to act for it. See [Access control](Access-control).

**Registration code** — a one-time string handed to a company so its
coordinators can register themselves against the right company at sign-up.

**Permission** — a user-level statement that someone may perform an action on a
resource, such as `event:update`. Permissions are what the API checks.

**Role** — a named bundle of permissions, used to grant them in bulk. Under v2 a
role is a convenience for granting, never the thing consulted at request time.

**Entitlement** — a company-level capability, such as being able to read
applicant résumés. Held by the company, not by any individual coordinator.

**Programme** (*studieprogram*) — a degree programme a student is enrolled in,
used to target events and filter applicants.

**Event** — anything on the fair's programme that students can register for.

**Wide event** — an internal logging concept, unrelated to the fair's events: a
single structured log record carrying everything known about one request. If you
see `addEventContext` or `setResourceContext` in a handler, that is what it
feeds.

**v1 / v2** — the two API generations. v1 is the current live surface under
`/api/v1/`; v2 is the in-progress rewrite. See
[API conventions](API-conventions).
