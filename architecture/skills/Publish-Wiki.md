> How `publish-wiki` copies `.wiki/` to the GitHub wiki of the repository.

![publish-wiki lints the wiki, scans it for secrets, clones the wiki repository, mirrors .wiki/ into the clone, asks the user to confirm, then pushes to the master branch](assets/publish-wiki-overview.jpg)

## How it works

1. **Lint.** A duplicate filename, a link with a folder path or a wrong image path breaks the page on GitHub.
2. **Scan for secrets.** The skill stops when a page holds a credential.
3. **Clone** `<repo>.wiki.git` to a temporary folder.
4. **Mirror** `.wiki/` into the clone with `rsync --delete`.
5. **Confirm.** The user sees the target repository, its visibility and every changed or deleted file.
6. **Push** to `master`.

## Rules

- **It runs only when the user asks.**
- **It never force-pushes.** A rejected push restarts from the clone.
- **It overwrites the GitHub wiki.** Pages made on GitHub that are not in `.wiki/` are removed.

## Key decisions

| Decision | Reason |
|---|---|
| A mirror, not a merge | `.wiki/` is the single source of truth; two-way sync would need conflict handling. |
| The skill does not create the wiki repository | GitHub creates it only when a first page is saved in the browser. |
| Confirmation before every push | A wiki is visible to everyone who can see the repository. |

## Working on it

- GitHub renders only the `master` branch of a wiki repository.
- A free GitHub plan has wikis on public repositories only.

## Related

- [[Publish The Wiki To GitHub]] — the steps for the user.
- [[GitHub Compatibility]] — why the files need no conversion.

---
Source: `skills/publish-wiki/SKILL.md`
Updated: 2026-11-29
