---
name: push-milestone
description: |
  Capture a crystallised milestone from a conversation as a self-contained, replicable
  document — the conversation equivalent of a git push (you publish finished, shareable
  units, not the whole back-and-forth). A milestone is a standalone concept, breakthrough,
  realisation, decision, solution, feature, or sub-project.

  Use when the user says "push", "push this", "push the X milestone", "milestone this",
  "save this idea", or runs /push-milestone. ALSO offer a push proactively the moment an
  idea in the chat settles into "this is what we'll implement".

  Two modes, in order:
  - PLAN (no files): recap the conversation, list the candidate milestones for the user
    to pick, then write a bullet recap of each chosen one for approval.
  - WRITE (after approval): one markdown file per milestone, split into a human half
    (definition + plain bullets + one diagram) and, after a separator, a machine spec
    complete enough for a fresh LLM to FULLY replicate the milestone with no other context,
    plus how it relates to sibling milestones.

  NOT a whole-conversation summary. This captures discrete shippable units; one chat can
  produce several, and together they let a fresh context rebuild the whole.
---

# Push a milestone

A conversation is a flow. Now and then an idea crystallises — "that's it, this is what we implement." That settled, standalone unit is a **milestone**. Like `git push`, you don't save the whole flow, only the finished, shareable result. One chat can yield several; together, the milestone documents let a fresh context rebuild the whole.

Keep it simple: two modes, one file per milestone, one diagram.

## Mode 1 — plan (no files yet)

1. **Recap the conversation** and extract the candidate milestones — each a standalone unit. List them:
   `N. <name> — one line on what it is`
2. **The user picks** one, several, or all.
3. For each picked one, **write a bullet recap** — the essence in plain English, ~5–8 bullets.
4. **The user reviews and refines.** Move to Mode 2 only on their acceptance.

Never write files in Mode 1. Agree on scope and content first.

## Mode 2 — write (one file per accepted milestone)

Write each milestone to wherever you keep that conversation's records, as `push-<slug>.md` (the slug names the milestone, not the chat). The file has two halves split by a separator:

```
---
title: <Milestone name>
date: <date>
relates-to: [ <sibling milestone slugs> ]   # optional; how this connects to others
# If your workspace uses tags/front-matter, add them here too.
---

# <Milestone name>

## What this is
Definition: what the thing is, and where it fits in the bigger picture — which piece of the puzzle / part of which system it is.

## In short
5–8 plain-English bullets a person with zero prior context can follow.

## How it works
ONE diagram — whichever fits the bullets: a SIPOC `input -> process -> output`, OR a structure diagram of the main pieces. Human-readable.

---
<!-- MACHINE SPEC: everything an LLM needs to fully replicate this milestone with no other context. -->

## Spec
A complete, self-contained replication spec — enough to rebuild this milestone exactly, from nothing. Include, as the milestone needs:
- **Purpose / contract** — what it must do; the success check.
- **Exact locations** — every file path it touches or creates.
- **The mechanism** — the rule, algorithm, schema, or interface, stated precisely.
- **Key code / content** — the actual code or exact text, inline. Never "see the chat".
- **Dependencies** — libraries, other milestones, anything it relies on.
- **Verify** — the command or check that proves it works.

## Relates to
Sibling milestones and how (uses / depends-on / part-of / supersedes / similar-to), with links, so the set of milestone docs reassembles the whole.
```

Rules:
- **Human half short; machine half as complete as replication needs.** The split is the whole point — don't pad the top, don't abridge the bottom.
- **Self-containing.** Top half: a human needs nothing else. Bottom half: an LLM needs nothing else — inline the code and rules.
- **Cross-link** every milestone via `## Relates to`, so all milestone docs together reconstruct the full idea.
- If your workspace has a validation, tagging, or indexing step, run it after writing so the milestone is findable; if you keep a central copy of conversation records, sync it. (Optional — skip if your setup has none.)

## Check (before the file is done)

Run these checks; if any fails, fix it and check again:

1. **The diagram is the bullets, drawn.** Every key point in "In short" appears in the diagram, in the same order and logic. The diagram is the *visual version* of those bullets — not a separate, looser, or fuzzier story. If a bullet is missing from the picture, or the picture says something the bullets don't, redo the diagram.
2. **Immediately understandable, cold.** Someone who has never heard of the concept understands the diagram on its own. Every box has a teaching label (what it does), not a bare name that only makes sense if you already know the idea.
3. **Self-contained, both halves.** A human needs nothing but the top half; a fresh LLM needs nothing but the bottom half.

## Diagrams — draw the bullets

The diagram is the "In short" bullets in picture form. Two shapes carry almost every milestone — pick the one the bullets describe:

- **A contrast** (old way vs new way, problem vs solution): start with one node — the situation or the question — and FORK it into two labelled branches. The losing branch dead-ends at its cost; the winning branch continues to the payoff. The reader sees the difference in one glance.
- **One thing made of parts:** SPLIT the thing into its parts as separate boxes, then have the parts REJOIN at whatever uses them. Split-and-merge shows the structure instead of just naming it.

For either shape:
- Every box is a **teaching label** — what it does and its consequence — never a bare name a newcomer can't read.
- Label the edges where the choice or path matters (e.g. "the slow way", "the fast way").
- One diagram only. Use a consistent, readable theme (dark fills for inputs/outputs, an accent colour for the process steps); never light-grey-on-white.

## Tone — write the human half for a total beginner

The human half (everything above the separator) is taught to someone who has never heard of any of this. The machine half stays precise and technical — the beginner tone does not apply there.

- **Assume zero prior knowledge.** Teach the idea; never just reference it.
- **Define every key term the first time it appears.** Definitions are not optional — the definition matters as much as the explanation.
- **Put the key term in CAPITAL LETTERS when you name or define it** — e.g. a TAG is a short label; an INVERTED INDEX is the master list. Caps signal "this is the thing being named."
- **Use the shape: how it normally works -> the PROBLEM -> the SOLUTION -> how it works.** State the problem with its cause, in a sentence that stands alone. Name the solution in CAPITALS.
- **Name WHO does each job** — a small program (no AI), the AI, or the user. "WHO does what" should be explicit.
- **Every sentence stands on its own** — meaningful without the one before it.
- **Neutral examples only.** Use `[xyz]` placeholders; never domain-specific jargon or examples.
- Plain English, short sentences, no emojis, dead-obvious headers.

A good human half reads like a patient explanation to a smart person from outside the field. A good machine half reads like a complete build spec — code and rules inline, nothing assumed.

The matching paste-anywhere tone prompt is in `assets/tone-prompt.md`.
