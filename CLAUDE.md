# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

An earlier single-page landing letter for **LifeStory** — a personal project about family remembrance. One `index.html`, one `styles.css`, a `fonts/` directory of legacy local fallbacks, and Google Fonts loaded over the network. No framework, no build step, no test suite, no linter configured.

## Deploy model

The live site, `https://lifestory.day`, is not served from this repo. It is served by Vercel from the `digital-rain-tech/lifestory-project` repo. To change the live site, work in that repo.

GitHub Pages is enabled here and serves the root of `main`. A push to `main` publishes only to `https://digital-rain-tech.github.io/lifestory.github.io/`.

## Design system

The current design is a **Vellum** aesthetic, adapted from a sibling templates library: deep navy canvas (`#2a3870`), warm-yellow italic Cormorant Garamond display (`#e8d85c`), warm-bone body (`#e8e2cb`), single dusty-teal accent (`#3a7878`), DM Sans body, Courier Prime for labels, Noto Serif SC for the 故 watermark and CJK kicker. CSS variables for all of these are at the top of `styles.css`. Keep edits coherent with this palette; don't introduce new accent colors casually.

Tone of the letter is intimate, considered, and deliberately quiet. Recent commits show a clear preference for restraint and Northern European minimalism (`67490cc`, `823d29e`). Maximalist or playful redesigns would clash with the user's expressed direction unless they ask for one.

## Contact / domain split (intentional)

The letter signs off with `aug@digitalrain.studio` while the live site is at `lifestory.day`. This split is deliberate (project domains vs. personal contact identity). Don't propose unifying them unless asked.

## Working in this repo

- **Stage by explicit filename.** Never use `git add -A` or `git add .` here — see auto-memory `feedback_git_staging`. Stage only what was intentionally changed.
- Confirm with the user before pushing if they haven't asked. A push to `main` publishes to the GitHub Pages address (see Deploy model).
- Verify visual changes by opening `index.html` locally in a browser. `https://lifestory.day` does not show changes made here.

## Reference

- `README.md` — public-facing project description.
- Auto-memory at `~/.claude/projects/-home-lifestory-projects-lifestory-github-io/memory/` covers user identity, the remote move to `digital-rain-tech` org, and staging style. Consult before assuming repo conventions.
