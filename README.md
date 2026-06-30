# 7 Pillars for Contractor Efficiency — Digital Flipbook

This repository hosts the interactive flipbook edition of *7 Pillars for Contractor Efficiency*
by Runding Corporation, along with the downloadable PDF.

It is built to be served as a static site (e.g. **GitHub Pages**) and embedded into the
Runding website.

---

## What's in here

| File | Purpose |
|------|---------|
| `index.html` | The self-contained flipbook (all 56 pages and images are embedded — no other assets needed). |
| `7-Pillars-for-Contractor-Efficiency.pdf` | The print/download PDF. **Do not rename this file** — the flipbook's "Download PDF" button links to it by this exact name. |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. |

> **Important:** `index.html` and the PDF must stay in the **same folder** (the repository root).
> The Download-PDF button uses a relative link, so separating them breaks that button.

---

## Step 1 — Create the GitHub repository

1. Go to <https://github.com/new>.
2. Name it (e.g. `7-pillars-flipbook`).
3. Set it to **Public** (required for free GitHub Pages).
4. Leave "Add a README" unchecked — this repo already has one.
5. Click **Create repository**.

## Step 2 — Upload the files

On the new empty repo page:

1. Click **uploading an existing file** (or **Add file → Upload files**).
2. Drag in all four items from this package: `index.html`,
   `7-Pillars-for-Contractor-Efficiency.pdf`, `.nojekyll`, and `README.md`.
3. Click **Commit changes**.

*(If the `.nojekyll` file is hard to drag because it's "hidden," it's optional — the site
will still work without it.)*

## Step 3 — Turn on GitHub Pages

1. In the repo, go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**.
3. Set branch to **`main`** and folder to **`/ (root)`**, then **Save**.
4. Wait ~1 minute. The page will show your live URL, e.g.:

   ```
   https://<your-org>.github.io/7-pillars-flipbook/
   ```

Open that URL to confirm the flipbook loads and the **Download PDF** button works.

## Step 4 — Embed it in your Webflow page

Webflow can't host raw HTML, but it can embed this GitHub Pages URL.

1. In the Webflow Designer, create a page with the slug `7-pillars`
   (so the address becomes `runding.com/7-pillars`).
2. Drag an **Embed** element (`</>`) onto the page.
3. Paste the snippet below, replacing the `src` with your GitHub Pages URL:

   ```html
   <iframe
     src="https://<your-org>.github.io/7-pillars-flipbook/"
     style="width:100%; height:90vh; border:0;"
     title="7 Pillars for Contractor Efficiency"
     allowfullscreen>
   </iframe>
   ```

4. **Publish** the Webflow site.

Your shareable link is then **`https://www.runding.com/7-pillars`** — anyone who clicks it
lands on a page within your site with the book embedded and ready to read.

---

## Updating the book later

To publish a new version, replace `index.html` (and/or the PDF) in the repo via
**Add file → Upload files → Commit**. GitHub Pages redeploys automatically within a minute.
No Webflow changes are needed — the iframe always points at the latest version.

---

© 2025 Runding Corporation. All rights reserved. Distributed as a free resource. Not for resale.
