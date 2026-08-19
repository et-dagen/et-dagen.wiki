# Adding an API endpoint

Endpoints document themselves: the reference at
[docs.etdagen.no](https://docs.etdagen.no) is generated from the handlers, so
whatever you write next to your handler is what the world reads. This page is
about writing that part well.

Follow [API conventions](API-conventions) for the shape of the endpoint itself —
path, method, status codes. This page only covers the documentation block.

## The block

Every handler starts with a `defineRouteMeta` call describing the operation:

```ts
defineRouteMeta({
  openAPI: {
    tags: ['Event'],
    summary: 'List events or fetch one',
    description:
      'Public. Without eventUID returns every event keyed by UID; with it ' +
      'returns a single-entry map.',
    security: [],
    parameters: [
      {
        name: 'eventUID',
        in: 'query',
        required: false,
        schema: { type: 'string' },
        description: 'Omit to list all events',
      },
    ],
  },
})
```

What each field is doing:

- **`tags`** groups the endpoint in the reference sidebar. Use the existing tag
  for the resource — `Event`, `Company`, `User`, `Job`, `Resume`, `Code`,
  `Image`, `Reference` — rather than inventing a new one for a single endpoint.
- **`summary`** is the one-line label in the sidebar. Write it as an action:
  *List events or fetch one*, not *Event endpoint*.
- **`description`** is the paragraph underneath. Say who may call it and what
  the response actually looks like. Start with the access rule — `Public.`,
  `Admin only.` — because that is the first thing a reader needs.
- **`security`** is `[]` for a public endpoint, and lists the schemes for an
  authenticated one. This is documentation, not enforcement: the handler's own
  check is what protects the endpoint.
- **`parameters`** describes query and path parameters, each with a
  `description` that says something the name does not already say.

## Marking an endpoint internal

Operations only an administrator ever calls are kept out of the published
reference. Add the `internal` tag alongside the resource tag:

```ts
tags: ['Code', 'internal'],
```

The docs build filters those operations out of the public spec. Contributors can
still generate the complete spec from the repository with
`DOCS_INTERNAL=true`.

Be clear about what the tag is: **it keeps an endpoint from being advertised, it
does not keep it secret.** The repository is public, the build flag is not a
credential, and the admin pages ship these URLs in the client bundle anyway.
What it buys is that the public reference does not hand out a schema-complete
index of the admin surface — nothing more. The authorisation check in your
handler is the only thing protecting the endpoint.

A test enforces the pairing in both directions: a handler tagged `internal` must
gate on admin, and a handler that gates on admin must either carry the tag or be
listed as deliberately published. If you add an admin-only route and do neither,
CI fails until you choose.

Tag it `internal` when **only** an administrator can call it — a non-admin gets
rejected outright. Leave it published when a non-admin also has a path through
and the admin branch merely widens what they may touch: users editing
themselves, coordinators acting for their own company.

## Before you open the pull request

- Read your own `description` as somebody who has never seen the handler.
- Check the changelog comment CI posts on the pull request — it lists exactly
  which operations you added, changed or removed. If it mentions an endpoint you
  did not mean to touch, you changed something you did not intend to.
- Preview the reference locally if you are unsure how it renders; the build
  script runs identically by hand and in CI.
