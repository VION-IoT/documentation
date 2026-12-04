# Review checks

- CHK-01 — Verbosity: every paragraph is something the reader needs in order to act; an explanation of internals, design rationale, degraded-case behaviour or marketing, a caveat that runs past one sentence, or a member, option, limit or advanced case most readers never use.
- CHK-02 — A new topic is not a new page: a feature gets a section on the page that owns its topic, and adjacent pages link rather than repeat; a page that exists only because the feature is new, or the same content in two places.
- CHK-03 — Claims verified against source: every CLI flag, attribute, type name, default and lifecycle hook checked against `../dale-sdk` (CLI, SDK, compiled `examples/`), `../dale`, `../vion-cli`, `../cloud-api` or `../mesh`; a plausible flag or command that does not exist, a renamed or removed API still described, or a code example that does not compile against the current SDK.
- CHK-04 — Internal references never ship: no spec slug, Jira key, actor internal or messaging plumbing reaches a page; a paragraph that describes an internal mechanism without naming it, which the gate's literal patterns cannot see.
- CHK-05 — No UI rendering detail: the SDK pages describe what the author declares; how the dashboard draws it, where it places it, or which editor shows it.
- CHK-06 — Current state only: the page describes the product as it is; a rename, a dropped legacy form, or a version-gated note the reader has no earlier state for.
- CHK-07 — Examples are invented: every type, product and model name in an example is made up and no more specific than it needs to be; a name from a customer's codebase or a real vendor's product, treated as a blocker.
- CHK-08 — The scope of a claim is exact: every "always", "all", "automatically" and unqualified noun holds at that scope, and a limit sits on the page that owns it; an over-broad statement, or a general limit repeated on a topic page.
- CHK-09 — Type names in prose, brackets in code: prose names the type, attribute brackets appear only in examples and inline code; bracket syntax in a sentence, or an adjacent concept dragged into an explanation that does not need it.
- CHK-10 — Unavailable things are marked, not linked: anything not yet public is hidden or marked as coming; a link to something that does not exist yet, or an instruction the reader cannot follow.
- CHK-12 — Style guide covers the call: a change that adds or substantially reworks a page leaves `docs/STYLE.md` covering the judgment calls the author had to make; a rule given in review twice and still absent from the style guide.
