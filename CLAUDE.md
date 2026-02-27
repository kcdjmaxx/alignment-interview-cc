# CLAUDE.md

## What This Is

A Claude Code skill that conducts a structured alignment interview — 10 domains, 60 core questions plus AI-generated follow-ups — and synthesizes the results into alignment profiles any AI assistant can use.

This is the Claude Code native version of [Alignment Generator](https://github.com/kcdjmaxx/Alignment-generator). Instead of a browser app calling LLM APIs, it runs as an interactive conversation inside Claude Code itself.

## Usage

```
/alignment-interview
```

The skill walks through 10 interview domains conversationally, generating follow-up questions that probe tensions and contradictions. After all domains, it synthesizes two output files:

- `alignment-profile.md` — comprehensive universal alignment profile
- `soul-section.md` — compact section for AI agent system prompts (< 500 words)

## Skill Location

`.claude/skills/alignment-interview.md`

## Key Design Decisions

- Questions are embedded in the skill file (not a separate data module) for portability — the entire tool is one markdown file
- Follow-up questions are generated live based on answers, not pre-scripted
- Synthesis looks for actual operating values, not aspirational ones — contradictions and hedges reveal more than direct claims
- The SOUL.md section follows the values-over-rules philosophy: 3-5 core values beat an exhaustive rulebook
