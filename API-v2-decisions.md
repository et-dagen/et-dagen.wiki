# API v2 decisions

A running log of the decisions behind the v2 API — what is settled, and what is
still open. Anything settled here should end up reflected in
[API conventions](API-conventions); this page keeps the reasoning and the date,
so nobody has to re-litigate a question from scratch.

When you resolve one, move it to **Settled** with a one-line rationale and the
date. Do not delete it.

---

## Open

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
4. **`404` vs. `403` for hidden resources.** See [Status codes](API-conventions#24-status-codes) — decide per domain.

---

## Settled

### Admin-only endpoints are left out of the public reference

*2026-08-19.* The generated reference at
[docs.etdagen.no](https://docs.etdagen.no) is public, and a machine-readable
index of every administrative route is a convenience nobody needs handed to
them. Eight operations are tagged `internal` in `defineRouteMeta` and filtered
out of the published spec.

**This is a "do not advertise" measure, not a security boundary.** Be clear
about what it does and does not do, because it is easy to mistake for
protection:

- The repository is public. Anyone can read the handlers, and anyone can build
  the complete spec themselves — the docs build takes `DOCS_INTERNAL=true` and
  the flag is a build switch, not a credential.
- The admin pages ship the same URLs in the client bundle. Open the network tab
  on the admin section of the live site and the endpoints are right there.
- What it actually buys: `docs.etdagen.no` no longer hands scanners, scrapers
  and idle browsers a schema-complete listing of the admin surface. Casual
  discovery gets harder. Determined discovery is unchanged.

The only thing protecting an administrative endpoint is the authorisation check
inside its handler. To keep that true rather than assumed, a test asserts the
tag and the check agree in both directions: anything tagged `internal` must gate
on admin, and any handler that gates on admin must either carry the tag or be
listed as deliberately published — so a new admin-only route fails CI until
somebody decides which it is.

Tagged today: the three `/api/v1/code` operations, `POST /api/v1/image`,
`GET /api/v1/event/attendants`, `PATCH /api/v1/event/attended`, and `POST` and
`DELETE /api/v1/company`. Routes where a non-admin also has a path through —
users editing themselves, coordinators acting for their own company — stay
published, because they are not administrative endpoints.
