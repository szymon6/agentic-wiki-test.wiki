> Set up a dev environment and submit a change to the wiki skills.

## Dev setup

1. Clone the repository.
2. Create a test project folder.
3. Copy or symlink each folder of `skills/` into the skills folder of your agent in the test project, for example `.claude/skills/` for Claude Code.
4. Install the diagram dependency in the test project:

   ```sh
   npx skills add tt-a1i/archify --skill archify
   ```

## Test a change

The project has no automated tests. Test by use:

1. In the test project, ask the agent to set up the wiki in `standard` mode.
2. Ask the agent to lint the wiki. **Every lint command must print nothing.**
3. Publish the wiki to a public test repository and open it on GitHub.
4. Check the sidebar, the links between pages and the diagrams.

## Code style

- The skills are Markdown. Follow the writing rules in `skills/update-wiki/references/maintenance.md`.
- **Keep each skill folder self-contained.** A skill refers to another skill by name only, never by file path.
- Keep `SKILL.md` short. Put detail into `references/` and templates into `assets/`.
- Shell commands in a skill must run on macOS and Linux.

## Submit a pull request

1. Create a branch.
2. Make the change and test it as described above.
3. Ask the agent to run `update-wiki`; commit any wiki edits with the change.
4. Open the pull request and state what you tested.

---
Source: `skills/`, `README.md`
Updated: 2026-11-29
