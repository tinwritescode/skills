---
name: implement-stop
description: "Implement a ticket or spec test-first, review it, and stop with a PR ready to merge."
disable-model-invocation: true
---

# Implement Stop

Build the ticket or spec the user names, then take it to a PR that is ready
for them to merge. This is `full-stop` with the build done the `implement`
way. Running this command grants everything a "full stop" request grants.

Read [full-stop](../full-stop/SKILL.md) and the [full-send](../full-send/SKILL.md)
it points to, and follow them with the steps below. Where they conflict, this
file wins.

## Steps

1. **Load the spec.** If the user passed a ticket reference, fetch it from the
   issue tracker and state its title. If the reference is ambiguous, ask with
   the question tool (full-send's "Asking the user"). The ticket or spec is the
   **spec** for every later step.
2. **Build it test-first.** Call the Skill tool with `tdd`. Choose the seams
   yourself: the public interfaces the spec's behaviour flows through. Record
   each seam with a one-line note on what it catches; these notes go in the
   PR description and the report. Ask about a seam only when the spec leaves
   the interface itself undecided. Run typechecking and single test files
   throughout, and commit to the task branch as slices go green.
3. **Prove it.** Run the full test suite once, plus the checks CI runs. That
   output is part of full-send's Proof. Add runtime proof when the change
   touches UI or runtime behaviour.
4. **Review it.** Call the Skill tool with `code-review`. The fixed point is the
   default branch's remote tip (`origin/<default>`); the spec is step 1's.
   Fix every Spec finding and every hard Standards violation; fix each smell
   or dismiss it with a written reason. Re-prove what the fixes touched. This
   review is full-send's Feedback step, in place of `sol-loop`.
5. **Ship to the gate.** Continue from full-send step 4 (file the PR) under
   full-stop's rules: babysit the PR, stop at the merge gate, and hand off
   with the PR open.

## Report

full-stop's handoff, plus the seams from step 2 and the `code-review` verdict
for each axis.
