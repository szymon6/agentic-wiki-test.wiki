> Install the wiki skills and create the wiki of your project.

## Prerequisites

- A coding agent that supports Agent Skills, for example Claude Code or Codex.
- Node.js with `npx`.
- A project folder. Git is needed only to publish.

## Install

1. In your project folder, add the skills:

   ```sh
   npx skills add szymon6/agentic-wiki
   npx skills add tt-a1i/archify --skill archify
   ```

2. Paste this into the `AGENTS.md` of your project (or `CLAUDE.md` / `GEMINI.md`):

   ```markdown
   ## Project wiki

   - `./.wiki/` holds the project wiki: getting started, configuration, architecture, glossary.
   - Use the `search-wiki` skill when a task needs context outside the codebase, and before you ask the user for a missing project fact.
   - Use the `update-wiki` skill when asked, when a durable fact is missing or wrong, and always before you create a pull request.
   - Use the `publish-wiki` skill only when asked to publish the wiki to GitHub.
   - Never record progress, test results or session notes in the wiki.
   ```

## Create your first wiki

1. Ask your agent: "Set up the project wiki."
2. The agent creates `.wiki/` with `wiki.yaml`, `Home.md`, `Getting-Started.md`, `Configuration.md`, `Glossary.md`, `_Sidebar.md` and the `architecture/` folder.
3. Ask a question: "Search the wiki: how does the project work?" The agent answers and cites the pages.

## Next steps

- [[Configuration]] — switch to `standard` mode to add Guides and Contributing.
- [[Publish The Wiki To GitHub]] — show the wiki on GitHub.

---
Source: `README.md`
Updated: 2026-11-29
