# Deployment & Hosting

## Current Workflow in This Repository

At the moment, [.github/workflows/jekyll-gh-pages.yml](../.github/workflows/jekyll-gh-pages.yml) deploys this repository to GitHub Pages using Jekyll via a shared reusable workflow:

```yaml
jobs:
  pages:
    uses: kreier/status-api/.github/workflows/legacy-pages-with-status.yml@main
    with:
      source_path: '.'
      use_jekyll: true
```

Leave that workflow in place while this repository only contains documentation. When you initialize Quartz 5.5 here and want to publish the generated site instead of Jekyll, replace it with the Quartz workflow below.

## GitHub Pages Workflow for Quartz 5.5

Create `.github/workflows/deploy-quartz.yml` (and remove or disable `jekyll-gh-pages.yml` so only one workflow deploys to Pages):

```yaml
name: Deploy Quartz 5.5 to GitHub Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Needed for created-modified-date git history fallback

      - uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Install Quartz plugins from config
        run: npx quartz plugin install --from-config

      - name: Build site
        run: npx quartz build

      - name: Upload Pages artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

In your repository settings on GitHub, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.

> **Note:** `fetch-depth: 0` is important if you use `@quartz-community/created-modified-date` with `git` in its `priority` list.

## Configuring `baseUrl`

Set `configuration.baseUrl` in `quartz.config.yaml` without `https://` and without a trailing slash:

- **GitHub Pages project site**: `username.github.io/diary`
- **GitHub Pages user site**: `username.github.io`
- **Custom domain**: `diary.example.com`

## Alternative Hosting Options

Because Quartz 5.5 builds pure static files into `public/`, you can also host on:

| Platform | Build Command | Output Directory |
| --- | --- | --- |
| **Cloudflare Pages** | `npx quartz plugin install --from-config && npx quartz build` | `public` |
| **Netlify** | `npx quartz plugin install --from-config && npx quartz build` | `public` |
| **Vercel** | `npx quartz plugin install --from-config && npx quartz build` | `public` |

Set Node.js to **22.22+** in the platform's environment settings.

## Long-Term Archival Tips

- **Commit `quartz.lock.json`** so builds remain reproducible across years and CI runs.
- **Avoid proprietary embeds**: prefer standard Markdown, wikilinks, and local image files over third-party hosted widgets that may break.
- **Optimize large photos** before committing (e.g., resizing high-resolution phone photos or using WebP/JPEG) to keep your Git history fast over decades.
- **Back up your vault** independently of GitHub (e.g., encrypted local backup or NAS) — especially for private entries never pushed to a remote.

---

Previous: [Quartz 5.5 Configuration](quartz-config.md) · Back to [README](../README.md)
