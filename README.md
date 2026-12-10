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

## What a correct render looks like

A phone frame centered on the page showing "Demo Bank / Welcome back, Jane", checking and savings balances, an Activity list and a bottom nav (Home, Cards, Payments, More). Top right: "Reset Demo", "Make a purchase", "Admin" buttons. A legal disclaimer bar along the bottom. If you see "404 Page Not Found" instead, static mode isn't on (see above).

## Hosting as-is on GitHub Pages

Settings → Pages → Deploy from branch → `main`, folder `/ (root)`. The site will be at `https://<user>.github.io/<repo>/`. Note that Pages sites are public on free plans.
