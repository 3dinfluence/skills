# skills

Just a few AI agent skills in [agentskills.io](https://agentskills.io) format, for OpenCode, Claude Code, Codex, Cursor, and other compatible clients.

## Install

With the [skills](https://github.com/vercel-labs/skills) CLI (Vercel Labs; unaffiliated):

```bash
# interactive picker — choose skills and agents
npx skills add 3dinfluence/skills

# one skill, one agent, no prompts
npx skills add 3dinfluence/skills --skill rocket-league-team-name-generator -a opencode -y

# everything, for every detected agent
npx skills add 3dinfluence/skills --all
```

The CLI installs each skill into `.agents/skills/<name>/` (or `~/.agents/skills/` with `-g`) and symlinks it into the right directory for your agent. Updates: `npx skills update`. Pin a release with `@v0.1.0`-style tags.

**Manual install:** copy a skill's directory (`SKILL.md` + `references/`) into your agent's skills directory: `.claude/skills/`, `.agents/skills/`, etc.

## Skills

| Skill | What it does |
| --- | --- |
| [rocket-league-team-name-generator](skills/rocket-league-team-name-generator/SKILL.md) | Rocket League team names for tournaments, parties, club names + tags, and pro-style org names. RL-culture wordplay, enforced against the game's real naming rules. |

## Repo layout

```
skills/
  rocket-league-team-name-generator/
    SKILL.md            ← the skill (frontmatter + instructions)
    references/         ← supporting files the skill loads on demand
```

Each subdirectory of `skills/` with a `SKILL.md` is auto-discovered by the CLI: drop a new skill folder in and it's installable, no manifest needed.

## License

MIT. See [LICENSE](LICENSE).