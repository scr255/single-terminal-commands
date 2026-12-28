---
name: single-terminal-commands
description: Run single terminal commands instead of chained commands so tool permissions (allow, confirm, refuse) can be handled cleanly. Use when preparing or executing shell commands, reviewing terminal workflows, or splitting chained commands like && or ;.
license: MIT
---

# Single Terminal Commands

Run one shell command per terminal call instead of chaining multiple commands with `&&`, `||`, `;`, or newlines, unless chaining is strictly required for atomic state or scoping.

## When to Use

- Preparing or executing shell commands in an interactive terminal or agent tool.
- Reviewing or refactoring terminal workflows for granular permission prompts (allow, confirm, refuse).
- Splitting multi-step read or inspection commands such as `ls -la && git status -s && git log -n 5 --oneline`.

## Steps

1. Default to single commands. Emit each independent operation as its own command so the user can approve, confirm, or refuse each action separately.
2. Split independent chains. Break `&&`, `||`, and `;` sequences into separate commands when later commands do not depend on a scoped shell context from earlier ones.
3. Keep chained commands only when necessary:
   - Scoped directory or environment execution where a subshell or working-directory change must stay bound to one call.
   - Tightly coupled search or inspection pipelines that belong together, such as `ls -la src/ && grep -rn "plot_values_vs_time\|save_figure\|TimePanel" src/`.
   - Atomic operations where partial execution would leave ambiguous state.
4. Explain any retained chain briefly so the user knows why it was not split.

## Gotchas

- Do not split commands that rely on temporary `cd` or `VAR=value` prefixes if a later command expects that state without repeating it.
- Prefer read-only inspection commands first so permission refusals do not block safe discovery.
- Avoid over-fragmenting pipes (`|`) when a single command already expresses one logical query.
