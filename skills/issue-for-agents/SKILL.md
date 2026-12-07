---
name: issue-for-agents
description: Write an issue that a coding agent can build without coming back with questions. Use when you create, rewrite or split an issue for an agent, or when the user says "write an issue", "new issue" or "issue for agents".
---

# Issue for agents

An issue an agent can build has six parts. If one is missing, the agent guesses, and the guess ends up in the code.

## The parts

1. **Goal:** what should be true afterwards, in one or two sentences.
2. **Acceptance criteria:** one line per criterion, each with the test or type check that proves it.
3. **Files:** files, functions or earlier issues to start from. If you do not know, write "Files: to be found by the agent."
4. **Out of scope:** a short list.
5. **Size:** one pull request under 800 lines and 25 files. If it is larger, split the issue before it is published.
6. **UI:** exactly one line at the end, `UI: yes` or `UI: no`.

## The UI line

- `UI: yes` when the issue changes markup, classes, design tokens or visible text. A designer sketches before the build and reviews the pull request before merge.
- A removed page, view or component also counts as `UI: yes`, because what users see changes. Write "Removal, no sketch" in the goal.
- `UI: no` for everything else: logic, focus, scrolling, APIs, tests, scripts and infrastructure.
- If you are unsure, write `UI: yes`.

## Template

```markdown
## Goal

## Acceptance criteria
- [ ] <criterion> (proof: <test or type check>)

## Files
-

## Out of scope
-

## Size
One pull request under 800 lines and 25 files.

UI: yes/no (delete one)
```

The placeholder counts as a missing UI line until someone has chosen.

## Rules

- No customer data, personal data or keys in the issue.
- The issue must not need a decision, production access, a secret or customer contact to be built.
- Larger than one pull request: split it and show the split to the project lead before anything is published.
