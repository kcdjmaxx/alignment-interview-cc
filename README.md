# Alignment Interview for Claude Code

A Claude Code skill that interviews you about your values, preferences, and boundaries, then synthesizes the results into an alignment profile any AI assistant can use to understand how to work with you.

This is the Claude Code native version of the [browser-based Alignment Generator](https://github.com/kcdjmaxx/Alignment-generator).

## Quick Start

1. Clone this repo (or copy `.claude/skills/alignment-interview.md` into any project's `.claude/skills/` directory)

2. Open Claude Code in the project directory

3. Run:
   ```
   /alignment-interview
   ```

4. Answer 60 questions across 10 domains, plus AI-generated follow-ups

5. Get two output files:
   - `alignment-profile.md` — comprehensive alignment profile
   - `soul-section.md` — compact version for AI system prompts

## What It Covers

| Domain | What It Probes |
|--------|---------------|
| Communication Style & Tone | How you want information delivered and feedback framed |
| Decision-Making & Risk | How you navigate uncertainty and weigh tradeoffs |
| Autonomy & Initiative | Where you want AI to act independently vs. ask first |
| Knowledge & Intellectual Style | How you learn and handle uncertainty in knowledge |
| Work Philosophy & Productivity | Speed vs. craft, structure vs. flow |
| Ethics, Values & Boundaries | Hard lines and gray area navigation |
| Relationships with Technology & AI | How you think about AI as tool vs. collaborator |
| Creative & Aesthetic Sensibility | Taste in expression, design, and craft |
| Failure, Conflict & Emotional Terrain | How you handle things going wrong |
| Personal Context & Life Goals | The bigger picture of what you're building toward |

## How It Differs From the Browser Version

- **No API keys needed** — uses Claude Code directly as the AI
- **Conversational** — questions flow naturally in the terminal, not a web form
- **Follow-ups are contextual** — Claude generates probing follow-ups based on your actual answers, looking for tensions and contradictions
- **Single file** — the entire skill is one markdown file, portable to any project

## Using the Output

**`alignment-profile.md`** is a comprehensive document you can share with any AI assistant, paste into system prompts, or keep as a reference.

**`soul-section.md`** is designed to be pasted directly into a `SOUL.md` or `CLAUDE.md` file under `## Human Alignment`. It's under 500 words — optimized for system prompt token budgets.

## Requirements

- [Claude Code](https://claude.ai/claude-code) CLI
