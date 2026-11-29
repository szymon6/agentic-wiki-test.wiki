> The three skills that the project exposes to a coding agent.

| Skill | Runs when | Result |
|---|---|---|
| `search-wiki` | You ask a wiki question, a task needs context outside the code, or the agent is about to ask you for a project fact. | An answer that cites the wiki pages. **Changes nothing.** |
| `update-wiki` | You ask to create, update, migrate or audit the wiki; a durable fact is missing or wrong; **always before a pull request**. | New or changed pages in `.wiki/`, and a report of them. |
| `publish-wiki` | **Only when you ask** to publish the wiki to GitHub. | `.wiki/` pushed to `<repo>.wiki.git`, after your confirmation. |

## Example requests

| You say | Skill |
|---|---|
| "Search the wiki: which database do we use?" | `search-wiki` |
| "Set up the project wiki." | `update-wiki` |
| "Switch the wiki to standard mode." | `update-wiki` |
| "Lint the wiki." | `update-wiki` |
| "Publish the wiki to GitHub." | `publish-wiki` |

How each skill works: [[Search Wiki]], [[Update Wiki]], [[Publish Wiki]].

---
Source: `skills/*/SKILL.md`
Updated: 2026-11-29
