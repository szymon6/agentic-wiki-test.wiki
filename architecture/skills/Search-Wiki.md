> How `search-wiki` finds an answer in the wiki without changing it.

![search-wiki builds the page map from the sidebar and the page summaries, picks candidate pages, runs a text search, reads the pages and answers with citations; a missing answer is reported, not recorded](assets/search-wiki-overview.jpg)

## How it works

1. **Build the page map.** The skill reads `_Sidebar.md` for the page tree and the first `> ` line of every page for its summary.
2. **Pick candidates.** It selects the section that fits the question, then the pages whose summaries match.
3. **Search the text.** A case-insensitive search over `.wiki/` catches facts that the summaries do not mention.
4. **Answer with citations.** Each supporting page is cited by its file path.

## Rules

- **The skill is read-only.** It never creates or changes a page.
- A missing answer is stated. It is recorded only if it passes the necessity check of [[Recording Knowledge]].
- When pages disagree, the skill shows the conflict and the `Updated:` dates. It does not pick one silently.

## Key decisions

| Decision | Reason |
|---|---|
| No stored index | The map is built from the pages themselves, so it cannot go stale. |
| Summary line on every page | One `grep` gives the agent the whole wiki in a few lines. |
| The wiki is not read for routine work | Reading it costs context; it is consulted only when relevant. |

## Related

- [[Wiki Layout]] — the structure that the page map reflects.

---
Source: `skills/search-wiki/SKILL.md`
Updated: 2026-11-29
