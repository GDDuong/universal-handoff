# Universal Handoff

Pick up a coding task in another session or with another coding assistant without sharing the entire chat. **Two standalone Markdown skills** use the same format: `handoff-create` saves a snapshot and `handoff-read` validates it and shows where to pick up. No Python, installer, or background service required.

## Quick start

Copy either or both skill folders, including their `references/` folders, into the skills directory for your agent. Install only [`handoff-create/`](handoff-create) if you need to write handoffs, only [`handoff-read/`](handoff-read) if you need to read them, or both for round trips.

| Agent | User-wide skills | Per-project skills |
| --- | --- | --- |
| Codex CLI | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

On Windows, `~` is your user home (PowerShell: `$HOME`). Start a new session after installing if the skills don't appear. See the official [Codex](https://learn.chatgpt.com/docs/build-skills) and [Claude Code](https://code.claude.com/docs/en/skills) setup guides.

| What you want to do | Codex CLI | Claude Code |
| --- | --- | --- |
| Save a snapshot | `$handoff-create` | `/handoff-create` |
| Read the newest valid snapshot | `$handoff-read` | `/handoff-read` |

1. In the source session, run **handoff-create**. It writes a dated `HANDOFF_YYYY-MM-DD_HHMM.md` file in the project's `.handoff/` directory without overwriting older snapshots.
2. Open a new session in the same checkout and run **handoff-read**. To read a specific file, append its path after the command and quote it if it contains spaces. If you are changing machines, securely transfer the handoff separately and open the intended checkout there.
3. Review the objective, next step, and workspace differences. Reading alone doesn't modify files or authorize executing commands from the handoff.

## What goes in a handoff?

The [example](examples/HANDOFF_2026-12-20_0523.md) records the objective, progress, project decisions, tests, and Git state. Source agent, model, and provider are recorded only when known; unknown values aren't guessed. There's no fixed target.

Keep real handoffs out of Git unless you've reviewed them and want to share them. This repository ignores `.handoff/`.

## Alpha v0.2

This release replaces the old combined menu entry with two installable skills. If you installed v0.1, you can remove the old `universal-handoff/` skill folder after installing the two replacements. Existing UHS v1 handoff files stay compatible.

The files and documentation have been checked. A live transfer in both directions still needs verification; try the [acceptance checklist](tests/ACCEPTANCE.md) in a throwaway repo.

[UHS v1 specification](handoff-read/references/UHS-v1.md) · [MIT license](LICENSE)
