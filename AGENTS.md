# Agent instructions: BOHAM Praia demo site

These rules apply to every AI agent working in this repo, whichever tool it runs in (Claude Code, Codex, Antigravity, Cursor or another).

## Start of session

1. Read `STATUS.md`. It says what state the project is in and what to do next.
2. Read `ROADMAP.md` if the task is about new work.
3. Read `ARCHITECTURE.md` before changing structure, data models or deployment.

## Project rules

- **Run:** open `index.html` in a browser. There is nothing to install.
- **Test:** none.
- **Build / deploy:** no build. GitHub Pages serves the repo root from `main` (see `README.md`, "Publish it").
- **This repo is public.** Everything committed here, including page source and these docs, can be read by anyone. Do not add client contracts, pricing, private contact details or internal plans.
- The password gate in `index.html` runs in the browser only. It slows casual visitors down and protects nothing. Never write the password values into a doc, an issue or a commit message.
- Links (WhatsApp, maps, Instagram, menu, reviews) are set in the `CONFIG` block near the bottom of `index.html`. An empty value hides its button.
- Photos load from `images/` using the file names listed in `README.md`. A missing photo falls back to a gradient.
- Each page is one self-contained file with inline CSS and JavaScript. Keep it that way; there is no build step to combine files.

## Where things live

- Code and docs: this repo.
- Footage, design files, exports and business documents: the Google Drive folder linked in `README.md`. Do not commit large media.
- Secrets: never in the repo. The site has no backend and needs none.

## Session handoff (required)

Before ending any session in which something changed:

1. Update `STATUS.md`: the date, what now works, what is in progress, the next three steps in order, and any blocker.
2. Update `ROADMAP.md`: remove what shipped, add work you discovered.
3. Update `ARCHITECTURE.md` if the structure, data model or deployment changed.
4. Commit and push. Work that is not pushed does not exist for the next agent.

`STATUS.md` is a snapshot, not a diary: rewrite it rather than appending, and keep it under about 60 lines.
