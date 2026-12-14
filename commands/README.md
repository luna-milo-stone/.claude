# commands

One Markdown file per slash command. `commands/review-api.md` becomes `/review-api`.

```markdown
---
description: One line shown in the slash-command menu
argument-hint: <file or PR>
---

Instructions for Claude. `$ARGUMENTS` is replaced with whatever the user typed
after the command name.
```
