---
slug: vion-cli-docs
status: archived
areas: [vion-cli, introduction, agentic]
author: Jonas Bertsch
created: 2026-12-04
updated: 2026-12-04
---

# Document the `vion` command line

## At a glance

### Summary

The site does not mention `vion`, the command line for VION Cloud. After this change a person who
operates a project, or an AI assistant working for them, can install it, sign in, find their tenant
and answer questions about a running project from the published pages alone.

### Decisions

- **D1 —** The pages say how `vion` works. What a company's project report contains stays in that
  company's own skill, which links here, so commands do not go stale in the skill.
- **D2 —** Every command on a page is run against the test environment, reading only, before its commit.

### Reviewer's questions

Options and recommendations are under Full design.

1. `[resolved]` Where do the pages live, and does the landing page get a card? — **A:** their own section, and the card.
2. `[resolved]` How does a reader tell `vion` from the Dale CLI? — **A:** by task; the Dale CLI belongs to the SDK area.
3. `[resolved]` Which tasks get a page now, and who describes the commands? — **A:** one minimal page: install, update, sign in, a few basic examples.
4. `[resolved]` Does operating a project belong in the AI-assisted section? — **A:** minimal for now, a mention of the VION CLI.
5. `[resolved]` What is `vion` called in prose? — **A:** VION CLI.
6. `[resolved]` Is the isolated check run on the finished pages? — **A:** no.

---

## Full design

### 1. Placement

- **A (recommended) — its own section, `/vion-cli/`**, under "More" in the navigation. The landing
  page keeps six cards: the Dale CLI card becomes the `vion` card, and the Dale SDK card's text gains
  the Dale CLI. Both cards link to `/sdk/installation` today (`docs/index.md:24,29`), so no
  destination is lost.
- **B — under Cloud API.** No new section and no card. That section is written for developers of API
  clients, and a support or commissioning reader has no reason to open it.
- **C — under AI-Assisted Development.** A person working without an assistant would not look there.

### 2. `vion` and the Dale CLI

- **A (recommended) — divide by task.** The Dale CLI is for writing a logic block library, `vion` for
  working with what is in VION Cloud. The Dale CLI appears where a library is developed and no longer
  stands for the whole platform.
- **B — two equal tools**, with a comparison page. One more page to maintain, and it leaves the
  choice to the reader.
- **C — leave the existing pages alone** and state the difference only on the new pages. Today's
  sentences then keep describing one command line.

Both tools can upload a library. The publishing pages keep `dale upload`, which also packs it.

With A, the existing pages change as follows:

| Page | Today | After |
|---|---|---|
| `index.md:10`, tagline | "a modern SDK, CLI tooling, and cloud connectivity" | "a .NET SDK, command-line tools, and cloud connectivity" |
| `what-is-vion.md:112` | "Everything happens through the Dale CLI — from project creation to cloud deployment" | The Dale CLI covers a library from project creation to upload. `vion` works with the running project |
| `what-is-vion.md`, Terminology | a row for the Dale CLI | a second row, for `vion` |
| `key-concepts.md:42`, tool table | a row for the Dale CLI | a second row, for `vion` |
| `agentic/index.md` | the Dale CLI as the agent's interface | unchanged, except for question 4 |

### 3. Scope of the first pull request

- **A — one page:** install, sign in, choose a tenant. `vion --help` covers the rest. It misses the
  goal: the help does not say how to get from a question to the commands that answer it.
- **B (recommended) — two pages.** *Getting Started*: install, sign in, choose an environment and
  tenant. *Inspect a Project*, by task: what is installed, current values and settings, what a setting
  means, history, alerts, and who has access. The full command list stays in `vion --help` and
  `vion ops`, because it is several hundred commands long and changes with the API.
- **C — B plus a page on changing things and on automation:** writes, dry runs, service accounts.

With B, changing things and automation wait for a later pull request.

### 4. The AI-assisted section

- **A (recommended) — it stays about development**, with one sentence linking to *Inspect a Project*
  for readers who operate a project. That page gets a short section on working with an assistant:
  which pages to give it and a read-only role to sign in with.
- **B — it covers both**, with its own page on operating a project with an assistant. The section's
  title and overview would have to be rewritten, and the page would repeat *Inspect a Project*.
- **C — no change.** An operator who starts in that section finds nothing.

### 5. Terminology

`docs/STYLE.md` has no row for `vion`, and its VION row forbids the lowercase form.

- **A (recommended) — "VION CLI" in prose, `vion` in code.** It parallels "Dale CLI" and can be
  searched for. "The CLI" alone stays forbidden, for both tools.
- **B — `vion`, always in code formatting**, as its own README does. The VION row needs an exception,
  and a heading or a card reads less clearly.

### 6. The isolated check

An AI session with no repositories gets the built pages and a signed-in `vion`, and is asked for a
project report against the test environment, reading only. It costs about a dollar.

- **A (recommended) — run it once**, before the pull request opens, and fix what it could not find.
- **B — skip it.** The commands are still checked one by one (D2), but not whether the pages are enough.

### Checked already

A new page reaches AI tools without extra work: `pnpm build` writes `llms.txt`, `llms-full.txt` and a
`.md` file beside each page.

## Drift checkpoints

- 2026-12-04: one page instead of the two recommended under 3. Current values, the meaning of a
  setting, history and who has access are on no page yet, so the summary's goal is met only in part.
- 2026-12-04: the SDK page "Installation & CLI" becomes "Installation & Dale CLI", since there are two.
- 2026-12-04: `context use` was run in a separate home directory, and the install lines and
  `vion auth login` were not run; they come from the `vion` README and `--help`.

## Tasks

- **T-001** — terminology row in `docs/STYLE.md`
- **T-002** — the new pages, with navigation and sidebar
- **T-003** — the existing pages that speak of one command line
- **T-004** — archive this doc
