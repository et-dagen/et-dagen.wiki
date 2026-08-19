# Domain-driven design

Parts of the server are being restructured around **domains** — the concepts the
product is actually about — instead of around technical layers. This page
explains what that means and why the project is moving that way.

---

## What DDD means in practice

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

---

## What this looks like here

The domains this project has are the ones you would name without looking at the
code: **users**, **companies**, **events**, **jobs**, **résumés**. The migration
is ongoing and incremental — v1 code is still organised by technical layer, and
each v2 endpoint that lands moves one more slice across.

Two rules apply while both shapes coexist:

- New code goes in the domain shape. Do not add to the v1 layout because the
  surrounding files are still in it.
- A domain owns its own rules. If you find yourself reaching into another
  domain's tables to answer a question, that question belongs to the other
  domain — give it a function there and call it.

See also: [Access control](Access-control), [API conventions](API-conventions).
