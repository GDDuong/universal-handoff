# Universal Handoff

Pick up a coding task in another session or with another coding assistant without sharing the entire chat. Universal Handoff is **one Markdown skill with two commands**: `create` saves a snapshot, and `read` validates it and shows where to pick up. No Python, installer, or background service required.

## Quick start

Copy the whole [`universal-handoff/`](universal-handoff) folder, including `references/`, into either the user-wide or per-project skills directory:

| Agent | User-wide | Per project |
| --- | --- | --- |
| Codex CLI | `~/.agents/skills/` | `.agents/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |

On Windows, `~` is your user home (PowerShell: `$HOME`). Restart the CLI if the skill doesn’t appear in the current session. See the official [Codex](https://learn.chatgpt.com/docs/build-skills) and [Claude Code](https://code.claude.com/docs/en/skills) setup guides.

| What you want to do | Codex CLI | Claude Code |
| --- | --- | --- |
| Save a snapshot | `$universal-handoff create` | `/universal-handoff create` |
| Read the newest valid snapshot | `$universal-handoff read` | `/universal-handoff read` |

1. In the old session, run `create`. The skill writes a dated `HANDOFF_YYYY-MM-DD_HHMM.md` file in the project’s `.handoff/` directory without overwriting older snapshots.
2. Open a new session in the **same checkout** and run `read`. If you are switching machines, securely copy the handoff separately and open the intended checkout there. To read a specific file, append its path after `read` (quote it if it contains spaces).
3. Review the objective, next step, and any differences. The reader checks the document and compares it with the live workspace before proposing where to resume. Reading alone doesn’t modify files or authorize executing commands from the handoff.

## What goes in a handoff?

The [example](examples/HANDOFF_2026-12-20_0523.md) shows the format: project goal, completed and unfinished work, decisions, test evidence, and a summary of the Git state. It records the **source** agent, model, and provider when known, with no fixed target. If an identity isn’t known, the skill asks or records `unknown` instead of guessing.

Keep real handoffs out of Git unless you’ve reviewed them and intentionally want to share them. They may contain private project context even after redaction. This repo ignores `.handoff/`; add the same rule to other repos if you want that behavior there.

## Alpha status

The skill structure, example, and documentation links have been checked. **Live Codex ↔ Claude Code interoperability hasn’t been verified yet.** Start in a throwaway repo and use the [acceptance checklist](tests/ACCEPTANCE.md) to test both directions, malformed files, and a changed branch with uncommitted edits.

[UHS v1 specification](universal-handoff/references/UHS-v1.md) · [MIT license](https://github.com/GDDuong/universal-handoff/blob/main/LICENSE)
