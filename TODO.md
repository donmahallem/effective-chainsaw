# Tracker: what is left

As of 2026-12-31. The live tracker is at schema version 6; the code in `main` is at 7 (the code index, not live yet, see below). The web app with the map is live since 2026-12-31 and is the only front end: the old pages are removed, and their addresses lead into it. Everything else from the review is done, see `README.md` and `AGENT_GUIDE.md`.

## Data, to go through once

- [ ] `cli.py attention`: about 25 entries from the first sync. Handle them, then hide each with `seen PR`.
- [ ] PR roles come from the status lines of the markdown. Check the findings with several PRs (`bugs-0010`, `dups-0052`, `dups-0056`). `dups-0019` waits half for #583, which is not recorded because the other half can start.
- [ ] Fill in "what is left" (`update ID --left`) for the partly done findings. It stands only in the text so far.
- [ ] `cli.py stale`: about 39 findings whose files changed since they were checked. Look again, then `verify`.
- [ ] Rate findings with `rank`. None is rated, so most share three scores.
- [x] First leads (10,771) triaged on 2026-12-29: 54 findings, #97 to #150. Strong ones nobody read are in `UNREAD_LEADS.md`.
- [ ] Coverage run without `-LibOnly`, then take leads again: the first run counted no test in `tests/`.

## Tracker

- [ ] #898 landed under another title, so the sync does not find its commit. A way to enter a commit by hand would help.
- [ ] `sync-github` and `backup` run only when somebody calls them. Consider a scheduled task.
- [ ] Old backups in `backups/` are never removed.
- [x] The web app in `frontend/` has unit tests and browser checks (`README.md`, "Working on the tracker"). The old pages are gone.
- [ ] Tests run on SQLite. The migration and a restore were tried on MariaDB by hand, with a copy of the real data. `frontend/e2e/api.cjs` asks the API on the MariaDB of the development copy, read only.
- [ ] `on_event` in `app/main.py` is deprecated in FastAPI; move to `lifespan`.
- [ ] Unused since v3, kept so that the old image still works: `findings.pr_state`, `pr_ci`, `pr_note`.

## Code index (`app/code.py`, page `/app/code`, tool `..\code-index\`)

Built and tried on the development copy on 2026-12-31. **Not live**: the live tracker runs `v5` at schema 6 and answers none of the `code` commands. Going live means migration 7 (new tables only, with its backup before), a new image, and one `index-code`.

- [ ] Take it live, then move the section of `CODE_INDEX_GUIDE.draft.md` into `AGENT_GUIDE.md` and delete the draft.
- [ ] `..\strip_tests.py` blanks live code in the mirror `crates\` (81 definitions in 31 files) and leaves broken fragments in 26 files. A fix is described in `CODE_BROWSER.md`, section 9. The script is the user's: decide.
- [ ] `..\sync_main.ps1` does not start the indexer. After a sync the index is one commit behind until `run_index.ps1` has run (about 15 minutes, 13 GB of memory).
- [ ] Findings and leads are not placed on symbols yet (`CODE_BROWSER.md`, section 8): the code page and the map do not know of each other.
- [ ] A method of an impl of a trait from outside scx has no `implements` relation (1,753 methods), so a call through `Display`, `From` and the like ends at the outside trait.
- [ ] Symbols from outside have no kind of their own: it is read from the shape of the name (`Option::Some` reads as `type`).
- [ ] Between two runs on the same commit, 4 symbols of `proc-macro2` under `xtask::api` were resolved in one and not in the other. Not looked into; `xtask` is a development tool.

## Web app (`frontend/`, served at `/app`)

- [ ] `frontend/package.json` still names `@angular/ssr`, `@angular/platform-server`, `express` and `@types/express` from the first setup. The app is built for the browser only and uses none of them.
- [ ] The history on the finding page turns the English summaries of the backend into sentences. A kind of event as a field of its own would be firmer than reading the text.
- [ ] `GET /api/findings` gives 200 findings when no `limit` is sent. The web app and `cli.py` always send one; a new caller that sends none would miss findings without a word.
- [ ] `GET /api/graph/path` takes the cheapest way by the costs in `app/graph.py`. If long chains of `related` say little, raise their cost there.
- [ ] "Read in the markdown files" in the menu was tried in the browser only where the folder is missing (the development copy). With the real folder it was not pressed, because it writes.
- [ ] In Safari, and in Firefox on macOS, the first click on the menu of the top bar before it has loaded only loads it; a second click opens it.

## Moving over completely

- [ ] `../WORKFLOW.md` sections 5, 6 and 10 still describe the markdown files. Rewrite them for the tracker.
- [ ] Move the rules in the README of `solidcraft_scx_findings` (near copies, "intended is a claim") to `WORKFLOW.md`, then freeze that folder.

## Going back

`README.md`, "Taking a change live", has the way back to the image that ran before. `scx-findings-tracker:v5` is live since 2026-12-31 (commit `8366482`); `v4` is the image of the same day before the old pages were removed. The images from before the web app (`v2`, `v3`) are deleted; the source of every state is in git.
