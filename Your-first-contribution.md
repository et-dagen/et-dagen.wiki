# Your first contribution

A walkthrough of one full round trip: issue → branch → pull request → merged.
The exact commands live in the
[README](https://github.com/et-dagen/et-dagen#readme) — this page is the shape
of the process around them.

## 1. Get set up once

Follow the README's *Getting started*. You need the environment variables and
the Firebase admin credentials, which are not in the repository — ask the
project manager for them. If something goes wrong, see
[Local development troubleshooting](Local-development-troubleshooting).

## 2. Pick an issue

Take one from the project board that nobody is assigned to. If you are new, look
for something small and self-contained; the point of the first one is to get
through the whole process, not to do the hardest thing available.

Assign yourself, and move it to **In progress** so nobody duplicates your work.

## 3. Branch off `dev`

Use **Create a branch** on the issue page, which links branch to issue
automatically and gets the naming right. Everything branches off `dev` — never
off `prod`.

## 4. Work in small commits

Commit messages must follow
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/), and this
is enforced: a git hook rejects a message that does not parse. Another hook
formats and lints what you staged, so a commit may take a second longer than you
expect.

Run the checks yourself before pushing — the same four run in CI, and finding
out locally is faster than finding out in a pull request.

## 5. Open a pull request

The pull request title becomes the commit subject on `dev`, because feature
branches are squash-merged. So the title needs to be conventional too.

Describe *what changed and why*. A reviewer who was not in your head needs the
why more than the what — the diff already shows the what.

Assign a reviewer and move the issue to **In review**.

## 6. Get it green and get it reviewed

`lint`, `typecheck`, `test` and `build` all have to pass, and the branch needs an
approving review before it can go in. Reviews are about the code, not the person
who wrote it — in both directions.

If you touched the API, CI posts a comment listing exactly which endpoints your
change added, changed or removed. Read it: it is the fastest way to notice you
broke something you did not mean to touch.

## 7. Merged

Squash-merge into `dev`, close the issue, delete the branch. Releasing to
production is a separate step: a manager approves the **Promote to production**
workflow, which moves `prod` to a commit on `dev` that CI has already tested.
The steps are in the README, under Deployment.
