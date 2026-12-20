# WorkDeck Workspace Template

Give people and coding agents a shared Markdown queue in a private Git repository. [WorkDeck](https://products.aimake.cc/workdeck/) runs locally on macOS and Linux. Use the same workspace with the CLI, desktop app or an MCP client.

[Create a workspace](https://github.com/chicogong/workdeck-workspace-template/generate) · [CLI and source](https://github.com/chicogong/workdeck) · [Ask a question](https://github.com/chicogong/workdeck/discussions)

## Try it locally

Install the stable CLI and try a disposable example. This does not require a GitHub account, a cloud service or an AI API key.

```sh
npm install -g workdeck@latest
workdeck --version
demo=$(mktemp -d)
workdeck --dir "$demo" init
workdeck --dir "$demo" inbox add --actor human --body "Check the release notes before shipping"
workdeck --dir "$demo" brief
```

The brief should show one inbox item. You can delete the temporary directory when finished.

## Start a shared workspace

1. Select **Use this template → Create a new repository**. Choose **Private** before entering any team data.
2. Clone the new repository into an unused directory. Replace OWNER and REPO with your own values. Keep an existing WorkDeck data directory intact.

   ```sh
   git clone https://github.com/OWNER/REPO.git workdeck-data
   cd workdeck-data
   git config core.hooksPath .githooks
   workdeck --dir . brief
   ```

3. Capture an idea and inspect the local change. Run the sync command only when you want to push to your own repository.

   ```sh
   workdeck --dir . inbox add --actor human --body "Check a teammate can read this"
   git status --short
   workdeck --dir . sync auto
   ```

4. Optionally point an MCP client at the absolute path to your clone.

   ```json
   {
     "mcpServers": {
       "workdeck": {
         "command": "workdeck",
         "args": ["--dir", "/path/to/workdeck-data", "mcp"]
       }
     }
   }
   ```

## Validation & Cost-Saving Tiers

Local validation does not use GitHub Actions minutes. Optional workflows can consume your repository’s Actions allowance. Both workflows pin WorkDeck 1.4.0 for reproducible installs.

- **Local daily pushes (`.githooks/pre-push` + `workdeck sync auto`) — 0 Actions minutes**: `workdeck sync auto` validates the entire store locally before committing, and `.githooks/pre-push` blocks tracked runtime files or invalid Markdown on raw `git push`.
- **Team / Cloud Agent PRs (`.github/workflows/validate.yml`) — `pull_request` + `workflow_dispatch` only**: Runs `workdeck --dir . brief` on pull requests (with `cancel-in-progress: true` so rapid pushes never waste minutes) and on manual dispatch. Daily local pushes to the default branch do not trigger CI.
- **Mobile Issue Capture (`.github/workflows/issue-to-workdeck.yml`) — `quick-capture` Issues only**: Opening a `quick-capture` Issue (restricted to repo owners/collaborators) runs `workdeck` CLI, self-validates the store via `workdeck brief`, commits the new `TODO-*` or `IDEA-*` record, replies with its ID, and closes the Issue without triggering a second workflow.

## Privacy & Boundaries

- Keep your instantiated workspace repository **Private**.
- Never commit secrets, API tokens, credentials, or private personal notes.
- Local runtime files (`.workdeck-pending.json`, `.coordinator-chat.lock`, `coordinator-thread`, `catalog-index.json`) are excluded by `.gitignore`.
