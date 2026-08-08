# AI4Sec Notes

Short notes from interesting AI-for-security experiments.

This site now uses Hugo with the PaperMod theme and built-in multilingual content. The goal is still the same: keep the repository small, readable, and focused on reusable observations from practical work.

## Layout

- `hugo.toml` contains site, theme, menu, and language configuration.
- `themes/PaperMod/` is the pinned theme checkout.
- `content/notes/` stores note content as paired translation files such as `name.en.md` and `name.zh.md`.
- `content/archives.*.md` defines the archive pages.
- `archetypes/default.md` is the default starting point for a new note.
- `static/` can hold screenshots or small supporting files when a note needs them.
- `docs/` stores the committed production build served by GitHub Pages.

## Local Preview

```bash
git submodule update --init --recursive
hugo server
```

Then open `http://localhost:1313/ai4sec-notes/`.

## Build

```bash
hugo --gc --minify -d docs
```

## Naming

Use paired filenames such as `detect-and-poc-are-different-problems.en.md` and `detect-and-poc-are-different-problems.zh.md`.
