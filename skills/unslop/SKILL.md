---
name: unslop
description: Run last on any text an agent has written for a person, such as a report, PR description, status line, handover or reply. Cuts filler and AI patterns so the text can be read in one pass. Triggers on "unslop", "clean up the text" and "write it straighter".
---

# Unslop

Rewrite the text so that every sentence says something about this case. Keep the meaning.

## Steps

1. Read the text and mark sentences that give the reader nothing to do, know or measure.
2. Rewrite or delete them. If a sentence could stand unchanged in another project's docs, delete it.
3. Ask: "What makes this text look AI-written?" Fix what is left.
4. Reply with the cleaned text. No comments on what you changed.

## Patterns to cut

- Filler: "hope this helps", "let me know if", "as mentioned", openings that repeat the question, endings that repeat the answer.
- Inflation: "crucial", "a testament to", "in an ever-changing landscape", "sets the stage".
- Empty -ing phrases: "ensuring", "highlighting", "showcasing". Say what happened.
- Feeling instead of function: "the database is close at hand". Write "dot-to-sql returns the exact string sent to the database".
- Lists of three with equally long items when the content is not three things.
- Headings and bullet lists on an answer that is two sentences.
- Dashes, and the same rhythm in every sentence. Mix short and long.
- Unresolved hedges ("probably", "could potentially") where you either know or do not know. Say which.

## Keep

Numbers, paths, PR numbers, keys, decisions and who is waiting for what. Code blocks, quotes and output verbatim, reviewer lines and commit hashes. Real uncertainty: never cut a "probably" that is true, and never rewrite quoted external text. Never clean away a warning.
