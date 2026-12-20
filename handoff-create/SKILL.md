---
name: handoff-create
description: Create a dated Universal Handoff Markdown snapshot to transfer an active coding task to another session or agent.
---

# Create a Universal Handoff

Read [UHS v1](references/UHS-v1.md) and [the template](references/HANDOFF_TEMPLATE.md).
Write a handoff only when the user requests one. Do not modify source, agent
settings, ignore rules, Git history, or any previous handoff.

1. Identify the project root and inspect only the state needed for the transfer.
   For Git, use read-only queries such as `git rev-parse --show-toplevel`,
   `git branch --show-current`, `git rev-parse HEAD` and
   `git status --porcelain=v1 --untracked-files=normal`. Distinguish detached,
   unborn and non-Git state. Do not dump environment variables, credentials or
   raw diffs. Normalize the remote in memory without printing a secret-bearing
   value, or write `unknown` if you cannot inspect it safely.
2. Identify the actual source agent, model and provider using reliable
   session metadata. If any relevant value is unavailable, ask once in a
   grouped question unless the user wants to proceed without a prompt.
   Use `unknown` if not supplied; never guess. Reuse confirmed answers only
   during the same session while identity remains unchanged.
3. Fill every section with concise, task-relevant context. Preserve the user's
   decisions, observed progress, test evidence, known unknowns and a concrete
   next step. State exactly what you didn't verify. Redact sensitive content and
   omit unnecessary personal information. Do not export entire conversations.
4. Validate the draft against the spec. Use the current UTC timestamp, align
   the filename and handoff ID, and choose the next unused collision suffix.
   Save to the default directory unless the user supplies a safe destination.
   Use a create-new/no-overwrite operation. If the path appears between checking
   and writing, retry with the next suffix; do not overwrite. If no safe write
   is possible, show the draft without claiming it was saved.
5. Read back the new file, confirm its fields and path, and report the remaining
   work and any unknown source metadata. Do not commit, push or share it unless
   the user separately authorizes that action.
