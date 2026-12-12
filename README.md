# WorkDeck Workspace Template

A Git-backed, Local-First shared workspace template for [WorkDeck](https://github.com/chicogong/workdeck) (`WorkDeck/1`) — works identically whether you're **1 developer + AI agents** or a **multi-person team + AI agents**.

Use this template to share progress, TODOs, inbox ideas, and task deliveries in a Git repository (Private by default) that works seamlessly with:

- **Local tools** (WorkDeck macOS app, Web dashboard, CLI, and `workdeck mcp`) at local disk speed.
- **Cloud agents & teammates** (ChatGPT, Claude, Copilot, PR reviews) via native GitHub access — no custom backend or public tunnel required.
- **Mobile offline capture** via GitHub App Issues (`quick-capture` template + GitHub Actions).

## Quick Start

1. Click **Use this template → Create a new repository** and set visibility to **Private**.
2. Clone it locally as your WorkDeck data directory (for example `~/Github/.workdeck`):

   ```bash
   git clone git@github.com:<your-user>/<your-workdeck-repo>.git ~/Github/.workdeck
   ```

3. Enable the zero-cost local `pre-push` validation hook and verify locally with WorkDeck CLI:

   ```bash
   cd ~/Github/.workdeck
   git config core.hooksPath .githooks
   workdeck --dir . brief
   workdeck --dir . sync auto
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

## Validation & Cost-Saving Tiers

GitHub Actions bills private repositories by the minute (rounded up per run). This template keeps private-repo usage near zero by splitting validation across three tiers:

- **Local daily pushes (`.githooks/pre-push` + `workdeck sync auto`) — 0 Actions minutes**: `workdeck sync auto` validates the entire store locally before committing, and `.githooks/pre-push` blocks tracked runtime files or invalid Markdown on raw `git push`.
- **Team / Cloud Agent PRs (`.github/workflows/validate.yml`) — `pull_request` + `workflow_dispatch` only**: Runs `workdeck --dir . brief` on pull requests (with `cancel-in-progress: true` so rapid pushes never waste minutes) and on manual dispatch. Daily local pushes to the default branch do not trigger CI.
- **Mobile Offline Capture (`.github/workflows/issue-to-workdeck.yml`) — `quick-capture` Issues only**: Opening a `quick-capture` Issue (restricted to repo owners/collaborators) runs `workdeck` CLI, self-validates the store via `workdeck brief`, commits the new `TODO-*` or `IDEA-*` record, replies with its ID, and closes the Issue without triggering a second workflow.

## Privacy & Boundaries

- Keep your instantiated workspace repository **Private**.
- Never commit secrets, API tokens, credentials, or private personal notes.
- Local runtime files (`.workdeck-pending.json`, `.coordinator-chat.lock`, `coordinator-thread`, `catalog-index.json`) are excluded by `.gitignore`.
