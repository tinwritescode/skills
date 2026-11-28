# skills

Agent skills I use with Claude Code. Each folder is one skill: a `SKILL.md` plus any files it needs.

| Skill | What it does |
|---|---|
| [sync-agent-rules](#sync-agent-rules) | Translates `~/.claude/CLAUDE.md` and the docs it links into Codex and Gemini rules, so all three agents follow one standard. |

## sync-agent-rules

Keep `~/.claude/CLAUDE.md` as the one place you edit rules. Run `/sync-agent-rules` and the agent writes `~/.codex/AGENTS.md` and `~/.gemini/GEMINI.md` from it, copying each linked doc too. It rewrites only what the other tools can't follow: a skill becomes a pointer to its `SKILL.md`, a hook becomes the step it ran, an `@import` is inlined for Codex. Old files are kept as `.bak`, and the report lists every line that was dropped.

## Install

```sh
git clone https://github.com/tinwritescode/skills.git ~/Coding/side/skills
ln -s ~/Coding/side/skills/sync-agent-rules ~/.claude/skills/sync-agent-rules
```
