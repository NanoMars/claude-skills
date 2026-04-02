# claude-skills

Custom skills for [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — extending what Claude can do, one skill at a time.

## Skills

| Skill | What it does |
|-------|-------------|
| [video-input](./video-input/) | Analyze videos (reels, tutorials, screen recordings) by extracting frames + audio. All local, all free. |

## Quick Install

Pick a skill and copy it into your Claude Code skills directory:

```bash
# Clone the repo
git clone https://github.com/NanoMars/claude-skills.git

# Install a skill (e.g., video-input)
mkdir -p ~/.claude/skills
cp -r claude-skills/video-input ~/.claude/skills/video-input
chmod +x ~/.claude/skills/video-input/scripts/*.sh 2>/dev/null

# Restart Claude Code — the skill auto-loads
```

Each skill folder has its own `INSTALL.md` with specific dependency info.

## What Are Skills?

Skills are markdown files that teach Claude Code new capabilities. Drop a `SKILL.md` into `~/.claude/skills/` and Claude gains the ability to handle new kinds of tasks — video analysis, data pipelines, specialized workflows, whatever you build.

Skills are:
- **Local** — they run on your machine, not in the cloud
- **Free** — no API keys or subscriptions needed
- **Composable** — skills can use other tools Claude already has access to

## Structure

Each skill follows this layout:

```
skill-name/
├── SKILL.md          # The skill itself (instructions + triggers)
├── INSTALL.md        # Setup guide
└── scripts/          # Bundled helper scripts (optional)
```

## Contributing

Got a skill idea? PRs welcome. Keep skills focused, local-first, and dependency-light.

## License

MIT
