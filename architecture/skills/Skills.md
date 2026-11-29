> The three Agent Skills, their files and what each one may change.

![The skills folder holds search-wiki, publish-wiki and update-wiki; update-wiki also has a references folder with the rules and an assets folder with the page templates](assets/skills-overview.jpg)

## The skills

| Skill | Access to `.wiki/` | Access to GitHub | Page |
|---|---|---|---|
| `search-wiki` | Read | None | [[Search Wiki]] |
| `update-wiki` | Read and write | None | [[Update Wiki]] |
| `publish-wiki` | Read | Push to the wiki repository | [[Publish Wiki]] |

## Files

| Path | Role |
|---|---|
| `skills/<skill>/SKILL.md` | The trigger description and the workflow of the skill. |
| `skills/update-wiki/references/` | Rules that the agent loads on demand: writing rules, sections, GitHub behavior. |
| `skills/update-wiki/assets/` | Templates that the agent copies: `wiki.yaml`, `Home.md`, `_Sidebar.md`, `_Footer.md`. |

## Key decisions

| Decision | Reason |
|---|---|
| Each skill folder is self-contained | The `skills` CLI installs folders one by one; a file path into another skill would break. |
| Skills refer to each other by name | The agent resolves the name; the folder location differs per agent. |
| Rules live in `references/`, not in `SKILL.md` | The agent loads `SKILL.md` on every use; long rules load only when needed. |

## Working on it

- The `description` line in the front matter of `SKILL.md` decides when an agent starts the skill. Change it with care.
- A rule that two skills need is written in both, in the same words.

## Related

- [[Architecture]] — how the skills connect to the wiki and to GitHub.

---
Source: `skills/`
Updated: 2026-11-29
