> The steps that take a new fact to a finished, linked wiki page.

![A fact passes the necessity check, gets a section and a page, is written with a summary and, on Architecture pages, an archify diagram, then the sidebar is updated and the change is reported; a fact that fails the check is dropped](assets/recording-knowledge-overview.jpg)

## Steps

1. **Check necessity.** The fact must be durable, likely to affect future work, and missing or wrong in the wiki. Otherwise nothing is written.
2. **Pick the section.** Most project and environment knowledge belongs to Architecture.
3. **Find the page.** An existing page on the topic is updated in place. A new page gets a unique filename and a folder for its area.
4. **Write the facts.** The page starts with a one-line summary. An Architecture page gets a diagram right after it.
5. **Update navigation.** The page is added to `_Sidebar.md` and to its folder index page.
6. **Report** the created and changed pages.

## What is never recorded

- Progress reports and completed work.
- Test results and command transcripts.
- The story of how a fact was found.

## Diagrams

- **Every Architecture page has one diagram.** Pages of the other sections have none.
- The `archify` skill draws the diagram; it is exported as JPG to `.wiki/assets/`.
- The alt text names the main parts, so an agent understands the diagram without the image.
- Mermaid, ASCII art and inline SVG are not used; SVG markup fills the context of the reader.

## Key decisions

| Decision | Reason |
|---|---|
| The necessity check comes first | A wiki that records everything becomes a worklog and stops being read. |
| Obsolete facts are replaced, not kept | Readers need the current rule, not its history. |

## Related

- [[Update Wiki]] — the other jobs of the skill.
- [[GitHub Compatibility]] — the naming and linking rules for a new page.

---
Source: `skills/update-wiki/SKILL.md`, `skills/update-wiki/references/maintenance.md`
Updated: 2026-11-29
