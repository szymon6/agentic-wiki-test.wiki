> Every setting of the wiki skills, with its default.

## Config files

| File | Purpose |
|---|---|
| `.wiki/wiki.yaml` | Settings of the wiki of one project. `update-wiki` creates it. |
| `skills-lock.json` | Lists the installed skills of a project, including the `archify` dependency. The `skills` CLI writes it. |

## Settings

All settings are in `.wiki/wiki.yaml`.

| Setting | Default | Values | Effect |
|---|---|---|---|
| `mode` | `light` | `light`, `standard` | Selects the sections of the wiki. |

### Sections per mode

| Section | `light` | `standard` |
|---|---|---|
| Home, Getting Started, Configuration, Architecture, Glossary | yes | yes |
| API Reference | only if end users call an interface | only if end users call an interface |
| Guides, Contributing | **no** | yes |

**Do not edit `mode` by hand.** Ask the agent to change it, so that it also adds or removes the pages; see [[Update Wiki]].

## Environment variables

The skills read no environment variables.

---
Source: `skills/update-wiki/SKILL.md`, `skills/update-wiki/assets/wiki.yaml`
Updated: 2026-11-29
