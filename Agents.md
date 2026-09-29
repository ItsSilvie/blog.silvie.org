# Silvie blog

This repository is a Jekyll/GitHub Pages wiki-style blog for Grand Archive. Content lives in Markdown under `sets/`, `_posts/`, and supporting folders; layouts and reusable Liquid snippets live in `_layouts/` and `_includes/`. `assets/` contains site artwork and `scripts/pack-simulator.js` powers the pack simulator.

## Working conventions

- Set pages belong in `sets/` and normally use the `set` layout.
- Card-list HTML is generated into `_includes/templates/` by the sibling `bot` repository. Do not hand-edit those generated files unless intentionally fixing generated output.
- `sets/0000-all-sets.markdown` is a manually curated index that the bot can extend with missing API sets. Preserve existing prose and special deck-element markup.
- Run `bundle exec jekyll build` after content or layout changes when Ruby/Jekyll dependencies are available.

The repository is published as `https://blog.silvie.org`; deployment is driven by the GitHub Pages/Jekyll workflow rather than a Node application.
