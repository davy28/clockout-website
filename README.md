# CLOCKOUT: The Skin Office

Brand website for CLOCKOUT skincare (concept preview). Static HTML, served by GitHub Pages.

- `index.html`: the whole site (scene, team, shift planner quiz, sets, waitlist preview)
- `img/`: 3D product renders

The waitlist form is a preview and sends nothing.

## Languages

English and Simplified Chinese, switched by the button in the top bar. Open `?lang=zh` or `?lang=en` to link straight to one; the choice is remembered on the visitor's device, and Chinese-language browsers start in Chinese. Chinese strings live in `ZH` (static text, matched by `data-i18n` keys) and `S.zh` / each product's `zh` block in `index.html`. Brand and product names stay in English.
