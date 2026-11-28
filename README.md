# skills

Agent skills I use with Claude Code. Each folder is one skill: a `SKILL.md` plus any files it needs.

| Skill | What it does |
|---|---|
| [pr-tour](#pr-tour) | Turns a PR into a guided review page. Changes are ordered by risk, and each claim is tied to evidence the agent produced itself: tests it ran, mutations it made, code it read. |
| [rust-best-practices](#rust-best-practices) | Opinionated Rust rules for the smallest code that still scales. Loads by itself when Claude touches `.rs` or `Cargo.toml` files. |
| [sync-agent-rules](#sync-agent-rules) | Translates `~/.claude/CLAUDE.md` and the docs it links into Codex and Gemini rules, so all three agents follow one standard. |

## pr-tour

Reviewing an AI-written PR has two costs: there is a lot of code to read, and the PR's own story is hard to trust. `pr-tour` cuts the reading to the risky changes and swaps trust for proof. The agent runs the tests on the PR head, breaks the fix on purpose to see whether any test notices, and labels every claim with how it was checked.

### How it works

![The five steps of pr-tour (gather, map, prove, question, build), how a mutation check works, and the evidence tags shown on each step](docs/pr-tour-how.svg)

### What you get

One page per PR, styled as a small visual novel. The top shows the verdict, a quest log of what the ticket asked for against what the code does, and a route map of the changed files, rated ★★★ boss (read closely) to ★ easy (safe to skip). Below that, the tour goes one chapter at a time, risky changes first. Mochi the cat opens each chapter and explains why the code changed, and her face follows the evidence: worried when a mutant escaped, happy when the tests caught it. Each chapter has the receipts, the questions to ask yourself, and the code cut from the real diff.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/pr-tour-dark.png">
  <img alt="A pr-tour page: the verdict ribbon and quest log at the top, a route map of files rated by difficulty, then chapter one, where a worried Mochi the cat explains the change beside its receipts and the diff" src="docs/pr-tour-light.png">
</picture>

The last chapter collects the questions only a person can answer, marks the ones that block the merge, and lists the escaped mutants: the test gaps the mutation checks found.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/pr-tour-wrap-dark.png">
  <img alt="The last chapter of a pr-tour page: a happy Mochi, one blocking question, one side question, and an escaped mutant" src="docs/pr-tour-wrap-light.png">
</picture>

The screenshots use a made-up sample PR, [`pr-tour/example`](pr-tour/example). Build it yourself with:

```sh
python3 pr-tour/build.py pr-tour/example/tour.json pr-tour/example/pr.diff /tmp/pr-tour-sample.html
```

### Use it

In Claude Code, run `/pr-tour <PR link>`. Steps: [`pr-tour/SKILL.md`](pr-tour/SKILL.md).

It needs `gh` (logged in), `git` and Python 3. It runs the project's own tests, so the repo's dependencies must install locally.

## rust-best-practices

Rust rules I want an agent to follow. They are opinionated: they follow no company's style guide, and aim at the smallest code that still scales. Bad states can't be built, input is parsed once at the boundary, errors are typed, and a trait, crate, or layer is added only when the code needs it now.

- [`SKILL.md`](rust-best-practices/SKILL.md): 26 rules with short IDs (`T2`, `E1`) to cite in reviews, each marked as caught by a lint or by review, and a checkable "done".
- [`references/patterns.md`](rust-best-practices/references/patterns.md): bad and good code for each review rule.
- [`references/lints.md`](rust-best-practices/references/lints.md): a short `[lints]` table and `clippy.toml` that enforce the lint rules.
- [`references/library.md`](rust-best-practices/references/library.md): extra rules for crates other people depend on.

The skill has `paths: ["**/*.rs", "**/Cargo.toml"]`, so Claude loads it only while working with Rust files.

## sync-agent-rules

Keep `~/.claude/CLAUDE.md` as the one place you edit rules. Run `/sync-agent-rules` and the agent writes `~/.codex/AGENTS.md` and `~/.gemini/GEMINI.md` from it, copying each linked doc too. It rewrites only what the other tools can't follow: a skill becomes a pointer to its `SKILL.md`, a hook becomes the step it ran, an `@import` is inlined for Codex. Old files are kept as `.bak`, and the report lists every line that was dropped.

## Install

```sh
git clone https://github.com/tinwritescode/skills.git ~/Coding/side/skills
ln -s ~/Coding/side/skills/pr-tour ~/.claude/skills/pr-tour
ln -s ~/Coding/side/skills/rust-best-practices ~/.claude/skills/rust-best-practices
ln -s ~/Coding/side/skills/sync-agent-rules ~/.claude/skills/sync-agent-rules
```
