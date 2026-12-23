# Quartz 5.5 Configuration

Quartz v5 replaced the TypeScript configuration (`quartz.config.ts`) from v4 with a YAML configuration file (**`quartz.config.yaml`**) backed by JSON Schema validation, and moved nearly every feature into standalone **`@quartz-community/*`** plugins.

## Example `quartz.config.yaml` for a Diary

```yaml
# yaml-language-server: $schema=./quartz/plugins/quartz-plugins.schema.json
configuration:
  pageTitle: "Diary"
  pageTitleSuffix: " · Personal Archive"
  enableSPA: true
  enablePopovers: true
  analytics: null
  locale: en-US
  # Set to your actual domain or GitHub Pages subpath (no https://, no trailing slash)
  baseUrl: username.github.io/diary
  ignorePatterns:
    - private
    - templates
    - .obsidian
    - "**/._*"
  links:
    # Matches Obsidian's "Shortest path when possible" setting
    markdownLinkResolution: shortest

plugins:
  # --- Content transformers ---
  - source: "@quartz-community/created-modified-date"
    enabled: true
    options:
      defaultDateType: created
      priority: ["frontmatter", "git", "filesystem"]
    order: 10

  - source: "@quartz-community/syntax-highlighting"
    enabled: true
    options:
      theme:
        light: github-light
        dark: github-dark
      keepBackground: false
    order: 20

  - source: "@quartz-community/github-flavored-markdown"
    enabled: true
    order: 30

  # Essential for Obsidian wikilinks, callouts, highlights, tags, embeds, .canvas, and .base
  - source: "@quartz-community/obsidian-flavored-markdown"
    enabled: true
    options:
      enableInHtmlEmbed: false
      enableCheckbox: true
    order: 40

  - source: "@quartz-community/table-of-contents"
    enabled: true
    order: 50

  - source: "@quartz-community/description"
    enabled: true
    order: 70

  - source: "@quartz-community/latex"
    enabled: true
    options:
      renderEngine: katex
    order: 80

  # --- UI / layout plugins ---
  - source: "@quartz-community/explorer"
    enabled: true
    options:
      title: "Archive"
      folderClickBehavior: "link"
      folderDefaultState: "collapsed"
      useSavedState: true
    layout:
      position: left
      priority: 50

  - source: "@quartz-community/search"
    enabled: true
    layout:
      position: left
      priority: 20

  - source: "@quartz-community/backlinks"
    enabled: true
    options:
      hideWhenEmpty: true
    layout:
      position: right
      priority: 30

  - source: "@quartz-community/graph"
    enabled: true
    layout:
      position: right
      priority: 10

  - source: "@quartz-community/note-properties"
    enabled: true
    options:
      maxValueHeight: 4
    layout:
      position: beforeBody
      priority: 10

  # --- Emitters & link helpers ---
  - source: "@quartz-community/alias-redirects"
    enabled: true

  - source: "@quartz-community/og-image"
    enabled: true
    options:
      # Optional: use jpeg for platforms that do not accept WebP previews
      imageFormat: jpeg
```

> **Tip:** `defaultDateType: created` with `priority: ["frontmatter", "git", "filesystem"]` is usually better for a diary than `modified`, so fixing a typo in a 2015 entry doesn't make it appear as written today.

## Managing Plugins with the CLI

Quartz v5 manages plugins from the command line, updating `quartz.config.yaml` and pinning versions in `quartz.lock.json`:

```bash
# Add a community plugin
npx quartz plugin add @quartz-community/explorer
npx quartz plugin add @quartz-community/backlinks
npx quartz plugin add @quartz-community/search
npx quartz plugin add @quartz-community/graph

# Restore all plugins listed in quartz.config.yaml (used on fresh clones and CI)
npx quartz plugin install --from-config
```

You can also layer configuration presets with `extends:` in `quartz.config.yaml` to inherit defaults and keep your overrides small.

## Quartz 5.5 Features Helpful for a Diary

Quartz **v5.5.0** includes several updates that directly improve a large, photo-rich, multi-decade diary:

- **Opt-in short links (`short-permalinks`)**: Add `shortlink: true` to a note's frontmatter to generate a `/s/<id>` URL and a "Copy short link" button—handy for sharing a single diary entry cleanly.
- **Faster social previews (`og-image` v1.3.0)**: Generates social images in parallel (~3.5× faster on large sites) and adds `imageFormat: jpeg` for platforms that reject WebP.
- **Resilient redirects (`alias-redirects` v1.0.7)**: Skips alias filenames that are too long with a warning instead of failing the build, and skips filtered/draft notes while serving locally.
- **Improved sidebar (`explorer` v1.2.6)**: Fixes mobile explorer flashing open on page load, and properly expands the folder containing the active entry even when it uses a custom permalink.
- **Cleaner metadata (`note-properties` v1.3.0)**: Long tags wrap inside their pill instead of overflowing horizontally, and `maxValueHeight` keeps long property values compact.
- **Media & callout fixes**: Image resize syntax (`![[image.png|200]]`) keeps its width when themes are enabled, and folded callouts collapse accurately to their title height.
- **Safer syncing**: Fixes an issue where `npx quartz sync` could delete newly pulled notes added from another device.

---

Previous: [Vault Structure & Diary Workflow](structure.md) · Next: [Deployment & Hosting](deployment.md)
