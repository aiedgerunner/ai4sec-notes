# Repository Guidelines

## Project Structure & Module Organization

This repository is a lightweight Markdown archive for AI-and-security experiment notes. Keep primary content under `notes/` using one file per experiment or topic. Put reusable scaffolding in `templates/`, and place screenshots or small supporting artifacts in `assets/`. Keep the root clean; it should usually contain only repository-wide documentation such as `README.md` and this guide.

## Build, Test, and Development Commands

There is no build pipeline. Common local commands:

```bash
git status
rg -n "TODO|FIXME" notes templates
python3 -m http.server 8000
```

Use `git status` to review pending note changes, `rg` to find placeholders before committing, and `python3 -m http.server 8000` only when you want to preview linked assets locally.

## Coding Style & Naming Conventions

Write notes in Markdown with short sections and direct language. Use lowercase kebab-case filenames with a leading date, for example `2026-08-08-kernel-ctf-pipe-notes.md`. Prefer fenced code blocks for commands and logs. Keep raw transcripts short; summarize first, then quote only the lines that matter.

## Testing Guidelines

There is no formal test suite. Before committing, open each new note once, verify links, and make sure command snippets are copy-pastable. If you add assets, confirm the referenced paths resolve from the note.

## Commit & Pull Request Guidelines

Use short imperative commit subjects, for example `Add RWCTF pipe note` or `Document ExploitGym references`. Keep each commit scoped to one note or one repository-wide maintenance change. Pull requests should summarize the experiment context, list added notes or assets, and mention any sensitive details intentionally omitted.
