# Roadmap

Where the project is heading, at feature level. Detail lives in the issues; this
page exists so somebody can see the shape of the work without reading a hundred
of them.

Keep it current or delete it — a roadmap describing last year's plans is worse
than none.

## In progress

**API v2.** A restructuring of the existing API rather than a new feature set,
driven by two problems in v1: code organised by technical layer instead of by
domain, and a single role string doing all access-control work. See
[API conventions](API-conventions), [Domain-driven design](Domain-driven-design)
and [Access control](Access-control). Open questions are tracked in
[API v2 decisions](API-v2-decisions).

**Attribute-based access control.** Replacing the v1 role check with
permissions on users and entitlements on companies. This is the piece that
unblocks anything company-specific — most obviously, granting a company access to
applicant résumés without granting it everything else.

**Generated documentation.** The API and source reference are generated from the
code and published to [docs.etdagen.no](https://docs.etdagen.no), with an
endpoint changelog on every pull request. This is what let the wiki stop carrying
reference material.

## Next

*To fill in:* what the group has agreed to take on after the above.

## Considered, not committed

*To fill in:* ideas worth keeping visible so they are not proposed from scratch
every year — with a line on why each is not being done yet.

## Done

*To fill in as things land.* Keep a short entry per release with the date, so
next year's group can see how the site got to where it is.
