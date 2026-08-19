# Known issues

Bugs that people actually run into, with a workaround where one exists. This is
**not** a mirror of the issue tracker — if there is no workaround and nobody is
hitting it, it belongs in an issue and nowhere else.

> **Never describe a security issue here.** This wiki is public. Report those
> privately through a security advisory on the repository, not in an issue and
> not on this page.

| Issue | Who hits it | Workaround | Tracking |
| --- | --- | --- | --- |
| *to fill in* | | | |

## How to add one

Add a row when a bug is confirmed, reproducible and reachable by a visitor, a
company or a contributor. Include the issue link so the fix closes the loop, and
delete the row when it ships.

Describe the symptom in the terms the person seeing it would use, not in terms of
the code. Somebody looking for this page has just been surprised by something —
they do not yet know which component is at fault.

## Contributor-facing gotchas

These are not bugs in the site, but they surprise people working on it:

- The Vue type check carries pre-existing errors from before typechecking was
  introduced. CI runs it as a ratchet against a recorded baseline rather than a
  pass/fail gate, so it fails only if a change *adds* errors. Fix some and lower
  the baseline.

Setup problems belong in
[Local development troubleshooting](Local-development-troubleshooting) instead.
