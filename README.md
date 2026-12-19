# Sofia the Protector

An 8-bit tower defence game for phones. Ginger cats protect the house from endless waves of rats and mice.

- Tap grass to place a cat, tap a cat to upgrade it (range, speed or power, up to level 3).
- Tap falling fish to collect them.
- Drop bombs on the path.

It runs as a single static page and works as a PWA: open it in your phone's browser and use **Add to Home Screen**. After the first visit it also plays offline.

## Files

- `index.html` — the whole game (HTML, CSS and JavaScript)
- `manifest.webmanifest`, `sw.js`, `icons/` — home-screen / offline support
- `fonts/` — Press Start 2P, licensed under the SIL Open Font License 1.1 (`fonts/OFL.txt`)

When releasing a change, bump `APP_VERSION` in `index.html`. It is shown on the start screen and makes installed copies update.
