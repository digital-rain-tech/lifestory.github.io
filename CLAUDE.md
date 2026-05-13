# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single static landing letter for **LifeStory** — a personal project about family remembrance. One `index.html`, one `styles.css`, a `fonts/` directory of legacy local fallbacks, and Google Fonts loaded over the network. No framework, no build step, no test suite, no linter configured.

## Deploy model (important — non-obvious)

This is **not** a GitHub Pages site, despite the `lifestory.github.io` repo/folder name. The live site is served by **nginx** on a separate host (`beta`), which symlinks `/var/www/html/lifestory.github.io` to the working tree of this folder. Two HTTPS domains both point at it:

- `https://lifestory.day`
- `https://lifestory.social`

Consequences:

- **Saving a file IS the deploy.** Edits to `index.html` / `styles.css` are instantly live on both domains.
- **`git push` does NOT affect the live site.** It only updates the GitHub backup mirror at `digital-rain-tech/lifestory.github.io`.
- The bare hostname `lifestory.github.io` is **not** served anywhere — don't reference it as the live URL.
- No `.github/workflows`, no `_config.yml`, no `CNAME`. Don't suggest Jekyll/Pages-specific configuration; it won't run.

## Design system

The current design is a **Vellum** aesthetic, adapted from a sibling templates library: deep navy canvas (`#2a3870`), warm-yellow italic Cormorant Garamond display (`#e8d85c`), warm-bone body (`#e8e2cb`), single dusty-teal accent (`#3a7878`), DM Sans body, Courier Prime for labels, Noto Serif SC for the 故 watermark and CJK kicker. CSS variables for all of these are at the top of `styles.css`. Keep edits coherent with this palette; don't introduce new accent colors casually.

Tone of the letter is intimate, considered, and deliberately quiet. Recent commits show a clear preference for restraint and Northern European minimalism (`67490cc`, `823d29e`). Maximalist or playful redesigns would clash with the user's expressed direction unless they ask for one.

## Contact / domain split (intentional)

The letter signs off with `aug@digitalrain.studio` while the site is served at `lifestory.day` / `lifestory.social`. This split is deliberate (project domains vs. personal contact identity). Don't propose unifying them unless asked.

## Working in this repo

- **Stage by explicit filename.** Never use `git add -A` or `git add .` here — see auto-memory `feedback_git_staging`. Stage only what was intentionally changed.
- **No need to push to "ship" a change** — see deploy section above. Confirm with the user before pushing if they haven't asked, since push has no functional effect on visitors and is purely a backup decision.
- Verify visual changes by loading `https://lifestory.day` (or `https://lifestory.social`) in a browser. There is no local dev server set up by default — the canonical preview is the live URL because save = deploy.

## Reference

- `README.md` — public-facing project description.
- Auto-memory at `~/.claude/projects/-home-lifestory-projects-lifestory-github-io/memory/` covers user identity, the remote move to `digital-rain-tech` org, staging style, and full deploy detail. Consult before assuming repo conventions.
