# Raymond Blythe — Home Lab & Network Builds

A Jekyll site (Minimal Mistakes theme, dark skin) published with GitHub Pages.
Build logs for a pfSense home network and a Linux home lab.

Live site (once published): https://funkypenquin.github.io

## Publishing (one-time setup)

1. On GitHub, create a **public** repository named exactly
   **`funkypenquin.github.io`** — no README, no .gitignore, no license.
2. Upload **the contents of this folder** (not the folder itself) to the
   repo's `main` branch: `_config.yml`, `Gemfile`, `index.html`, `README.md`,
   and the `_data`, `_pages`, and `_posts` folders.
3. In the repo, go to **Settings → Pages → Build and deployment** and set
   **Source: Deploy from a branch**, branch **`main`**, folder **`/ (root)`**.
   Save.
4. Wait a few minutes, then open https://funkypenquin.github.io
   If it 404s at first, give the first build up to 10 minutes and check the
   repo's **Actions** tab for a green "pages build and deployment" run.

No GitHub Actions workflow or local Ruby install is needed — GitHub Pages
builds this theme natively.

## Adding a post

Create a Markdown file in `_posts/` named `YYYY-MM-DD-short-title.md` with
the same front matter as the existing posts (title, date, categories, tags),
write the build log, commit, and push. GitHub rebuilds the site on its own.

## Safety checklist before publishing anything

- No public IP addresses, credentials, API keys, or account numbers in
  text or screenshots
- Blur serial numbers and MAC addresses in photos if they bother you
- Configs are fine to share after removing secrets
