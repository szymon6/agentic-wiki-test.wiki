> Move a wiki from the old flat layout to the nested, GitHub-compatible layout.

## Before you start

- The wiki has the old layout if `.wiki/main.md` exists.
- Commit or back up `.wiki/` first. The migration renames and moves every page.

## Steps

1. Update the skills:

   ```sh
   npx skills update
   ```

2. Ask your agent: "Migrate the wiki to the new layout."
3. Review the report of moved and renamed pages.

## What the agent changes

| Before | After |
|---|---|
| Topic pages in the wiki root, in lowercase | Pages in `architecture/<area>/`, named in `Title-Case-With-Hyphens` |
| A `# H1` title on each page | No H1; the filename is the title |
| Links with a folder path | Links by page name, for example [[Wiki Layout]] |
| `main.md` | `wiki.yaml` |
| No fixed pages | Home, Getting Started, Configuration, Glossary and a sidebar |

## Check the result

- Ask the agent to lint the wiki. Every check passes.

---
Source: `skills/update-wiki/SKILL.md`
Updated: 2026-11-29
