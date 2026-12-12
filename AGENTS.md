# WorkDeck Workspace Agent Rules

This repository is a Git-backed [WorkDeck](https://github.com/chicogong/workdeck) shared workspace (`WorkDeck/1`) for humans and AI agents (whether 1 human + AI or a multi-person team + AI).
Keep private team/personal workspaces **Private**. Never commit secrets, API keys, credentials, or private personal notes.

## Hard Rules

1. **CLI-only writes**: Always create or update records in `inbox/`, `todos/`, `tasks/`, and `catalog/` through the `workdeck` CLI (`workdeck --dir . ...`) or `workdeck mcp`. Never hand-create or rename Markdown files inside those directories — invalid IDs (anything other than `^(IDEA|TASK|CARD|LINK|TODO|AGENT)-[0-9a-f]{16}$`) break the CLI and desktop app.
2. **Tag the source (`--actor`)**: Always pass `--actor <source>` so every teammate and AI action stays traceable:
   - `cursor`, `chatgpt`, `agy`, `gemini`, `claude`, `codex`, `copilot`, `github-issue`, `human`, or teammate handle
3. **Priority, product & suggestions**:
   - Priority scale: `P0` (urgent), `P1` (high), `P2` (normal, default), `P3` (optimization), `P4` (backlog).
   - For `todo.add` and `inbox add`: pass `--priority` and `--product` when known, and prefix `--title` with `[P1][product] Short title` (omit `[product]` if general).
   - External or cloud-agent proposals should enter as `workdeck suggestion add --reporter <name> --body ...` so humans can adopt or decline cleanly.
4. **Attachment guardrail (`attachments/`)**:
   - Store lightweight review screenshots under `attachments/` (recommended `< 1 MiB`, hard auto-sync limit `5 MiB`).
   - Never commit videos (`.mp4`, `.mov`, `.mkv`, `.webm`, `.avi`, `.m4v`) or large binaries; `workdeck sync auto` skips them automatically.
5. **Concurrency & PR boundary**:
   - Creating new records (`IDEA-*`, `TODO-*`, `TASK-*`) uses random 16-hex IDs and is conflict-free across devices and teammates.
   - Cloud agents or collaborators modifying existing `TASK-*` records should work on a branch and open a PR so `.github/workflows/validate.yml` verifies schema integrity before merge.

## Common Commands

```bash
# Read workspace overview
workdeck --dir . brief

# Add a shared TODO
workdeck --dir . todo.add \
  --actor cursor \
  --priority P1 \
  --product my-app \
  --title "[P1][my-app] Short title" \
  --body "Context and next action"

# Capture an idea or external suggestion
workdeck --dir . inbox add --actor chatgpt --priority P2 --title "[P2] Short idea" --body "Raw idea"
workdeck --dir . suggestion add --reporter claude --product my-app --body "Suggested improvement"

# Complete a TODO
workdeck --dir . todo.set TODO-<16-hex> --state completed --actor cursor

# Load or clear demo examples (never touches real records)
workdeck --dir . examples.seed
workdeck --dir . examples.clear
```
