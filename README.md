# PBA Card Creator

Web-based admin tool for designing and exporting collectible **AEOB (An Eternity of Basketball)** physical and digital player cards.

## What it does

A single-page, zero-backend card creator that lets you:

- Fill in player details (photo, name, team, jersey, basketball position, stats, rarity, colors, writeup, advantage)
- See a **live preview** of the Digital, Physical, and Card Back versions as you type
- Export three self-contained HTML files per player:
  - `[playername]_digital.html` — digital collectible card for the site
  - `[playername]_physical.html` — print-ready version with embedded QR code + signature panel
  - `[playername]_back.html` — card back with writeup, card advantage, and branding
- Download everything (plus a metadata JSON) as a single ZIP

Every exported HTML file is fully self-contained (photo embedded as base64, QR code generated inline, all CSS inlined) so it renders perfectly standalone.

## AEOB-specific features

**Basketball positions** (instead of volleyball): PG, SG, SF, PF, C, plus combo G / F.

**Basketball stats**: Scoring, Defense, Rebounds, Assists, Blocks, Steals, 3PT Shooting, Athleticism, Clutch.

**Card Advantage** — the real-world perk that comes with the card. Shown as:
- A bright gradient pill on the **front** of the card
- A full advantage panel on the **back** of the card (with a type tag and icon)

Advantage types:
- `DISCOUNT` — Store Discount (e.g. "10% off one-time in the AEOB store")
- `MERCH` — Merch Drop
- `ACCESS` — Exclusive Access
- `ENTRY` — Event Entry
- `VOTE` — Extra Vote
- `BONUS` — Bonus Reward

**Writeup / Biography** — a short free-form description that appears in a panel on the card back.

## Tech

Pure HTML / CSS / JS. No build step, no backend.

- [`qrcode-generator`](https://github.com/kazuhikoarase/qrcode-generator) for inline QR codes
- [`JSZip`](https://stuk.github.io/jszip/) for client-side ZIP packaging
- Google Fonts: Oswald, Rajdhani, Barlow, Barlow Condensed

## Running locally

Just open `index.html` in a browser.

```bash
open index.html
```

## Deployment

Deployed to Netlify. `netlify.toml` publishes the root directory as a static site — no build command.

## Output format

### Physical card metadata
Each generated `*_physical.html` embeds the card advantage and reward data in three places so the redemption system can read whichever is most convenient:

1. `<meta>` tags in `<head>` (`aeob-advantage`, `aeob-advantage-type`, `aeob-reward`, `aeob-redeem-url`)
2. HTML comment block (`PBA_CARD_METADATA`)
3. `data-*` attributes on `<body>`

### QR code URL format
```
https://aneternityofbasketball.netlify.app?redeem=Card-[PlayerName]-[CardNumber]
```
Spaces in the player name are replaced with hyphens. Adjust `buildRedeemURL` in `index.html` if the live site uses a different host.

## Notes

- The AEOB logo on the card back is currently a placeholder SVG. Replace `AEOB_LOGO_SVG` in `index.html` with the real logo when ready.
- The tool is desktop-first — it's an admin utility, not a public-facing page.
- Sister projects: [`pvl_card_creator`](https://github.com/gbaaron/pvl_card_creator), [`yeng_cards`](https://github.com/gbaaron/yeng_cards).
