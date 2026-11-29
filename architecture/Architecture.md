> How the three skills, the `.wiki/` folder and the GitHub wiki fit together.

![A coding agent runs three skills: search-wiki reads .wiki/, update-wiki writes .wiki/ and uses archify for diagrams, publish-wiki pushes .wiki/ to the GitHub wiki repository](assets/architecture-overview.jpg)

## How it works

- The project ships **instructions, not code**. Each skill is a Markdown file that a coding agent follows.
- `.wiki/` in the project repository is the single source of truth.
- `update-wiki` is the only skill that writes pages. `search-wiki` only reads. `publish-wiki` only copies.
- The GitHub wiki is a one-way copy of `.wiki/`.

## Areas

| Area | Covers |
|---|---|
| [[Skills]] | The three skills, their files and what each may change. |
| [[Wiki Layout]] | The sections, the nesting and the naming of the wiki. |

## Key decisions

| Decision | Reason |
|---|---|
| Skills only, no plugin wrapper | One install path that works in every agent with Agent Skills. |
| The wiki lives in the project repository | Wiki edits are reviewed and merged with the code change. |
| Publishing is a separate skill | A push to GitHub is outward-facing; it runs only on request. |
| The layout is GitHub-compatible as written | No build or conversion step can drift from the source. |

## Related

- [[API Reference]] — when each skill runs.

---
Source: `skills/`, `README.md`
Updated: 2026-11-29
