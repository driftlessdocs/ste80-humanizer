# STE80 Humanizer

An agent skill that rewrites AI-sounding text so it reads like a careful person wrote it. It works in two passes:

- **Pass 1** removes 26 AI writing tells, such as not-X-but-Y, forced triads, stock AI words and chatbot residue.
- **Pass 2** rebuilds the text about 80% of the way to ASD-STE100 (Simplified Technical English): one idea per sentence, short sentences, active voice, simple tenses and plain words.

The skill also has `ste_check.py`, a small checker with no dependencies. It flags many Pass 1 tells and the measurable Pass 2 rules. It is a heuristic. It is not an AI detector or a compliance check.

## Where this copy comes from

Dodaios wrote this skill and published it at `github.com/Dodaios/ste80-humanizer` under the MIT licence. That repo is no longer online. This repo keeps version 4.1.0 available, with the original copyright and licence. The skill files are unchanged.

[Driftless](https://driftlessdocs.com) uses this skill to write and check its docs pages.

## Install

**Claude Code:**

```
/plugin marketplace add driftlessdocs/ste80-humanizer
/plugin install ste80-humanizer@driftlessdocs-skills
```

**Other agents:** copy `skills/ste80-humanizer/` into your agent's skills folder. For example, use `~/.claude/skills/` or `.agents/skills/`.

## Use the checker

```bash
python3 skills/ste80-humanizer/scripts/ste_check.py draft.md              # 80% level
python3 skills/ste80-humanizer/scripts/ste_check.py --strict runbook.md   # strict STE
python3 skills/ste80-humanizer/scripts/ste_check.py --compare old.md new.md
```

`--compare` lists numbers, code, URLs, quotes and hedges that the rewrite lost.

## Licence

MIT. Copyright (c) 2026 Dodaios. See `LICENSE`.

Pass 1 is adapted from [humanizer](https://github.com/blader/humanizer) by Siqi Chen, MIT, Copyright (c) 2025 Siqi Chen. See `THIRD_PARTY_NOTICES.md`.
