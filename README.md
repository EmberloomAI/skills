# Emberloom AI skills

Agent skills we use every day at [Emberloom AI](https://emberloom.ai). Each folder under `skills/` is a `SKILL.md` for Claude Code. It should also work in other agents that read the same format.

We build software on top of the systems a company already has, with a code factory where agents write, review and test the code and a human approves what goes live. These skills are small pieces of how that work runs.

| Skill | What it does |
|-------|--------------|
| [unslop](skills/unslop/SKILL.md) | Runs last on any text an agent writes for a person. Cuts filler and AI patterns so the text can be read in one pass. |
| [issue-for-agents](skills/issue-for-agents/SKILL.md) | Writes an issue an agent can build without asking: goal, acceptance criteria with proof, files, what is out of scope, size. |
| [reverse-engineering](skills/reverse-engineering/SKILL.md) | Derives requirements from how an external system behaves, from public material only, and turns the findings into test cases. |

## Install

Copy a skill folder into `~/.claude/skills/` (for all projects) or `.claude/skills/` in a repository:

```
cp -r skills/unslop ~/.claude/skills/
```

## What we build on

- [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock (MIT). We run our own copy with small changes, among them the grilling skill.
- [ponytail](https://github.com/DietrichGebert/ponytail) by Dietrich Gebert (MIT): the smallest change that fully solves the task.

## License

MIT. See [LICENSE](LICENSE).
