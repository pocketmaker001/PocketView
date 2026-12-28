# PocketView — GitHub Pages Site (Windows & Android)

This folder is a complete, static, zero-dependency **GitHub Pages** site covering both **PocketView for Windows (Microsoft Store)** and **PocketView for Android (Google Play Store)**.

## Files Included
- `index.html` — Landing / app overview page
- `privacy.html` — Combined Privacy Policy (meets Microsoft Store & Google Play Data Safety requirements)
- `support.html` — Support email & FAQ page
- `terms.html` — Terms of Use
- `styles.css` — Lightweight responsive stylesheet (auto light/dark mode)
- `pocketview-logo.png` & `icon.svg` — App icon assets
- `.nojekyll` — Disables Jekyll processing on GitHub Pages

## How to Publish on GitHub Pages (No Git CLI Required)
1. Sign in to [GitHub](https://github.com) and create a new **public** repository named **`pocketview`** (or any name you like).
2. On the new repository page, click **uploading an existing file** and drag **all files inside this folder** into the upload area (make sure `index.html`, `privacy.html`, `support.html`, `terms.html`, `styles.css`, `pocketview-logo.png`, `icon.svg`, and `.nojekyll` are at the **root** of the repo). Click **Commit changes**.
3. Go to **Settings → Pages**:
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Select branch **`main`**, folder **`/ (root)`**, and click **Save**.
4. Wait ~1–2 minutes. Your live URLs will be:
   - **Home / Website:** `https://<your-github-username>.github.io/pocketview/`
   - **Privacy Policy URL (Microsoft Store & Google Play):** `https://<your-github-username>.github.io/pocketview/privacy.html`
   - **Support URL:** `https://<your-github-username>.github.io/pocketview/support.html`
   - **Terms URL:** `https://<your-github-username>.github.io/pocketview/terms.html`

Paste those exact HTTPS links into **Microsoft Partner Center** and **Google Play Console**!
