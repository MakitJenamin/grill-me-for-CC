# grill-me for Claude Code

A [Claude Code](https://claude.com/claude-code) take on Matt Pocock's `/grill-me` skill: Claude interviews you relentlessly about a plan, decision, or idea until every branch of the design tree is settled.

**What's different from the original:** instead of printing numbered questions as text, every round is asked through Claude Code's **AskUserQuestion** tool, so you click to answer:

- one question per open decision (up to 4 per call), each with a short header chip
- 2–4 concrete options, with Claude's recommended one listed first and marked `(Recommended)`
- each option's trade-off shown in its description, plus side-by-side previews when comparing code or layouts
- "Other" is always available for a free-text answer

## Skills

| Skill | How to trigger | What it does |
|---|---|---|
| `grill-me` | `/grill-me` | Entry point; loads `grilling` |
| `grilling` | `/grilling`, or say "grill me" | The interview itself |
| `grill-with-docs` | `/grill-with-docs` | `grilling` plus `domain-modeling`, which writes ADRs and a glossary as you go. **Requires** the `domain-modeling` skill from [mattpocock/skills](https://github.com/mattpocock/skills) |

## Install

Copy the skill folders into your Claude Code skills directory:

```bash
git clone https://github.com/MakitJenamin/grill-me-for-CC.git
cp -r grill-me-for-CC/skills/* ~/.claude/skills/
```

To use them in one project only, copy them into `<project>/.claude/skills/` instead.

Then run `/grill-me` in Claude Code and describe your plan.

## Credits

Based on [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock, used under the MIT License (see [LICENSE](LICENSE)). The changes here are the AskUserQuestion rework of `grilling/SKILL.md`.
