---
name: claude-usage
description: Check Claude Code usage quickly and concisely via the local claude-usage tool. Use when the user asks about Claude usage, spend, limits, or current billing/consumption status.
---

# Claude Usage

Run the local CLI and return the plain output.

## Command

```bash
claude-usage --plain
```

## Notes

- Use `exec` for the command.
- Return concise results directly.
- If the command fails, show stderr and suggest the next corrective step.
