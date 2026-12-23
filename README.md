# Nagy354.github.io

*Built December 2026*

My portfolio: final project, personal projects, experience, skills and a few drawings, in English, Indonesian and Japanese.

**Live:** https://nagy354.github.io

It's laid out as a component datasheet lying on the green perfboard my final project was soldered on. The chip at the top is the menu, the red DIP switch changes the language, and the timing diagram in section 4.2 runs the same 12-second rule as the real firmware, so you can try it.

## Files

- `index.html`: the whole page, plain HTML, CSS and JavaScript with no build step
- `assets/`: pictures and the demo video

## Editing

- English text lives in the HTML. Every piece has a `data-i18n` key, and the Indonesian and Japanese versions are in `T` near the bottom of the file under the same key.
- A new project is one `<article class="part">` plus its keys in `T.id` and `T.ja`.
- After an update, add a line to the revision history (section 10) and change the date code on the chip: two digits for the year, two for the week.
