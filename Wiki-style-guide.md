# Wiki style guide

## What belongs here

Concepts, conventions, tutorials, reasoning, plans, organisational context. The
test: **if a code change can make a sentence false, it does not belong in the
wiki.** See [Where documentation lives](Where-documentation-lives) for where it
goes instead.

Specifically, do not add to this wiki:

- endpoint listings, parameters, request or response shapes — generated at
  [docs.etdagen.no](https://docs.etdagen.no)
- type and interface definitions — generated at
  [docs.etdagen.no/code](https://docs.etdagen.no/code)
- installation, run, test or deploy commands — those live in the
  [README](https://github.com/et-dagen/et-dagen#readme)

The wiki lost three pages to exactly this in 2026: two hand-written reference
pages the generators replaced, and a home page that had drifted so far from the
README that the two contradicted each other on the package manager, the Node
version and the branch names.

## This wiki is public

Anyone can read it, including people applying to the fair, companies deciding
whether to take part, and people probing the site.

| Fine to publish | Never |
| --- | --- |
| Concepts, conventions, architecture reasoning | Environment variable *values*, or an inventory of secrets beyond what `.env.example` already shows |
| Tutorials using placeholder values | Firebase project identifiers, service-account details, hosting control-panel links |
| Roadmap at feature level | Names, emails or phone numbers of committee members — use team handles |
| Team handles and role descriptions | Reproduction steps for a security bug — those go in a private advisory, never in a public issue or page |
| How access control works in principle | Detail on how registration codes are generated or validated that would help somebody forge one |
| That résumés are handled, and under what policy | Anything further about résumé handling — that is students' personal data |

If you are unsure whether something crosses a line, ask before publishing. A
wiki edit is live the moment it is pushed; there is no review step to catch it.

## Writing

- English throughout, even though the site ships in Norwegian. The code, the
  README and the commit history are in English, and a half-translated wiki drifts
  twice as fast as an untranslated one.
- Write for somebody who joined last week. Expand an abbreviation the first time
  it appears, and link the [Glossary](Glossary) rather than re-explaining terms.
- Say why, not just what. The what is usually visible in the code; the why is the
  thing that was in somebody's head and is now gone.
- Link generously between pages, and out to the README and the reference. A page
  nobody can reach from [Home](Home) or the sidebar effectively does not exist.
- Prefer editing an existing page to adding a new one. Five good pages beat
  twenty stubs — that is how the old wiki ended up with an empty section titled
  *Architecture / Routing / Data Fetching / Components*.

## Adding a page

1. Name the file in `Title-Case-With-Hyphens.md`; the wiki turns hyphens into
   spaces.
2. Add it to `_Sidebar.md`, in the section it belongs to.
3. Link it from wherever a reader would look for it.
4. Write something real. If you only have a heading, put the note in an issue
   instead and write the page when you have the content.
