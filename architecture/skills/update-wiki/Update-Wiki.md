> How `update-wiki` sets up, changes, migrates and lints the wiki.

![update-wiki reads the mode from wiki.yaml and then does one of four jobs: set up the section pages, record knowledge, change the mode, or lint; every job ends with an updated sidebar and a report](assets/update-wiki-overview.jpg)

## Jobs

| Job | Starts when | Does |
|---|---|---|
| Set up | `.wiki/wiki.yaml` is missing | Creates `wiki.yaml`, the section pages of the mode, `Home.md`, `_Sidebar.md` and `_Footer.md`. |
| Record knowledge | A durable fact is missing or wrong | Finds the section and the page, writes the fact, updates the navigation. See [[Recording Knowledge]]. |
| Change the mode | The user asks | `light` to `standard` adds Guides and Contributing. The reverse deletes them, **after the user confirms**. |
| Migrate | `.wiki/main.md` exists | Moves an old flat wiki into the nested layout. |
| Lint | The user asks for an audit | Runs the lint commands and fixes the failures. |

## Rules

- **The skill runs before every pull request.** The check is mandatory; a wiki change is not.
- **The skill never publishes.** See [[Publish Wiki]].
- Section pages are written from real project facts. A placeholder page is not allowed.

## Key decisions

| Decision | Reason |
|---|---|
| The default mode is `light` | Most projects need the reference sections; Guides and Contributing cost upkeep. |
| The lint is a list of shell commands | Each check gives the same result on every run and prints nothing when it passes. |
| The sidebar is rewritten on every page change | It is the only place where the nesting shows on GitHub. |

## Pages

| Page | Covers |
|---|---|
| [[Recording Knowledge]] | The steps from a new fact to a finished page. |

## Related

- [[Wiki Layout]] — the structure that the skill maintains.
- [[Configuration]] — the `mode` setting.

---
Source: `skills/update-wiki/SKILL.md`
Updated: 2026-11-29
