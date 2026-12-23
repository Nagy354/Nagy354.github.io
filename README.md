# Nagy354.github.io

*Built December 2026*

My portfolio: projects, experience and skills, in English, Indonesian and Japanese.

**Live:** https://nagy354.github.io

A single `index.html` (HTML, CSS and a little JavaScript for the language switch) with images and the demo video in `assets/`. Hosted on GitHub Pages.

## Editing

- English text lives in the HTML. Each piece has a `data-i18n` key, and the Indonesian and Japanese versions are in the `T` object at the bottom of the file under the same key.
- A new project is one `<article class="card">` plus its keys in `T.id` and `T.ja`.
