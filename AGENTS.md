# Repository Guidelines

## Project Structure & Module Organization

This repository is a Hugo site using the PaperMod theme. Keep site-wide settings in `hugo.toml`. Store translated notes under `content/notes/` as paired files such as `name.en.md` and `name.zh.md`. Use `content/archives.*.md` for archive pages, `archetypes/default.md` for new-note scaffolding, `themes/PaperMod/` for the pinned theme checkout, `static/` for screenshots or other public assets, and `docs/` for the committed production build served by GitHub Pages.

## Build, Test, and Development Commands

Common local commands:

```bash
git status
rg -n "TODO|FIXME" content archetypes
git submodule update --init --recursive
hugo server
hugo --gc --minify -d docs
```

Use `git status` to review pending note changes, `rg` to find placeholders before committing, `git submodule update --init --recursive` to fetch the pinned theme, `hugo server` for local preview, and `hugo --gc --minify -d docs` for the production build that GitHub Pages serves.

## Coding Style & Naming Conventions

Write notes in Markdown with short sections and direct language. Use lowercase kebab-case basenames and language suffixes, for example `kernel-ctf-pipe-notes.en.md` and `kernel-ctf-pipe-notes.zh.md`. Keep front matter minimal and consistent: title, date, summary, and slug are usually enough. Prefer fenced code blocks for commands and logs. If you override theme behavior, do it with the smallest possible Hugo config or layout change.

## Testing Guidelines

There is no formal test suite. Before committing, run `hugo --gc --minify -d docs`, open both language versions of each new note in the local preview, verify the language switcher, and make sure links and code blocks render correctly. If you add assets, confirm the referenced paths resolve from each translated page.

## Commit & Pull Request Guidelines

Use short imperative commit subjects, for example `Add pipe note translations` or `Switch site to Hugo PaperMod`. Keep each commit scoped to one note, one translation update, or one site-structure change. Pull requests should summarize content added or moved, list commands run, and mention any sensitive details intentionally omitted from the public write-up.
