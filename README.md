# WorkDeck Workspace Template

A GitHub-backed, Local-First workspace template for [WorkDeck](https://github.com/chicogong/workdeck) (`WorkDeck/1`).

Use this template to keep your daily dev TODOs, inbox ideas, and AI agent tasks in a **private GitHub repository** that works seamlessly with:

- **Local tools** (WorkDeck macOS app, CLI, and `workdeck mcp` for Cursor / Claude Desktop / Codex / agy) at local disk speed.
- **Cloud agents & collaborators** (ChatGPT, Claude, Copilot Coding Agent, PR reviews) via native GitHub access — no custom cloud server or public tunnel required.
- **Mobile offline capture** via GitHub App Issues (`quick-capture` template + GitHub Actions).

## Quick Start

1. Click **Use this template → Create a new repository** and set visibility to **Private**.
2. Clone it locally as your WorkDeck data directory (for example `~/Github/.workdeck`):

   ```bash
   git clone git@github.com:<your-user>/<your-workdeck-repo>.git ~/Github/.workdeck
   ```

3. Verify locally with WorkDeck CLI:

   ```bash
   workdeck --dir ~/Github/.workdeck brief
   workdeck --dir ~/Github/.workdeck sync status
   ```

4. Connect local MCP clients (Cursor / Claude Desktop):

   ```json
   {
     "mcpServers": {
       "workdeck": {
         "command": "workdeck",
         "args": ["--dir", "/path/to/.workdeck", "mcp"]
       }
     }
   }
   ```

## Included Workflows

- **Protocol Gate (`.github/workflows/validate.yml`)**: Runs `workdeck --dir . brief` on pushes and PRs so cloud agents or manual edits can never break the workspace schema, and blocks accidental commits of local runtime/lock files.
- **Mobile Quick Capture (`.github/workflows/issue-to-workdeck.yml`)**: Opening a `quick-capture` Issue (restricted to repo owners/collaborators) runs `workdeck` CLI, validates the store, commits the new `TODO-*` or `IDEA-*` record, replies with its ID, and closes the Issue.

## Privacy & Boundaries

- Keep your instantiated workspace repository **Private**.
- Never commit secrets, API tokens, credentials, or private personal notes.
- Local runtime files (`.workdeck-pending.json`, `.coordinator-chat.lock`, `coordinator-thread`, `catalog-index.json`) are excluded by `.gitignore`.
