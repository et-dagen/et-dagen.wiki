# Where documentation lives

Four places, four jobs. Putting something in the wrong one is how documentation
starts lying to people.

| Reader's question | Source of truth | Why there |
| --- | --- | --- |
| How do I install, run, test, ship it? | [README](https://github.com/et-dagen/et-dagen#readme) | versioned with the code it describes |
| What endpoints exist, with which parameters and status codes? | [docs.etdagen.no](https://docs.etdagen.no) | generated from `defineRouteMeta` in the handlers |
| What shape is this type or utility? | [docs.etdagen.no/code](https://docs.etdagen.no/code) | generated from the source by TypeDoc |
| What changed in the API? | the changelog comment on the pull request | diffed against the target branch by CI |
| Why is it built this way? How do I learn it? What is next? | this wiki | no generator can produce it |

## The rule

> **If a code change can make a sentence false, that sentence does not belong in
> the wiki.**

Endpoint paths, parameter names, field types, response shapes — all of those
change when someone edits a handler, and nothing in CI would notice the wiki
going stale. They belong in the generated reference.

Concepts, conventions, tutorials, reasoning and plans do not break when a
handler changes. They belong here.

## Two documentation sites

- **[docs.etdagen.no](https://docs.etdagen.no)** — the stable reference, built
  from `prod`. This is what is deployed.
- **docs.etdagen.no/next** — built from `dev`. What is merged but not yet
  released.

Neither is served from etdagen.no itself: the production image does not carry
the reference, so ordinary visitors never wander into it.

Endpoints that only an administrator calls are tagged `internal` and left out of
the published reference, so the public docs do not advertise the admin surface.
Contributors generate the complete spec from the repository. It is worth being
precise about this: the repository is public and the endpoints are reachable
regardless, so the tag withholds a listing — it protects nothing. See
[API v2 decisions](API-v2-decisions) for the full reasoning.
