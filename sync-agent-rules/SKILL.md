---
name: sync-agent-rules
description: Sync ~/.claude/CLAUDE.md, the standard, into Codex (~/.codex/AGENTS.md) and Gemini (~/.gemini/GEMINI.md).
disable-model-invocation: true
---

# Sync agent rules

`~/.claude/CLAUDE.md` is the **source**. Codex and Gemini get a **translation** of it: same rules, same wording, with only the Claude-specific mechanics rewritten so each tool can follow them. Rules that exist only in a target are dropped; the source wins.

| Target | Rules file | Linked docs go to | Imports |
|---|---|---|---|
| Codex | `~/.codex/AGENTS.md` (`$CODEX_HOME` if set) | `~/.codex/` | none: inline the imported file |
| Gemini | `~/.gemini/GEMINI.md` | `~/.gemini/` | `@./file.md` works: keep it |

## 1. Read the source

Read `~/.claude/CLAUDE.md`, then every file it links (`[x](file.md)`) or imports (`@file.md`), and every file those link in turn, as long as it sits in `~/.claude/`.

Done when you hold every linked file's text and know which ones are imports.

## 2. Translate

Write each target's rules file, plus a copy of every linked doc into that target's folder, applying these rewrites to all of them. Keep every other line verbatim, including the form-of-address rules and the language each line is written in.

- **Skill**: a rule that says to invoke a skill becomes `read <absolute path to its SKILL.md> and follow it`. Resolve the path with `realpath` (`~/.claude/skills/<name>`, or the plugin cache for `plugin:name` skills). A path holding a version number goes stale on plugin update: list it in the report.
- **Hook**: a rule that relies on a Claude hook (SessionStart, PreToolUse) becomes the explicit step the hook performed, such as `At the start of each session, read <path> and apply it`.
- **Import**: per the table above.
- **Link**: a link to a copied doc stays relative. A path into `~/.claude/` that is not a copied doc (a script, a skill) stays absolute.
- **Claude-only**: a rule naming a Claude Code tool (Skill, Agent, Artifact, AskUserQuestion) or slash command gets the neutral wording for the same behaviour. If it has no meaning outside Claude Code, drop it and list it in the report.

Put this on the first line of each written file, so nobody edits the copy:

```
<!-- Generated from ~/.claude/<file> by the sync-agent-rules skill. Edit the source and re-sync. -->
```

Done when every source file has a translated twin in both targets and no line still names a Claude-only mechanic.

## 3. Write

Before overwriting an existing file, copy it to `<file>.bak`. Then write the translations.

## 4. Report

One block per target:

- files written
- lines dropped from the old target file (diff the `.bak` against the new file)
- docs left in the target folder that nothing links anymore (left in place, not deleted)
- Claude-only rules dropped, and version-pinned skill paths
