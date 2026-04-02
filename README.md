# claude-skills

Skills I wanted but couldn't find.

## Skills

| Skill | What it does |
|-------|-------------|
| [video-input](./video-input/) | Analyze videos (reels, tutorials, screen recordings) by extracting frames + audio. All local, all free. |

## Install

```bash
git clone https://github.com/NanoMars/claude-skills.git
mkdir -p ~/.claude/skills
cp -r claude-skills/video-input ~/.claude/skills/video-input
chmod +x ~/.claude/skills/video-input/scripts/*.sh 2>/dev/null
```

Each skill has an `INSTALL.md` with dependency info.
