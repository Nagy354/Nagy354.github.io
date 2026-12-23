# Nagy354.github.io

*Built December 2026*

My portfolio: final project, personal projects, experience, skills, and my drawings, drum covers and osu! maps, in English, Indonesian and Japanese.

**Live:** https://nagy354.github.io

It's laid out as a component datasheet lying on the green perfboard my final project was soldered on. The chip at the top is the menu, the red DIP switch changes the language, and the timing diagram in section 4.2 runs the same 12-second rule as the real firmware, so you can try it.

## Files

- `index.html`: the whole page, plain HTML, CSS and JavaScript with no build step
- `assets/`: pictures, the demo video, the speed draws (`drawing-*.mp4`), the drum covers (`drum-*.mp4`) and the osu! maps (`osu-*.mp4`, recorded with [danser](https://github.com/Wieku/danser-go))

## Editing

- English text lives in the HTML. Every piece has a `data-i18n` key, and the Indonesian and Japanese versions are in `T` near the bottom of the file under the same key.
- A new drum cover (section 8.2, `drum-*`) or osu! map (section 8.3, `osu-*`) is one row in the table plus a video and a picture with the same name in `assets/`; the player picks both up from the link. If you replace a video, raise the `?v=` number in its link so browsers fetch the new one.
- A new project is one `<article class="part">` plus its keys in `T.id` and `T.ja`.
- After an update, add a line to the revision history (section 10) and change the date code on the chip: two digits for the year, two for the week.
