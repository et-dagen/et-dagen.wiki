# Local development troubleshooting

Symptom first, then cause. If your problem is not here and you work it out, add
it — that is what this page is for.

## `bun: command not found`, or the install behaves strangely

The project pins bun in the `packageManager` field of `package.json` and Node in
`.nvmrc`. Version drift between members is a real source of "works on my
machine": check both against the README before debugging anything else.

## The app starts but everything that touches data fails

The `.env` files are not in the repository. Copy `.env.example` to both `.env`
and `.env.development`, then get the real values from the project manager. The
example file shows you which variables exist, never what they contain.

## Firebase errors on boot, before any request

The Firebase admin credentials are read at import time, not at first use — so a
missing or malformed key file fails immediately at startup rather than on the
first query. Check that the key file the environment points at actually exists
and is intact.

## Port 3000 is already in use

Something else is running, often a dev server you forgot in another terminal.
Stop it, or start this one on a different port.

## A commit is rejected before it is written

Two hooks run locally. One formats and lints staged files, the other checks the
commit message against Conventional Commits. A rejected message is the second
one: fix the message, do not bypass the hook.

## CI fails on something that passed locally

Run all four checks the way CI runs them, not just the one you were thinking
about. `lintfix` fixes most formatting and lint failures in place.

The type check is split in two, and only one half blocks merges — the Vue side
runs as a ratchet against a recorded baseline, so a failure there means your
change *added* type errors. See the README's *Type checking* section.

## Still stuck

Ask in the team channel with: what you ran, what you expected, what happened,
and the actual error text. Do not paste `.env` contents or key files anywhere —
not in chat, not in an issue, not here.
