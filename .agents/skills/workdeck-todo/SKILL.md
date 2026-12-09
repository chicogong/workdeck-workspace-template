---
name: workdeck-todo
description: Manage daily dev TODOs, inbox ideas, and agent tasks in a WorkDeck workspace via the workdeck CLI. Use whenever the user asks to add, list, search, complete, or triage TODOs, ideas, backlog items, or WorkDeck records.
---

# workdeck-todo

Read and write development TODOs, ideas, and tasks in this WorkDeck workspace strictly through the `workdeck` CLI with consistent `--actor` source tags and priority conventions.

## When to Use

- The user asks to record, list, search, update, or complete dev TODOs, ideas, or tasks.
- A coding or planning session produces follow-up work that should be captured in WorkDeck.

## Steps

1. Resolve the WorkDeck directory (`WORKDECK_HOME`, `.workdeck`, or `.` when inside the workspace repo).
2. Choose the matching `--actor` tag (`cursor`, `chatgpt`, `agy`, `gemini`, `claude`, `codex`, `copilot`, `human`).
3. Use priority `P0` (urgent), `P1` (high), `P2` (normal, default), `P3` (optimization), or `P4` (backlog). Prefix `todo.add` and `inbox add` titles with `[P2][product] Short title` (omit `[product]` if general).
4. Run the `workdeck` CLI:

   ```bash
   workdeck --dir . brief
   workdeck --dir . todo.add --actor <source> --priority P2 --product <product> --title "[P2][product] Short title" --body "Context"
   workdeck --dir . inbox add --actor <source> --priority P2 --title "[P2] Short idea" --body "Raw idea"
   workdeck --dir . todo.set TODO-<id> --state completed --actor <source>
   ```

5. Verify exit code `0` and valid JSON output before reporting success.

## Gotchas

- Never create, rename, or hand-edit Markdown files under `inbox/`, `todos/`, `tasks/`, or `catalog/`.
- Keep secrets, credentials, and private personal notes out of the WorkDeck repository.
- Run `workdeck help` alone for usage; do not append `--help` after a subcommand.
