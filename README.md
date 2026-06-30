# Claude Code Skills

Personal collection of Claude Code custom skills. Each skill is self-contained in its own directory with a `SKILL.md` definition.

## Skills

| Skill | Description |
|-------|-------------|
| [repo-introducer](./repo-introducer/SKILL.md) | 给定 GitHub 仓库地址，自动分析并生成普通人能看懂的项目介绍 |

## Usage

Each skill can be installed by copying its directory to `~/.claude/skills/`:

```bash
cp -r repo-introducer ~/.claude/skills/
```

Or clone the whole repo and symlink the skills you want.

## License

MIT
