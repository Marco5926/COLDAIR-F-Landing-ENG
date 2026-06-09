# COLDAIR F-SERIES — Technical Data Sheet

Interactive technical data sheet for the **COLDAIR F-Series** adiabatic evaporative cooler by Impresind, featuring G4+F9 dual-stage filtration and centrifugal fan technology.

The sheet covers the operating principle, technical elements, key performance indicators, model range and target sectors.

---

## 📄 Repository contents

```
coldair-f-series/
├── index.html       → technical data sheet (web page, ready for GitHub Pages)
├── README.md
├── NOTICE
└── .gitignore
```

---

## 👀 Viewing the data sheet

**Locally:** download the repository and open `index.html` in any web browser. It is a standalone file (inline HTML + CSS, fonts loaded from Google Fonts), no installation or dependencies required.

**Online with GitHub Pages:** see below.

---

## 🚀 Publishing with GitHub Pages

1. Upload the repository to GitHub.
2. Go to **Settings → Pages**.
3. Under *Build and deployment → Source* select **Deploy from a branch**.
4. Choose the `main` branch and the `/ (root)` folder, then **Save**.
5. After a few minutes the data sheet will be online at:
   `https://<your-user>.github.io/<repo-name>/`

Since the file is named `index.html`, it is served automatically as the main page.

---

## 🧩 Embedding in WordPress

Three options, from simplest to most integrated:

- **iframe (recommended for occasional use):** after publishing to GitHub Pages, insert it in WordPress with a *Custom HTML* block:
  ```html
  <iframe src="https://<your-user>.github.io/<repo-name>/"
          style="width:100%; height:4200px; border:0;"></iframe>
  ```
  Styling stays isolated from the WordPress theme. Adjust the height to match the content.

- **Gutenberg HTML block:** copy the contents of `index.html` (from `<style>` to the final closing `</div>`) into a *Custom HTML* block. Wrap everything in a `<div class="coldair-sheet">` container and prefix all CSS rules with that selector to avoid conflicts with the theme.

- **Reusable block / shortcode:** for using the same layout across multiple products or pages.

---

## ✏️ Editing content

All markup and styling live inside `index.html`. Colours are driven by CSS variables in `:root` (look for `--green`, `--dark`, etc.). Text is in plain HTML — search and replace works fine.

---

## 📌 Note on data

Technical data (airflow rates, cooling capacities, filtration classes, etc.) is **indicative only**. Always refer to the official Impresind documentation for up-to-date specifications.

---

## © Copyright

The **COLDAIR** and **Impresind** trademarks and all content in this repository are property of Impresind. Internal and commercial use only. See [`NOTICE`](./NOTICE).
