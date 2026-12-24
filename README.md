# Diary

![GitHub License](https://img.shields.io/github/license/kreier/diary)
![GitHub Release](https://img.shields.io/github/v/release/kreier/diary)

Use simple, future-proof Markdown files to keep a personal diary spanning decades—authored in [Obsidian](https://obsidian.md/) and published as a fast static website with [Quartz 5.5](https://quartz.jzhao.xyz/).

> **Why this combination?**
> - **Plain Markdown + Git** stay readable and portable for decades, long after any single app disappears.
> - **Obsidian** provides a comfortable daily writing environment with wikilinks, Daily Notes, templates, **Canvas**, and **Bases**.
> - **Quartz 5.5** turns the vault directly into a searchable, linked static site with native support for Obsidian-flavored Markdown, `.canvas` boards, `.base` views, YAML configuration (`quartz.config.yaml`), and modular plugins.

## How It Fits Together

```mermaid
flowchart LR
    A["Obsidian Vault<br/>(Markdown, .base, .canvas, images)"] -->|Edit & commit / sync| B["Git Repository<br/>(diary)"]
    B -->|content/| C["Quartz 5.5 Build<br/>(quartz.config.yaml + plugins)"]
    C -->|Static HTML/CSS/JS| D["GitHub Pages /<br/>Cloudflare Pages / Netlify"]
    E["Private Notes<br/>(private/, draft: true)"] -.->|Excluded via<br/>ignorePatterns & filters| C
```

## Documentation

| Guide | What it covers |
| --- | --- |
| [Setup Guide](docs/setup.md) | Prerequisites, installing Quartz 5.5, opening the diary as an Obsidian vault, `.gitignore`, syncing, and local preview. |
| [Vault Structure & Diary Workflow](docs/structure.md) | Decade/year folder layout, frontmatter schema, templates, **Bases** (`.base`), **Canvas** (`.canvas`), cross-decade linking, and privacy options. |
| [Quartz 5.5 Configuration](docs/quartz-config.md) | Annotated `quartz.config.yaml`, recommended `@quartz-community/*` plugins, CLI plugin management, and Quartz 5.5 features useful for a diary. |
| [Deployment & Hosting](docs/deployment.md) | Keeping or migrating off the current Jekyll workflow, GitHub Pages workflow for Quartz 5.5, `baseUrl`, alternative hosts, and long-term archival tips. |

## Quick Start

1. Install **Node.js ≥ 22.22**, **npm**, **Git**, and **Obsidian**.
2. Clone Quartz 5.5 and install dependencies:
   ```bash
   git clone https://github.com/jackyzha0/quartz.git
   cd quartz
   npm i
   npx quartz create
   ```
3. Point Obsidian at your diary folder (or this repository's `content/` directory) and follow the [Setup Guide](docs/setup.md).
4. Configure plugins and site options in `quartz.config.yaml` using the [Quartz 5.5 Configuration](docs/quartz-config.md) guide.
5. Preview locally:
   ```bash
   npx quartz build --serve
   ```
   Open `http://localhost:8080` to browse your diary.

## Starter Files Included

- [`quartz.config.yaml`](quartz.config.yaml) — Ready-to-customize Quartz 5.5 configuration with Obsidian-flavored Markdown, Explorer, Search, Backlinks, Graph, Note Properties, Alias Redirects, and JPEG `og-image` settings.
- [`content/index.md`](content/index.md) — Sample landing page linking to the diary entry, Base, and Canvas.
- [`content/diary/2020s/2026/2026-12-23.md`](content/diary/2020s/2026/2026-12-23.md) — Sample diary entry showing frontmatter, callouts, wikilinks, and "On This Day" links.
- [`content/templates/daily-entry.md`](content/templates/daily-entry.md) — Obsidian daily entry template (ignored by Quartz via `ignorePatterns`).
- [`content/bases/diary-index.base`](content/bases/diary-index.base) — Sample Obsidian Base table view sorted newest first.
- [`content/canvases/2026-highlights.canvas`](content/canvases/2026-highlights.canvas) — Sample Obsidian Canvas timeline board.
- `content/private/` — Placeholder folder ignored by both Git (`.gitignore`) and Quartz (`ignorePatterns`).

## Current Repository Status

Release **0.1.0** provides the full documentation and starter vault files for Obsidian + Quartz 5.5. The existing GitHub Pages workflow ([.github/workflows/jekyll-gh-pages.yml](.github/workflows/jekyll-gh-pages.yml)) still builds with Jekyll via `kreier/status-api`; see [Deployment & Hosting](docs/deployment.md) for how to transition to Quartz 5.5 when you are ready to publish.

See [CHANGELOG.md](CHANGELOG.md) for release notes.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
