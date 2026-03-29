# forely-app (GitHub Pages)

Minimal landing page for **Forely** — edit `index.html`, then turn on GitHub Pages.

## Enable GitHub Pages

1. Push this repo to GitHub: `github.com/<you>/forely-app`.
2. On GitHub: **Settings → Pages**.
3. Under **Build and deployment**:
   - **Source**: Deploy from a branch.
   - **Branch**: `main` (or `master`), folder **`/ (root)`**.
4. Save. Your site will be at:

   `https://<your-username>.github.io/forely-app/`

   (GitHub shows the exact URL on the Pages settings screen.)

## Point the Forely app here

In your Flutter build, set:

```text
--dart-define=APP_DOWNLOAD_SIGNUP_WEB_URL=https://<your-username>.github.io/forely-app/
```

Invite emails append `?email=user@example.com` so this page can show their address (see `index.html` script).

## Before you ship

- Replace the **App Store** and **Google Play** `href` values in `index.html` with your real listing URLs.
- Optional: add a custom domain in repo **Settings → Pages** (then update `APP_DOWNLOAD_SIGNUP_WEB_URL` to match).
