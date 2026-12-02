# skills

Agent skills I use with Claude Code. Each folder is one skill: a `SKILL.md` plus any files it needs.

| Skill | What it does |
|---|---|
| [sync-agent-rules](#sync-agent-rules) | Translates `~/.claude/CLAUDE.md` and the docs it links into Codex and Gemini rules, so all three agents follow one standard. |
| [implement-stop](#implement-stop) | Builds a ticket test-first, reviews it, and stops when the PR is ready for you to merge. |

## sync-agent-rules

Keep `~/.claude/CLAUDE.md` as the one place you edit rules. Run `/sync-agent-rules` and the agent writes `~/.codex/AGENTS.md` and `~/.gemini/GEMINI.md` from it, copying each linked doc too. It rewrites only what the other tools can't follow: a skill becomes a pointer to its `SKILL.md`, a hook becomes the step it ran, an `@import` is inlined for Codex. Old files are kept as `.bak`, and the report lists every line that was dropped.

## implement-stop

`/implement` and "full stop" in one command. Run `/implement-stop <ticket or spec>` and the agent builds it with `tdd`, picking the test seams itself and listing them in the PR, runs the full suite, reviews the diff with `code-review`, then files the PR and babysits it until it is ready to merge. It never merges.

It reads its neighbours from `~/.claude/skills/`, so install these too: `full-stop` and `full-send` from [tstack](https://github.com/t3dotgg/tstack), and `tdd` and `code-review` from [mattpocock/skills](https://github.com/mattpocock/skills).

## Install

```sh
git clone https://github.com/tinwritescode/skills.git ~/Coding/side/skills
ln -s ~/Coding/side/skills/sync-agent-rules ~/.claude/skills/sync-agent-rules
ln -s ~/Coding/side/skills/implement-stop ~/.claude/skills/implement-stop
```
