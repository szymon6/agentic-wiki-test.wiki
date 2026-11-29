> The GitHub wiki behavior that fixes the naming, link and image rules of the wiki.

![A page file in a nested folder is pushed to the wiki repository; GitHub serves it at a flat URL built from the filename, resolves links by page name, loads images from the root assets folder and shows the nesting only through the sidebar](assets/github-compatibility-overview.jpg)

## Behavior and rules

| GitHub behavior | Rule in the wiki |
|---|---|
| Page URLs are flat: a file in `architecture/a/b/` is served at `/wiki/<Page-Name>`. | **Every page filename is unique in the whole wiki.** |
| The title comes from the filename; a hyphen shows as a space. | Pages are named `Title-Case-With-Hyphens.md` and have no H1. |
| A link by page name resolves from any folder. A link with a folder path breaks. | **Links carry no folder path**, for example `[[Home]]`. |
| A relative image path resolves from the wiki root, not from the folder of the page. | **Every image path starts at `assets/`.** |
| The automatic page list is flat. | `_Sidebar.md` holds the nested page tree. |
| Only files with a markup extension become pages. | `wiki.yaml` is not shown. |

## Link forms

- By page name: [[Wiki Layout]]
- With other link text: [[the layout page|Wiki Layout]]

**Do not write a link with other link text inside a table.** The `|` ends the table cell.

## Limits

- A wiki has a soft limit of 5,000 files.
- These characters are not allowed in a filename: `\ / : * ? " < > |`

## Key decisions

| Decision | Reason |
|---|---|
| Folders are kept although GitHub ignores them | They give the agent and the sidebar a real structure to follow. |
| One `assets/` folder in the root | It is the only location that every page reaches with the same path. |

## Working on it

- A local Markdown viewer resolves an image from the folder of the page, so a diagram on a nested page does not show there. GitHub is the reference renderer.

## Related

- [[Publish Wiki]] — how the files reach GitHub.

---
Source: `skills/update-wiki/references/github-wiki.md`
Updated: 2026-11-29
