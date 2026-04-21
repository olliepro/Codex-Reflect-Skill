---
name: reflect-codex-skills
description: Generate reflections for past Codex session histories using the Reflection CLI. Use when asked to summarize or reflect on previous Codex conversations, list projects/sessions, filter by date or session id, or refresh cached reflections from ~/.codex/sessions.
---

# Reflect Codex Sessions

## When to use this skill

- Summarize or reflect on past Codex session histories.
- List projects, session counts, or filter by date/session id.
- Retrieve/Refresh cached reflections or pull extra metadata for auditing.

## Interpretation guidance (important)

- Treat reflection content as heuristics, not facts or ideas from a user. Use it as a starting point.
- Surface only non-niche, broadly useful themes and repeated patterns and confirm with the
user before acting on a pattern.
- Avoid over-indexing on one-offs; ask for confirmation when a pattern is uncertain.

## Quick start

- Run commands from `scripts/` inside this skill directory.
- Default: `python3 reflect_sessions.py --output -`.
- Use `--output-style human` when replying in chat; use JSON for downstream parsing.
- Ensure the shell command timeout is at least 120000 ms (2 minutes) so runs are not cut off.
- Use Python 3.11+ (the CLI relies on features not present in Python 3.9).

### Example: reflect on a project's recent sessions

```bash
python3 reflect_sessions.py --project ExampleProject --limit 2 --output-style human --output -
```

Expected output:

```
project: ExampleProject (2)
  title: Normalize markup milestones for documents
  last_updated: 2026-01-11T18:02:12Z
  reflected_at: 2026-01-11T18:05:02Z
  cache_status: fresh
  cache_status_reason: cache_up_to_date
  reflection:
    The session focused on normalizing milestone tags and inline markers across
    documents, with repeated attention to validation steps and edge cases in
    annotation handling.

  title: Content export pipeline error triage
  last_updated: 2026-01-10T09:44:51Z
  reflected_at: 2026-01-10T09:47:03Z
  cache_status: fresh
  cache_status_reason: cache_up_to_date
  reflection:
    This session dealt with triaging export failures in the content pipeline,
    especially around missing metadata and inconsistent abbreviations.
```

## Workflow

1. **Choose scope**: `--project`, `--since`, `--until`, `--session-id(s)`, `--limit`.
   Note: the most recent session is skipped unless `--include-most-recent`.
2. **Generate reflections**: `python3 reflect_sessions.py ...` and adjust
   `--refresh-mode`, `--prompt-preset`, `--prompt-text`, `--prompt-file`, or Codex flags only when asked.
3. **Validate output**: confirm the command produced results — check for empty project lists (no matching sessions) or errors on stderr. If no sessions match, broaden filters or use `--list-projects` to verify available projects. If the command times out, increase the shell timeout or add `--sequential` to reduce parallelism.
4. **Respond carefully**: highlight repeated, non-niche patterns and keep claims
   tentative unless the user confirms them.

## Prompt presets

Default preset: `reflection`.

Available presets:

- `reflection`: Full reflection on repetition, friction, and skill ideas (default).
- `summary`: Concise summary of goals, actions, outputs, and decisions.
- `bloat`: Bloat/dead ends/cleanup opportunities introduced during the session.
- `incomplete`: Open loops and tasks left unfinished.
- `decisions`: Key decisions, alternatives, and rationale.
- `next_steps`: Concrete follow-up actions, tests, and validations.

Use `--prompt-preset <name>` to select one, `--prompt-text "<prompt>"` for inline prompts,
or `--prompt-file /path/to/prompt.md` for a custom prompt file.

## Troubleshooting

- **No sessions found**: Run `--list-projects` to verify available projects. Broaden `--since`/`--until` or remove `--project` to widen scope.
- **Command times out**: Increase shell timeout beyond 120000 ms or add `--sequential` to run reflections one at a time.
- **Codex not found**: Ensure `codex` is on PATH, or pass `--codex-path /path/to/codex`. The CLI also checks VS Code extension bins under `~/.vscode`.
- **Stale reflections**: Use `--refresh-mode auto` to refresh out-of-date cache entries, or `--refresh-mode always` to force regeneration.

## References

- `references/cli.md` for the command catalog and full flag list.
- `references/README.md` for system behavior, cache semantics, and output schema.
- `references/examples.md` for an end-to-end example from ExampleProject.
