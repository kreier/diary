# Vault Structure & Diary Workflow

A diary meant to last **decades** benefits from a simple, predictable directory layout and minimal frontmatter that remains readable as raw text.

## Recommended Folder Hierarchy

```text
content/
├── index.md                      # Landing page (overview, links to decades & recent notes)
├── diary/
│   ├── 2010s/
│   │   ├── 2019/
│   │   │   ├── 2019-12-31.md
│   │   │   └── index.md          # Optional year summary
│   │   └── index.md              # Decade overview
│   └── 2020s/
│       └── 2026/
│           ├── 2026-12-23.md
│           ├── index.md
│           └── attachments/
│               └── 2026-12-23-walk.jpg
├── people/                       # Cross-linked notes for people
├── places/                       # Cities, neighborhoods, trips
├── topics/                       # Recurring themes, projects, books
├── canvases/
│   └── 2026-highlights.canvas    # Visual timeline or trip map
├── bases/
│   └── diary-index.base          # Filterable table/card index of entries
├── templates/                    # Excluded from Quartz via ignorePatterns
│   └── daily-entry.md
└── private/                      # Excluded from Quartz via ignorePatterns
    └── scratch.md
```

### Why Decade → Year → `YYYY-MM-DD.md`?

- **Chronological sorting** works identically in Obsidian, Finder/Explorer, Git, and the Quartz Explorer sidebar.
- **No folder bloat**: each year holds at most 366 files instead of thousands in one directory.
- **Stable URLs**: `2026-12-23.md` never needs to be renamed.

## Frontmatter Schema

Keep frontmatter small and consistent. Quartz 5.5 reads it for titles, dates, tags, descriptions, redirects, short links, and filtering.

```yaml
---
title: "2026-12-23 — Winter Solstice Reflection"
date: 2026-12-23
tags:
  - diary
  - year/2026
  - reflection
aliases:
  - "December 23, 2026"
draft: false
shortlink: false
---
```

Optional personal properties (displayed cleanly via `@quartz-community/note-properties` in Quartz 5.5):

- `mood:` e.g. `calm`, `energized`, `tired`
- `location:` e.g. `"Ho Chi Minh City"`
- `weather:` e.g. `"28°C, sunny"`
- `description:` custom summary used for link previews and `og-image`

## Sample Diary Entry Template

Save this as `content/templates/daily-entry.md`:

````markdown
---
title: "{{date:YYYY-MM-DD}}"
date: "{{date:YYYY-MM-DD}}"
tags:
  - diary
  - year/{{date:YYYY}}
draft: true
---

> [!summary] Snapshot
> Short one-line summary of the day.

## Highlights

- Morning walk near [[Places/Home]].
- Met [[People/Alex]] for coffee.

## Notes

Write freely here. Embed sized photos directly with Obsidian syntax:

![[2026-12-23-walk.jpg|400]]

> [!note]- Extra details (folded callout)
> Folded callouts stay collapsed cleanly on the published Quartz 5.5 page.

## On This Day

- Previous year: [[2025-12-23]]
- Next year: [[2027-12-23]]
````

> **Workflow tip:** Setting `draft: true` in your template ensures new, unfinished entries stay private until you explicitly flip `draft: false` to publish them.

## Obsidian Bases (`.base`) & Canvas (`.canvas`)

Quartz 5.5 renders both **Bases** and **Canvas** files natively—no custom plugins or Dataview workarounds required.

- **Bases (`.base`)**: Create `content/bases/diary-index.base` in Obsidian to browse entries as a table, list, or card view filtered by `tags` containing `diary`, sorted by `date` descending.
- **Canvas (`.canvas`)**: Use canvases for yearly visual timelines, road trips, or family trees. Quartz 5.5 renders them as interactive, pannable, and zoomable pages.

## Cross-Decade Linking

One of the biggest advantages of Obsidian + Quartz over a flat blog is linking across time:

- Add **Previous year / Next year** wikilinks (`[[2025-12-23]]`, `[[2027-12-23]]`) to build an "On This Day" chain across decades.
- Link people (`[[Alex]]`), places (`[[Berlin]]`), and recurring topics (`[[Photography]]`).
- Use the **Backlinks** sidebar and **Graph View** to rediscover every entry mentioning a person or place across decades.

## Privacy Strategy

A diary almost always has entries you do **not** want fully public. Layer your protections:

1. **Never commit sensitive entries** to a public repository: keep truly private journals in a separate local or private-repo Obsidian vault.
2. **Exclude folders** via `ignorePatterns` in `quartz.config.yaml` (e.g., `private`, `templates`, `.obsidian`).
3. **Exclude drafts** using `draft: true` in frontmatter with a filter plugin so unfinished entries never build into `public/`.
4. **Password-protected pages**: Quartz v5 supports encrypting individual pages with a password for semi-private entries you still want to host online.

> **Important:** Anything committed to a *public* GitHub repository is publicly readable in Git history even if Quartz excludes it from the built website.

---

Previous: [Setup Guide](setup.md) · Next: [Quartz 5.5 Configuration](quartz-config.md)
