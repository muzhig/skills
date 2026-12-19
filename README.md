# skills

Skills for coding agents (Claude Code, Codex, pi and others that load `SKILL.md` skills) that I've found useful in my own work and want to share. Each folder is one skill: copy it into your agent's skills directory and it's installed.

| Skill | What it does |
|---|---|
| [cli-builder](cli-builder/) | Builds a CLI for your product that people, scripts and AI agents can all use, by rules distilled from about fifteen production CLIs. It can also review a CLI you already have. |

## Install a skill

```bash
git clone --depth 1 https://github.com/muzhig/skills /tmp/muzhig-skills
mkdir -p .claude/skills && cp -R /tmp/muzhig-skills/cli-builder .claude/skills/
```

That's Claude Code, for the current project. Codex reads `.agents/skills/`, pi reads `.pi/skills/` or `.agents/skills/`. Each skill's README lists the exact locations.

## About

I'm Arseniy Potapov. I build AI agent systems and the tools that make agents effective, and write about it at [potapov.dev](https://potapov.dev/). If your case doesn't fit a skill, or you have an idea for one, get in touch there.

MIT licensed.
