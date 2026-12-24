# mullefoundation.github.io

Landing page for [MulleFoundation](https://github.com/MulleFoundation), the
Foundation library for mulle-objc: values, containers, property lists,
key-value coding, archiving, calendars, Unicode, locking and the platform
layer.

- **Live site:** https://mullefoundation.github.io/
- **Stack:** hand-written HTML + CSS, with `application/ld+json` metadata.
  GitHub Pages serves the repository directly. No JavaScript, no build step.
- **Style:** "Flat blue index" — a warm blue-black ground, flat sky-blue
  ink and one monospace face for everything. Hairline rules, square corners,
  no effects, no CRT/monitor look, no illustrations and no ASCII art. Each
  project card carries a tint derived from its emoji icon. It is the MulleWeb
  page's design in a different colour, without the spider.
- **Social preview:** `assets/social.png` (1200×675) is a text-only blue card
  rendered from `assets/social.html` and referenced as
  `assets/social.png?v=1`. Bump the `?v=` query whenever the card changes,
  because Slack, Twitter and friends cache the image URL for a long time.
- **Machines:** `llms.txt` carries the same story as prose for AI assistants
  and is advertised via `<link rel="alternate" type="text/markdown">`.
- **Favicon:** `assets/favicon.svg` — a blue `MF` mark on near-black.

## Style

- Every font is monospace (`ui-monospace` stack), including headings.
- The page uses one accent colour (`#76b7ff`) with dimmer blues for rules and
  secondary text, plus a tint per project card.
- There is no topbar and no navigation: the page opens directly with the
  wordmark and its description, then `#projects` with no section heading,
  then the footer.
- Each project card is a square tile with the project's own emoji icon in a
  tinted square chip, a plain `01` index from a CSS counter, and a subtle
  icon-coloured background tint. Hovering shifts the border, tint and name
  colour to the card's colour. There is no vertical stripe on the card.
- All colours are flat: no scanlines, glows or text shadows. There is no
  animation on this page.
- Everything is semantic HTML and CSS; no JavaScript.

Each project card's background tint, icon chip, index tint and hover colour
come from the `--top` custom property set inline on that card. `--top` is
derived from the dominant colour of the card's emoji icon. Repositories whose
README has no emoji blurb use a fitting emoji (for example INI uses 📄,
Posix uses 🐚 and Linux uses 🐧), and shared icons use distinct tones from
that icon's palette (the two brick amalgamations and the three startup
libraries). To retint a card, change its `style="--top: #rrggbb"`.

## Sections

1. Hero — the wordmark, one factual paragraph
2. `#projects` — a responsive grid of the MulleFoundation projects, each card
   linking to its GitHub repo; no heading above the grid

## Files

| File                    | Purpose                                             |
|-------------------------|-----------------------------------------------------|
| `index.html`            | Landing page (semantic HTML + JSON-LD)              |
| `style.css`             | All styling (flat dark blue monospace theme)        |
| `assets/favicon.svg`    | Favicon (`MF` mark)                                 |
| `assets/mulle-objc-logo.png` | mulle-objc seal beside the wordmark            |
| `assets/social.png`     | Social preview card (1200×675, text only)           |
| `assets/social.html`    | Source for the social preview card                  |
| `llms.txt`              | The same story as prose, for AI assistants          |
| `LICENSE`               | BSD-3-Clause, kept from the existing repository     |
| `.nojekyll`             | Disables Jekyll so the static HTML is served        |

## Local preview

Just open `index.html` in a browser. It is plain HTML + CSS with no build step,
and the relative links (`style.css`, `assets/…`) resolve from the file system.

## Deploy

For an organization GitHub Pages site, this repository must be named
`MulleFoundation.github.io` under the `MulleFoundation` org, and Pages is
served from the `master` branch root by default — no workflow needed.

The repository must be **public** to publish on the free org plan.

## Keeping content fresh

- **Card copy.** Each card's description is condensed from the project's own
  `README.md` (the canonical blurb each repo ships). When a module changes,
  re-read its README and update its card rather than inventing new text.
- **Card colour.** The accent is derived from the emoji icon in the project's
  README; keep it in the same hue family and adjust saturation/value for the
  dark ground if the icon changes.
- **Social card.** Edit `assets/social.html`, then re-render it:

  ```sh
  chromium-browser --headless --no-sandbox --disable-gpu --hide-scrollbars \
     --force-device-scale-factor=1 --window-size=1200,675 \
     --screenshot=assets/social.png "file://$PWD/assets/social.html"
  ```

  Then bump the `?v=` query in `index.html`.

## License

BSD-3-Clause, same as MulleFoundation.
