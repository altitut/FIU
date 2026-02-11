# FIU Pino Center Integration — Altitut Partnership

This package contains all files needed to add the Altitut partnership card and detail page to the Eugenio Pino and Family Global Entrepreneurship Center website.

## 📁 Package Contents

| File                        | Purpose                                                       |
| --------------------------- | ------------------------------------------------------------- |
| `images/`                   | Optimized images for the card and detail page                 |
| `fiu_integration.css`       | Custom styles that match the Pino Center visual language      |
| `altitut_detail.html`       | Complete detail page — "Fund Your Startup While in College"   |
| `altitut_card_snippet.html` | Grid card snippet (paste into the Pino Center's program grid) |

### Preview Files (not for production)

| File                      | Purpose                                                      |
| ------------------------- | ------------------------------------------------------------ |
| `preview_standalone.html` | Full-context preview showing the card inside a 3-column grid |
| `preview_card.html`       | Single-card preview on a gold background                     |

## 🚀 Integration Instructions

### Step 1 — Upload Files

1. **Images**: Upload the contents of `images/` to your website's image directory (e.g., `/images/` or `/assets/images/`).
   - _If you change the image path, update the `src` attributes in `altitut_detail.html` and the card snippet._
2. **CSS**: Upload `fiu_integration.css` to your CSS directory (e.g., `/css/`).
3. **Detail Page**: Upload `altitut_detail.html` to the page directory alongside other program pages.

### Step 2 — Link the CSS

In the `<head>` of `altitut_detail.html` (and the page hosting the card grid, if CSS is not already loaded globally):

```html
<link rel="stylesheet" href="/path/to/css/fiu_integration.css" />
```

### Step 3 — Add the Card to the Grid

Copy the code from `altitut_card_snippet.html` and paste it into the Pino Center's program grid (`<div>` that holds the other program cards like "The Business of Luxury," "SEED Program," etc.).

**Update these values:**

- `href` → the URL where you host `altitut_detail.html`
- `img src` → the URL where you host the image

```html
<a class="pino-card-wrapper" href="/path/to/altitut_detail.html">
  <div class="thumb-grid-wrapper">
    <img
      src="/path/to/images/Fund-Your-Startup.png"
      alt="Altitut — Fund Your Startup While In College"
    />
    <div class="card-content">
      <span>Altitut Program</span>
    </div>
  </div>
</a>
```

### Step 4 — Verify

1. Open the Pino Center page and confirm the Altitut card renders consistently with the existing program cards (navy footer bar, gold uppercase text, sharp edges).
2. Click the card and verify the detail page loads with all images, stat counters, and the App Store badge.
3. Test all buttons — "Visit Altitut.ai," "Launch Web App," "View Startups," and the App Store download link.
4. Confirm the page is responsive on mobile.

---

_Altitut × Eugenio Pino and Family Global Entrepreneurship Center_
