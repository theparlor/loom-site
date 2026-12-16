# Agent handoff: site-wording-2026-11-23

- Status: complete
- Provider/agent: claude
- Objective: Correct the page's wording to the measured account of what the page is, and remove the dash and arrow glyphs from it. Then keep the two diagrams readable at phone width. (This and the fields below were filled on 2026-12-16 from commits `d091479` and `400b779`; the session left them blank.)
- Worktree and branch: `../loom-site-wt-2026-11-23-site-wording-2026-11-23`, `agent/claude/2026-11-23-site-wording-2026-11-23`
- Base and head commits: base `52cc285`; head recorded at merge.
- Owned paths: `index.html`
- Changed paths: `index.html` (40 lines changed in `d091479`, one line added in `400b779`)
- Canonical inputs: not recorded by the session.
- Generated outputs: none
- External reads: not recorded by the session.
- External writes: none
- Checks and results: not recorded by the session. Read back on 2026-12-16: `index.html` at `400b779` carries no banned glyph, no entity that renders as one, and keeps its `noindex, nofollow` robots tag.
- Decisions made: Read from the two commits, not from the session's own words. (1) The page describes itself as unlisted, not as private: the banner changed from "not public, not indexed" to "unlisted: public page, search engines asked to stay away", and the footer from "noindex" and "not public" to "Unlisted, not private". The page is served to anyone with the address, so "not public" was not true. (2) Every em dash and arrow on the page was replaced with a comma, a colon, a full stop or the word "to", including the entity spellings, the SVG diagram captions and the HTML comments; the "All products" and "Behind the veil" links lost their arrows. (3) The commit subject also says working names are shown by purpose. (4) At widths of 600px and under, each diagram scrolls sideways inside its own box at a minimum width of 600px, so its text stays readable.
- Unresolved risks or decisions: none open. `README.md` line 4 went on saying "noindex / not public", the wording decision (1) replaced on the page, until the session that filled this record changed it to "unlisted".
- Signal: none, this is a record filled after the fact from the commits; the wording it describes is already on the page, and since 2026-12-16 the page lint (`tools/page_lint.py`) refuses a land that brings the glyphs back or drops the robots tag.
- Safest next action: none. A later edit to the page should keep "unlisted" as the word for its status.
