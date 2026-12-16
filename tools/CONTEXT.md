---
title: loom-site tools, context
type: index
maturity: draft
created: 2026-12-16
updated: 2026-12-16
purpose: One line per file of the tools folder, the checks a land runs on the page
product: loom-site
---
# loom-site tools, context

Parent: the repo root, indexed in `../CONTEXT.md`. This folder holds the only code in the repo: the lint that reads
the page before a land, and the tests that keep the lint honest. Neither is part of the site a visitor sees.

| Path | What it holds |
|---|---|
| `page_lint.py` | Three checks on the tree: `index.html` carries a real `noindex, nofollow` robots tag inside its head, the `robots.txt` group for every crawler holds `Disallow: /` and no `Allow` line, and no prose file carries a banned glyph, whether typed, written as an HTML entity or drawn by a CSS escape. Exit 0 clean, exit 1 with one line per finding. Standard library only. |
| `test_page_lint.py` | The lint's tests. Each builds a small clean tree, breaks one thing (the tag removed, commented out or flipped to `index`, the `Disallow` line emptied or narrowed, a glyph in each of its spellings) and checks the lint names the file and the line. Two run the command itself and check the exit status, because the exit status is all a land reads. One reads this repo's real tree. |
| `CONTEXT.md` | This index. |

## How they run

Both are `pre_land` entries in `.agents/repository-policy.json`, so `session land` runs them on the tree that would
land and stops if either fails. By hand, from the repo root:

- `python3 tools/page_lint.py`
- `python3 -m unittest discover -s tools -p "test_*.py"`

## Changing them

- A new check gets a test that fails without it, and a comment on the test saying which defect it guards against.
- The banned glyphs are written as escapes in both files, so neither file carries one.
- The kit's own files under `.agents/` are not read, because this repo cannot fix them. Handoffs are read.
- If the page ever goes public, the noindex and `robots.txt` checks are the ones to change, in the same commit as the
  page, with their tests.
