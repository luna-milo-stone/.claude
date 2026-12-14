# skills

One directory per skill, each containing a `SKILL.md`. Claude loads a skill when
its `description` matches the task at hand, so write the description in terms of
when to use it.

```markdown
---
name: my-skill
description: Use when ... Triggers on ...
---

The instructions Claude follows once the skill loads.
```

Supporting files (`references/`, scripts) live alongside `SKILL.md` and are read
on demand, keeping the always-loaded part small.
