# .claude

Portable [Claude Code](https://claude.com/claude-code) configuration, cloned into projects as their `.claude/` directory.

## Use it in a project

```sh
cd /path/to/project
git clone git@github.com:tomer-basat_catonian/.claude.git
```

`git clone` names the directory after the repo, so this lands as `.claude/` automatically.

Then keep it out of the project's own history — add to the project's `.gitignore`:

```
.claude/
```

Pull updates later with `git -C .claude pull`, and push improvements back with a normal commit inside `.claude/`.

### Alternative: submodule

If you'd rather the project track which version of the config it uses:

```sh
git submodule add git@github.com:tomer-basat_catonian/.claude.git .claude
```

## Layout

| Path | What goes here |
| --- | --- |
| `settings.json` | Project-scoped settings: permissions, env, hooks, model |
| `commands/` | Slash commands — one `.md` file per command, invoked as `/name` |
| `skills/` | Skills — one directory per skill, each with a `SKILL.md` |
| `agents/` | Subagent definitions — one `.md` file per agent |

`settings.local.json` is gitignored: it's the per-machine overlay Claude Code writes when you approve a permission, and it is not meant to be shared.
