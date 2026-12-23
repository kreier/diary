# Setup Guide

This guide walks through setting up a diary workflow using this repository, **Obsidian**, and **Quartz 5.5**.

## Prerequisites

- **Node.js** v22.22 or higher and **npm**
- **Git**
- **Obsidian** (desktop or mobile)

Verify your Node.js version:

```bash
node -v   # should be >= v22.22.0
npm -v
```

## Choosing a Repository Layout

There are two common ways to pair a diary repository with Quartz 5.5:

1. **All-in-one repository (simplest for a single repo)**
   Initialize Quartz 5.5 in this repository so `quartz.config.yaml`, `package.json`, and `content/` live side by side.
2. **Separated vault & Quartz site (cleanest separation of concerns)**
   Keep this repository purely for your Obsidian Markdown notes (and `docs/`), and mount, symlink, or sync it into a separate Quartz repository's `content/` directory.

The rest of these docs assume your diary notes live in `content/` when Quartz builds them.

## 1. Install Quartz 5.5

Clone Quartz and install its dependencies:

```bash
git clone https://github.com/jackyzha0/quartz.git
cd quartz
npm i
npx quartz create
```

During `npx quartz create`, choose whether to start with an empty vault or link/copy an existing folder.

To preview locally at any time:

```bash
npx quartz build --serve
```

Your diary site is served at `http://localhost:8080` and rebuilds automatically as you edit Markdown files in `content/`.

## 2. Open the Diary in Obsidian

1. Open **Obsidian** → **Open folder as vault**.
2. Select your diary folder (either the repository root or `content/`).
3. Configure these recommended Obsidian settings so your notes match Quartz 5.5 cleanly:

| Setting Path | Recommended Value | Why |
| --- | --- | --- |
| **Files & Links → Default location for new notes** | Specified folder (`diary/2020s/2026` or current year) | Keeps root tidy over decades. |
| **Files & Links → New link format** | `Shortest path when possible` | Matches Quartz `links.markdownLinkResolution: shortest`. |
| **Files & Links → Use `[[Wikilinks]]`** | Enabled | Supported natively by `@quartz-community/obsidian-flavored-markdown`. |
| **Files & Links → Default location for new attachments** | `In subfolder under current folder` or `attachments/` | Avoids cluttering note folders with photos. |
| **Core plugins → Daily notes** | Enable; Date format `YYYY-MM-DD` | Gives one-click chronological entries. |
| **Core plugins → Templates** | Enable; Folder `templates/` | Standardizes frontmatter across decades. |

> **Tip:** Put `templates/`, `private/`, and `.obsidian/` in Quartz's `ignorePatterns` so internal Obsidian files and templates are never published.

## 3. Recommended `.gitignore` Additions

The existing `.gitignore` in this repository uses a Python template. When you start using Obsidian and Quartz 5.5 inside the repo, append the following entries:

```gitignore
# Obsidian workspace state (changes constantly, not diary content)
.obsidian/workspace.json
.obsidian/workspace-mobile.json
.obsidian/cache
.trash/

# Quartz 5.5 / Node.js
node_modules/
public/
.quartz-cache/
```

Commit `.obsidian/app.json`, `.obsidian/core-plugins.json`, and templates only if you want identical Obsidian settings across machines; otherwise ignore `.obsidian/` completely.

## 4. Syncing Notes from Obsidian

You have three good options for keeping GitHub updated:

1. **Standard Git / Quartz CLI**
   ```bash
   npx quartz sync
   ```
   > Quartz 5.5 fixes an earlier bug where `npx quartz sync` could delete newly pulled notes added from a second computer.
2. **Obsidian Git** (community plugin)
   Automatically commits and pushes changes on a schedule directly from Obsidian.
3. **Quartz Syncer** (companion Obsidian plugin)
   Lets you selectively publish notes directly from Obsidian to your Quartz repository without running manual Git commands.

---

Next: [Vault Structure & Diary Workflow](structure.md)
