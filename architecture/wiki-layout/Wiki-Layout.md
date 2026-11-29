> The sections, the nesting and the naming of the `.wiki/` folder.

![The .wiki folder holds wiki.yaml, the navigation files Home, _Sidebar and _Footer, the section pages, a guides folder, a nested architecture folder and one assets folder for all diagrams](assets/wiki-layout-overview.jpg)

## Sections

| Section | File | `light` | `standard` |
|---|---|---|---|
| Home | `Home.md` | yes | yes |
| Getting Started | `Getting-Started.md` | yes | yes |
| Guides | `guides/Guides.md` + task pages | **no** | yes |
| Configuration | `Configuration.md` | yes | yes |
| Architecture | `architecture/Architecture.md` + nested pages | yes | yes |
| Glossary | `Glossary.md` | yes | yes |
| API Reference | `API-Reference.md` | only if end users call an interface | only if end users call an interface |
| Contributing | `Contributing.md` | **no** | yes |

## Nesting

- Architecture is the deepest section: one folder per area, then per sub-area.
- A folder exists only when a page has child pages.
- Each folder has one index page, named after the folder, that links to the child pages.

## Naming

| Item | Rule | Example |
|---|---|---|
| Page file | `Title-Case-With-Hyphens.md`; the filename is the title | `Wiki-Layout.md` |
| Folder | lowercase kebab-case | `wiki-layout/` |
| Diagram | lowercase kebab-case, in `assets/` | `assets/wiki-layout-overview.jpg` |

## Navigation files

| File | Role |
|---|---|
| `Home.md` | Links to the section pages. |
| `_Sidebar.md` | Nested list of every page. |
| `_Footer.md` | One line that says where to edit the wiki. |
| `wiki.yaml` | Settings; not a page. |

## Pages

| Page | Covers |
|---|---|
| [[GitHub Compatibility]] | The GitHub behavior that fixes the naming, link and image rules. |

## Related

- [[Configuration]] — the `mode` setting.

---
Source: `skills/update-wiki/references/sections.md`, `skills/update-wiki/references/maintenance.md`
Updated: 2026-11-29
