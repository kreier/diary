# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - 2026-12-23

### Added
- Comprehensive documentation for using this repository as a multi-decade diary with **Obsidian** and **Quartz 5.5**:
  - `README.md` with architecture overview and quick-start guide
  - `docs/setup.md` for prerequisites, Obsidian settings, syncing, and local preview
  - `docs/structure.md` for decade/year vault layout, frontmatter, templates, Bases, Canvas, and privacy
  - `docs/quartz-config.md` for `quartz.config.yaml`, `@quartz-community/*` plugins, and Quartz 5.5 features
  - `docs/deployment.md` for migrating from the existing Jekyll workflow to Quartz 5.5 on GitHub Pages and alternative hosts
- Starter Quartz 5.5 configuration (`quartz.config.yaml`).
- Sample Obsidian starter vault under `content/`:
  - `content/index.md`
  - `content/diary/2020s/2026/2026-12-23.md`
  - `content/templates/daily-entry.md`
  - `content/bases/diary-index.base`
  - `content/canvases/2026-highlights.canvas`
  - `content/private/.gitkeep`

### Changed
- Updated `.gitignore` with Obsidian workspace/cache rules, Quartz 5.5 / Node.js build outputs (`node_modules/`, `public/`, `.quartz-cache/`), and `content/private/*` exclusion.
