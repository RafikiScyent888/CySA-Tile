# CySA+ Tile

A standalone landing page for CompTIA CySA+ (CS0-003) resources — part
of the **Cyber Warrior Program**. Royal Blue background matching the
[Cyber Warrior Command Center](https://rafikiscyent888.github.io/Cyber-Warrior-Command-Center-2.0/),
with a single Blood Red "CySA+" tile linking out to:

- [CySA Quizzes](https://rafikiscyent888.github.io/CySA-questions/)
- [CySA Acronyms](https://rafikiscyent888.github.io/CySA-Acronyms/)
- [CySA Sims](https://rafikiscyent888.github.io/CySA-Sims/)

Plain HTML/CSS, no build step, no dependencies. Mobile-friendly.

The tile is `#8b0000` — CSS's own `darkred`. It was Royal Orange (`#c2410c`)
until the owner asked for blood red, and the command center's CySA+ tile
changed in the same sitting so the two don't drift.

## Accessibility

Text meets **WCAG AAA** — 7:1 for body text, 4.5:1 for large text — verified by
screenshotting the rendered page and sampling the pixels actually painted under
each run of text, rather than by reading declared colours. That distinction
matters here: the page ground is a gradient, so there is no single declared
background colour to read, and a checker that reads the cascade sees nothing.

## Hosting

GitHub Pages, deployed from `main` / root — Settings → Pages → Source:
Deploy from a branch → `main` → `/ (root)`.

## Disclaimer

For educational purposes only. Not affiliated with, endorsed by, or
sponsored by CompTIA®. All trademarks belong to their respective owners.
