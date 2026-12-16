---
title: loom-site, context
type: index
maturity: draft
created: 2026-12-16
updated: 2026-12-16
purpose: One line per file and folder of the loom-site repo, and what kind of repo it is
product: loom-site
product_class: document-shaped
baseline_compliance:
  tdd: partial
  observability: waivered
  distributed_tracing: waivered
  operational_dashboards: waivered
  rationale: The repo is one static page and its notes. Nothing in it runs in service, calls a model or sends an event; its one script is the lint that checks the page before a land.
---
# loom-site, context

The public page for Loom, the shared surface that lets every session see what its sibling sessions know, so a new
session orients instead of being briefed again. This repo holds the page as it is served. The product itself, its
code, specs and tests, lives in the private repo at `Core/products/loom/`. A change to what Loom is or does starts
there. A change to how the page reads is made here, in `index.html`.

The page is unlisted: anyone with the address can read it, and it asks search engines to stay away.

## What is here

| Path | What it holds |
|---|---|
| `index.html` | The whole site: one hand-written page with its styles in a `style` block, two inline SVG diagrams, no script, and its two typefaces loaded from Google Fonts. It carries a `noindex, nofollow` robots tag. No build step and no generator writes it. |
| `README.md` | Two lines for a visitor to the repo: what the page is for and where its source product lives. |
| `robots.txt` | Tells every crawler to stay out (`Disallow: /`) while the page is unlisted. |
| `.nojekyll` | An empty marker that tells GitHub Pages to serve the files as they are, with no Jekyll build. Do not delete it as clutter. |
| `.gitignore` | Keeps desktop session worktrees, per-machine session-end event shards and Python bytecode out of the repo. |
| `AGENTS.md` | Instructions for an agent working here. The block between the session-kit markers is written by the kit installer. |
| `CONTEXT.md` | This index. |
| `tools/` | The page lint and its tests, which every land runs first. Indexed in `tools/CONTEXT.md`. |
| `.agents/` | The session kit (parallel sessions, one worktree each): its scripts, hooks, policy, task records and handoffs. Written by the kit installer as its public render. Do not edit it by hand, apart from the handoff and task record of your own session and the `pre_land` list in `repository-policy.json`, which is this repo's own. |
| `.intent/retirements/` | The retirement ledger: `LEDGER.md` has one row for every branch, worktree or history rewrite deliberately discarded from this repo, and each `RET-*.md` file is the manifest for one row, with the tag or bundle that still holds the content. Nothing listed there is gone. |

## Working here

- Never edit the primary checkout. Start a session (`python3 .agents/bin/session start <task> --own <path>`), work in
  the worktree it prints, then `session land` and `session finish`. The standard is `.agents/SESSIONS.md`.
- This repo is public. Nothing private goes in it: no client names, no personal paths, no working notes. The public
  repo guard reads every push and refuses one that carries a leak.
- Page text follows the house writing rule: no em dash, en dash, arrow glyph or ellipsis character. That covers the
  entity and CSS-escape spellings of them too.
- Before you land, run the two commands a land runs: `python3 tools/page_lint.py`, then
  `python3 -m unittest discover -s tools -p "test_*.py"`. A finding refuses the land.
- A new file gets a row in the table above in the same commit.

## What a land checks

`session land` runs the two `pre_land` entries in `.agents/repository-policy.json` on the tree that would land, and
stops with exit 1 if either fails. Both use only the Python standard library, with no network and no model call.

| Check | What it refuses |
|---|---|
| `tools/page_lint.py` | A page that lost its `noindex, nofollow` robots tag, a `robots.txt` that no longer keeps every crawler out, or a banned glyph in the page or the prose files. |
| `tools/test_page_lint.py` | A lint that has stopped finding those defects. Each test breaks one thing in a throwaway copy and checks the lint names it. |

## Why full tests, evals and telemetry do not apply

The class above is `document-shaped`, as defined in the harness discipline spec
(`Core/frameworks/methodology-library/meta/harness-discipline-spec.md`, section 2.5). One reason per dimension:

| Dimension | State | Reason |
|---|---|---|
| Tests (`tdd`) | partial | There is no product code to unit test. The page lint and its tests stand in, beside the kit's portability check, its secret check and the public repo guard's leak check. |
| Observability | waivered | A static page has no running process, so there is no action of its own to report to Witness. The lint runs only inside `session land`, and the land is what gets reported. |
| Distributed tracing | waivered | Nothing here calls another system, so there is no trace to carry. |
| Operational dashboards | waivered | There is no runtime state to show. The page is either served or not. |

If a build step, a scheduled job or a script that does more than check the page is ever added, this declaration is
wrong from that commit on: change the class, and the tests, Witness events and outcome line that code-shaped repos
owe apply from then.
