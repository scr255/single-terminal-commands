# single-terminal-commands

A Zed agent skill that runs shell commands one at a time instead of chaining
them, keeping tool permissions (allow, confirm, refuse) granular.

## Enforced

- Run one shell command per terminal call by default, splitting independent
  `&&`, `||`, `;`, and newline chains into separate calls.
- Keep chains only for scoped context (`cd`, `VAR=value`), tightly coupled
  inspection pipelines, or atomic operations; explain any retained chain.
- Prefer read-only inspection commands first, and keep pipes (`|`) intact
  when they express one logical query.

## Install

Open the command palette (**Ctrl+Shift+P**, or **Cmd+Shift+P** on macOS), run
`agent: create skill from url`, and paste:

```
https://raw.githubusercontent.com/scr255/single-terminal-commands/main/SKILL.md
```
