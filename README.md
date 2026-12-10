# Visa Digital Enablement SDK Demo (Replit export, split for GitHub)

Interactive demo of a branded mobile banking app ("Demo Bank") showing the Visa Digital Enablement SDK: push provisioning, digital card art, card sharing and more.

The original was a single 35 MB HTML file exported from Replit (a Vite + React single-file build). It was split into the files below only so it fits under GitHub's 25 MB per-file upload limit. **No app logic was changed** apart from forcing static mode on (see "Static mode").

## Files

| Path | What it is |
|---|---|
| `index.html` | Entry point. The full app: one inline `<script type="module">` holding the whole React bundle, plus an empty `<div id="root">` it mounts into. |
| `styles.css` | All CSS. Was an inline `<style>` block inside `<head>`, right after the `<script>`. |
| `assets/image-01.png` | Favicon (`<link rel="icon">` in `<head>`). |
| `assets/image-02.png` … `assets/image-20.png` | App images (card art, logos, screens). Each was a `data:image/png;base64,...` string constant inside the JS bundle. |

External dependency: Google Fonts (loaded by `<link>` tags in `<head>`). Everything else is self-contained.

## How to recombine into one self-contained HTML file

Do these three steps on `index.html`. Do not change anything else.

1. **Inline the CSS.** Replace the tag `<link rel="stylesheet" href="styles.css">` with `<style>` + the full contents of `styles.css` + `</style>`, in the same spot (inside `<head>`, after the `</script>`).
2. **Inline the images.** For each of the 20 files, find the exact string `assets/image-NN.png` in `index.html` (each appears exactly once, always inside double quotes) and replace it with `data:image/png;base64,` followed by the base64 of that PNG file. Keep the surrounding quotes. Order in the file runs 01 to 20, top to bottom.
3. **Check:** the result should be about 35 MB, contain zero occurrences of `assets/image-`, and contain no `href="styles.css"`.

If you'd rather not inline the images (to keep the file small), step 2 can instead swap each path for an absolute URL where the PNG is hosted, e.g. `https://<user>.github.io/<repo>/assets/image-05.png`. Relative paths only work if the `assets/` folder is served next to the HTML.

Python version of the above, run from the repo root:

```python
import base64, re
html = open("index.html").read()
css = open("styles.css").read()
html = html.replace('<link rel="stylesheet" href="styles.css">', "<style>" + css + "</style>")
def inline(m):
    return "data:image/png;base64," + base64.b64encode(open(m.group(0), "rb").read()).decode()
html = re.sub(r"assets/image-\d\d\.png", inline, html)
assert "assets/image-" not in html
open("combined.html", "w").write(html)
```

## Static mode (already forced on)

The app has a client-side router that shows a "404 Page Not Found" card on any path other than `/`. Static mode skips the router and renders the demo straight away.

**This repo's `index.html` has static mode hard-coded on.** The two original conditions (`protocol==="file:"||pathname.endsWith("/demo.html")||...`) were each replaced with `!0`, so the demo renders from any URL, sub-path, iframe or preview host. It was tested served from a deep sub-path on localhost. No other app logic was changed.

The `/api/...` requests you may see 404 in the console are the Replit backend's settings endpoints. The app falls back to its defaults, so the demo works without them.

## Static screens (for importers that read HTML, not JavaScript)

`index.html` is a React single-page app: its body is an empty `<div id="root">` and every screen is drawn by JavaScript, so a tool that only reads the HTML sees nothing. To fix that, `replit-onboarding-demo/screens/` holds the **real screens captured from the running app** as plain, self-contained HTML files (styles inline, images embedded, no JavaScript needed). Each one is a complete document and opens on its own.

`replit-onboarding-demo/screens/manifest.json` lists them in demo order with a route, step name, title and purpose, for importers that want a structured list. Screens that share a `step` are tabs of one step.

47 screens across these flows: home and cards, activate a card, digital card art, push provisioning (wallet), card sharing, AI financial assistant, subscription management, payment passkey (create and checkout), and declined purchase and retry.

| # | File | Step | Screen |
|---|---|---|---|
| 1 | `01-home.html` | Mobile banking home | Home |
| 2 | `02-cards.html` | Cards and card services | Cards |
| 3 | `03-card-services.html` | Cards and card services | Card services |
| 4 | `04-activate-card.html` | Activate a card | Activate |
| 5 | `05-card-activated.html` | Activate a card | Card activated |
| 6 | `06-card-gallery.html` | Digital card art | Gallery |
| 7 | `07-card-saved.html` | Digital card art | Design saved |
| 8 | `08-wallet-intro.html` | Push provisioning | Add to wallet |
| 9 | `09-wallet-adding.html` | Push provisioning | Adding card |
| 10 | `10-wallet-added.html` | Push provisioning | Card added |
| 11 | `11-wallet-done.html` | Push provisioning | Linked |
| 12 | `12-share-intro.html` | Card sharing | Share card |
| 13 | `13-share-recipient.html` | Card sharing | Recipient |
| 14 | `14-share-review.html` | Card sharing | Review |
| 15 | `15-share-sent.html` | Card sharing | Card shared |
| 16 | `16-ai-dashboard.html` | Financial assistant | Dashboard |
| 17 | `17-ai-chat.html` | Financial assistant | Chat |
| 18 | `18-ai-chat-answer.html` | Financial assistant | Answer |
| 19 | `19-sub-intro.html` | Subscription management | Get started |
| 20 | `20-sub-detected.html` | Subscription management | Detected |
| 21 | `21-sub-select.html` | Subscription management | Pick merchant |
| 22 | `22-sub-select-chosen.html` | Subscription management | Confirm switch |
| 23 | `23-sub-signin.html` | Subscription management | Merchant sign-in |
| 24 | `24-sub-success.html` | Subscription management | Card switched |
| 25 | `25-sub-home.html` | Subscription management | My subscriptions |
| 26 | `26-sub-detail.html` | Subscription management | Subscription detail |
| 27 | `27-sub-transactions.html` | Subscription management | Payment history |
| 28 | `28-sub-cancel-signin.html` | Subscription management | Cancel: sign in |
| 29 | `29-sub-cancelled.html` | Subscription management | After cancelling |
| 30 | `30-passkey-home.html` | Payment passkey | Passkeys |
| 31 | `31-passkey-create.html` | Payment passkey | Intro |
| 32 | `32-passkey-consent.html` | Payment passkey | Consent |
| 33 | `33-passkey-done.html` | Payment passkey | Created |
| 34 | `34-passkey-home-created.html` | Payment passkey | Passkey active |
| 35 | `35-passkey-faq.html` | Payment passkey | FAQ |
| 36 | `36-passkey-checkout.html` | Passkey checkout | Checkout |
| 37 | `37-passkey-identified.html` | Passkey checkout | Identified |
| 38 | `38-passkey-verify.html` | Passkey checkout | Verify |
| 39 | `39-passkey-approved.html` | Passkey checkout | Order confirmed |
| 40 | `40-purchase-tap.html` | Declined purchase | Tap to pay |
| 41 | `41-purchase-processing.html` | Declined purchase | Processing |
| 42 | `42-purchase-declined.html` | Declined purchase | Declined at terminal |
| 43 | `43-declined.html` | Declined purchase | Notification |
| 44 | `44-decline-detail.html` | Declined purchase | Declined detail |
| 45 | `45-decline-addfunds.html` | Declined purchase | Add funds |
| 46 | `46-decline-processing.html` | Declined purchase | Processing |
| 47 | `47-decline-approved.html` | Declined purchase | Payment approved |

Notes:
- Captured in static mode with the demo's default data (Jane, checking •••• 4829, $12,458.32). Card-art images in these files are downscaled copies, not the original PNGs in `assets/`.
- The screens are in demo order. Some are one moment of an animated state (for example the wallet "Adding card" screen and the terminal states of the declined purchase).

## What a correct render looks like

A phone frame centered on the page showing "Demo Bank / Welcome back, Jane", checking and savings balances, an Activity list and a bottom nav (Home, Cards, Payments, More). Top right: "Reset Demo", "Make a purchase", "Admin" buttons. A legal disclaimer bar along the bottom. If you see "404 Page Not Found" instead, static mode isn't on (see above).

## Hosting as-is on GitHub Pages

Settings → Pages → Deploy from branch → `main`, folder `/ (root)`. The site will be at `https://<user>.github.io/<repo>/`. Note that Pages sites are public on free plans.
