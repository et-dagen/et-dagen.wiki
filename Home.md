# E&T-dagen developer wiki

[etdagen.no](https://etdagen.no) is the website for **E&T-dagen**, the career
fair run by students at the Department of Electronic Systems (MTELSYS) at NTNU
in Trondheim. It is where companies present themselves, where events are
published and where students sign up for them.

This wiki is for people who work on that site — new members finding their feet,
and returning ones checking why something is built the way it is.

> **It is public.** Anyone can read this, including people applying to the fair.
> Write accordingly, and see the [Wiki style guide](Wiki-style-guide) before
> adding a page.

## Start here

1. **[Your first contribution](Your-first-contribution)** — from picking an
   issue to getting a pull request merged.
2. **[Local development troubleshooting](Local-development-troubleshooting)** —
   when the setup in the README does not go to plan.
3. **[Glossary](Glossary)** — the vocabulary the codebase assumes you have.

## Concepts

- **[Access control](Access-control)** — permissions, roles and entitlements.
- **[Domain-driven design](Domain-driven-design)** — how the server is organised.
- **[API conventions](API-conventions)** — the rules v2 endpoints are built to.

## The project

- **[How the team works](How-the-team-works)**
- **[Roadmap](Roadmap)**
- **[API v2 decisions](API-v2-decisions)**
- **[Known issues](Known-issues)**

## Where the rest of the documentation is

This wiki is deliberately not the whole story. Three sources, three jobs:

| Question | Where |
| --- | --- |
| How do I install, run, test and ship it? | the repository [README](https://github.com/et-dagen/et-dagen#readme) |
| What endpoints exist, and what do they take? | [docs.etdagen.no](https://docs.etdagen.no) |
| What shape is this type or utility? | [docs.etdagen.no/code](https://docs.etdagen.no/code) |
| Why is it like this, and what is next? | here |

The reference documentation is generated from the source on every merge, so it
cannot drift. This wiki is written by hand, so it can — which is why it stays
out of the reference business entirely. See
[Where documentation lives](Where-documentation-lives) for the full rule.
