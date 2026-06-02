# push-milestone

A skill for AI coding assistants (Claude Code, or any agent that loads markdown "skills") that captures the **keepers** from a working conversation — the moment an idea crystallises into "this is what we'll implement" — as small, self-contained, replicable documents.

## The idea

A conversation is mostly back-and-forth. Only some of it ends in a finished, shareable result. `push-milestone` borrows the **git push** habit: you don't publish every keystroke, only the working pieces. Here, you "push" a **milestone** — one standalone concept, decision, solution, or feature — as its own document.

Each milestone document has two halves, split by a separator:

- **A human half** — written for a person who has never heard of the concept: a definition, plain-English bullets, and one diagram. Key terms are defined and capitalised; every box in the diagram teaches.
- **A machine half** — a complete replication spec a fresh AI can rebuild the thing from, with no other context: purpose, exact locations, the mechanism, the code inline, dependencies, and how to verify.

One conversation can produce several milestones; they cross-link, so reading them together reconstructs the whole project.

## How it works

Two modes, in order:

1. **Plan** (no files): the assistant recaps the conversation, lists the candidate milestones, you pick which to keep, it drafts a bullet recap, you approve.
2. **Write**: one `push-<slug>.md` per approved milestone, with the two halves above, then a check phase (the diagram must be the visual version of the bullets; both halves must stand alone).

## Install

Drop this folder into your assistant's skills directory (for Claude Code: `~/.claude/skills/push-milestone/`). Then invoke it with `/push-milestone`, or just say "push this".

## What's inside

- `SKILL.md` — the skill itself.
- `assets/tone-prompt.md` — a paste-anywhere prompt that reproduces the "teach a total beginner" voice in any context, with any model.

## License

MIT. Free to copy, fork, and adapt.
