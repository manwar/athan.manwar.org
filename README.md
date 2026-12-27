# Athan website

Site for **Athan**, an Android prayer times and alerts app.

Live at <https://athan.manwar.org> · [Get the app](https://play.google.com/store/apps/details?id=org.manwar.athanapp)

## Files

| File | Purpose |
|---|---|
| `index.html` | Home page: features, how it works, prayers |
| `privacy.html` | Privacy policy |
| `style.css` | Shared styles |
| `images/` | App screenshots |
| `CNAME` | Custom domain for GitHub Pages |
| `.nojekyll` | Serves the files as they are |

Plain HTML and CSS with a little inline JavaScript. No build step.

## Hosting

- **GitHub:** Settings > Pages, deploy from `main`, `/ (root)`, custom domain
  `athan.manwar.org`, Enforce HTTPS.
- **Cloudflare DNS:** `CNAME` record `athan` pointing to `manwar.github.io`,
  set to **DNS only**.
