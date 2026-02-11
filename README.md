# Altitut × FIU Pino Center

**Integration package for the Altitut program on the Eugenio Pino and Family Global Entrepreneurship Center website.**

🔗 **[View Live Page](https://altitut.github.io/fiu/)** _(update URL after enabling GitHub Pages)_

---

## About

[Altitut](https://altitut.ai) partners with the **Eugenio Pino and Family Global Entrepreneurship Center** at Florida International University to help FIU students discover startup competitions, sharpen their pitches with AI coaching, and launch funded ventures — all for free.

### What's Included

| Page                                                 | Description                                                              |
| ---------------------------------------------------- | ------------------------------------------------------------------------ |
| [`altitut_detail.html`](altitut_detail.html)         | Full program detail page — "Fund Your Startup While in College"          |
| [`preview_card.html`](preview_card.html)             | Single-card preview showing how the card appears on the Pino Center grid |
| [`preview_standalone.html`](preview_standalone.html) | 3-column grid preview simulating the full Pino Center layout             |

### Key Features

- **Competition Discovery** — Curated database of 100+ competitions, grants, and accelerators
- **AI Pitch Coach** — 24/7 video pitch practice with instant feedback
- **MVP Builder** — Structured frameworks for customer discovery and product development
- **XP Rewards** — Earn points by completing sections, redeem for real items at [store.altitut.ai](https://store.altitut.ai)
- **iOS App** — Available on the [App Store](https://apps.apple.com/us/app/altitut/id6753959215)

## Hosting on GitHub Pages

This repo is designed to be served directly via **GitHub Pages**:

1. Go to **Settings → Pages**
2. Set source to **Deploy from a branch**
3. Select the `main` branch and `/ (root)` folder
4. Click **Save**

The site will be live at `https://<username>.github.io/<repo-name>/`

> The `index.html` file automatically redirects visitors to the detail page.

## Integration Guide

For instructions on embedding the Altitut card into the live Pino Center website, see [`README_INTEGRATION.md`](README_INTEGRATION.md).

## File Structure

```
├── index.html                  # GitHub Pages entry (redirects to detail page)
├── altitut_detail.html         # Main program detail page
├── altitut_card_snippet.html   # Embeddable card snippet for the Pino Center grid
├── fiu_integration.css         # Styles matching the FIU Pino Center design language
├── preview_card.html           # Card preview (single card)
├── preview_standalone.html     # Card preview (3-column grid context)
├── README.md                   # This file
├── README_INTEGRATION.md       # Integration instructions for FIU web team
└── images/
    ├── Student.webp             # Card thumbnail image
    ├── Main.png                 # App funding screen
    ├── Fund-Your-Startup.png    # Funding opportunity screen
    ├── Funding-Opportunities-MacBook.webp  # Dashboard on MacBook
    ├── MVP-hq.png               # MVP builder interface (high quality)
    ├── MVP.webp                 # MVP builder interface
    └── Store.png                # Altitut Store screenshot
```

## Design System

All styles follow the **FIU Pino Center** visual language:

- **Navy**: `#081e3f`
- **Gold**: `#ffcc00`
- **Accent**: `#bfa57d`
- **Edges**: Sharp (no `border-radius`)
- **Typography**: `frank-new`, Helvetica, Arial
- **Buttons**: Uppercase, letter-spaced

---

_Altitut × Eugenio Pino and Family Global Entrepreneurship Center — Florida International University_
