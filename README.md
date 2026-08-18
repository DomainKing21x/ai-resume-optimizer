# ai-resume-optimizer

The **Nexus** page is a mobile-first hub for the AI Resume Optimizer — a single-file, offline-capable landing page you can open from anywhere (including your phone at work).

## View it on your phone

There are three ways, easiest first:

### 1. GitHub Pages (recommended)

Once this branch is merged to `main`, the included workflow at
`.github/workflows/pages.yml` will publish the site automatically.

To enable it (one-time, from your phone browser is fine):

1. Open your repo on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Wait ~30 seconds for the first deploy, then visit:
   `https://<your-github-username>.github.io/ai-resume-optimizer/`

### 2. Preview the raw file (no setup)

Open this URL on your phone (works before Pages is enabled):

`https://raw.githack.com/<your-github-username>/ai-resume-optimizer/main/index.html`

(Replace `main` with the branch name if you're previewing this PR.)

### 3. Local

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## What's in the page

- Mobile-first, safe-area aware layout (iOS notch / Android gesture bar)
- Dark & light mode (follows system)
- Sticky app bar, bottom tab bar, hero card, tools grid, stats, and recent activity
- Zero dependencies — everything is inlined in one `index.html`
- Works offline once loaded

## File map

- `index.html` — the entire Nexus page (HTML + CSS + JS in one file)
- `.github/workflows/pages.yml` — auto-deploys to GitHub Pages
- `.nojekyll` — tells Pages to serve files as-is (no Jekyll processing)
