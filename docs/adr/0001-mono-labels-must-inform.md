---
status: accepted
date: 2026-12-26
ticket: https://marstech.myjetbrains.com/youtrack/issue/MARSTECH-1027
---

# Mono uppercase labels stay, but each one must inform

## Context and Problem Statement

`DESIGN.md` §5 let every block carry a mono uppercase label (`.mt-label`) above its content. The prototypes
turned that into a reflex: "DNS" above "DNS lookup", an API route above a tool's title. The
["LLM UI Smells"](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) checklist lists this
decorative "eyebrow" as its first smell. Do the labels stay, and under which condition?

## Considered Options

- Keep labels that inform, drop those that repeat
- Remove every label above a heading
- Keep the rule as it was

## Decision Outcome

Chosen option: "Keep labels that inform, drop those that repeat", because the mono label is part of the
HUD look chosen in MARSTECH-851, and only the redundant ones cost the reader anything. The rule is in
`DESIGN.md` §5; captions of a single value and notices on a result are outside it and stay a `<span>`.

### Consequences

- Good: a label is worth reading, and a block named by a label gets a real heading for screen readers.
- Bad: "adds a fact" is a judgment, checked in review, not by a script.
- The consuming sites still carry a few redundant labels; they are fixed in their own repositories.

## Pros and Cons of the Options

### Remove every label above a heading

- Good: nothing to judge.
- Bad: loses useful facts, such as the dates above "Expériences" in the CV.

### Keep the rule as it was

- Good: no work.
- Bad: new pages keep filling the slot because it exists.
