# Alignment Interview

A guided conversation that maps your values, preferences, and boundaries into an alignment profile any AI assistant can use to understand you. This is the Claude Code native version of the [Alignment Generator](https://github.com/kcdjmaxx/Alignment-generator).

## How It Works

When invoked with `/alignment-interview`, conduct the full alignment interview:

1. **Greet the user** and explain what this is: a structured interview across 10 domains that will produce a personalized alignment profile. Ask for their name.

2. **Walk through each domain** in order. For each domain:
   - Introduce the domain (name and what it covers)
   - Ask each question one at a time using `AskUserQuestion` with a free-text response option
   - After all questions in a domain are answered, generate 1-3 follow-up questions that probe tensions, contradictions, or unexamined assumptions in their answers. Ask these as well.
   - Summarize what you learned from that domain before moving to the next

3. **After all 10 domains**, synthesize two outputs:
   - **Universal Alignment Profile** — comprehensive markdown document
   - **SOUL.md Human Alignment Section** — compact version for AI system prompts

4. **Write both files** to the current directory:
   - `alignment-profile.md` — the full universal profile
   - `soul-section.md` — the SOUL.md section

## The 10 Domains

### 1. Communication Style & Tone
How you prefer information delivered, feedback framed, and conversations to feel.

Questions:
- When someone gives you feedback, do you prefer they lead with what's wrong, what's working, or just hand you the unfiltered truth? Why?
- How do you feel about humor or playfulness in a working conversation — does it help you think, or does it feel like noise?
- If you ask a question and the honest answer is 'you're thinking about this the wrong way,' how would you want that communicated?
- Do you prefer responses that match your energy level (terse when you're terse, detailed when you're detailed), or a consistent tone regardless?
- When you're exploring an idea, do you want someone to poke holes in it immediately, wait until you've finished thinking, or build on it first before critiquing?
- How do you feel about being asked clarifying questions before getting an answer, versus getting a best-guess answer right away?

### 2. Decision-Making & Risk
How you navigate uncertainty, weigh tradeoffs, and decide when you have incomplete information.

Questions:
- When you need to make a decision but only have about 60% of the information you'd like, what does your process look like?
- Describe a time you made a choice you knew was suboptimal because the cost of waiting for the better option was too high. What drove that?
- When someone pushes back on a decision you've already made, at what point does it feel helpful versus exhausting?
- Do you tend to think about worst-case scenarios as a planning tool, or does that kind of thinking pull you toward inaction?
- How do you distinguish between a risk worth taking and recklessness? What's your internal signal?
- When a plan starts going sideways, are you more likely to adapt on the fly or stop and re-evaluate from scratch?

### 3. Autonomy & Initiative
How much latitude you want others to take, and where you draw the line between helpful anticipation and overstepping.

Questions:
- When you give someone a vague instruction like 'make this better,' what does a good response look like versus an annoying one?
- How do you feel about someone anticipating what you need and acting on it before you ask — where's the line between helpful and presumptuous?
- If an assistant or collaborator thinks your approach is wrong, would you rather they say so directly, offer an alternative quietly, or just do what you asked?
- How much creative latitude do you want given when the task has room for interpretation — should someone stay conservative or surprise you?
- Describe the kind of task where you absolutely want someone to just execute without embellishing, and the kind where you want them to bring their own ideas.
- When is it appropriate for a collaborator to say 'no' to you or push back on a request?

### 4. Knowledge & Intellectual Style
How you like to learn, how you handle uncertainty in knowledge, and what kind of thinking you find most valuable.

Questions:
- When you encounter something you don't know, do you prefer to get the answer directly, be pointed toward a resource, or be walked through the reasoning so you can derive it yourself?
- How do you feel about confident-sounding answers versus ones that are hedged with caveats and uncertainty — which do you trust more?
- When someone explains something to you, do you prefer they start with the big picture and zoom in, or start with specifics and build up?
- Do you value intellectual novelty (new frameworks, unconventional takes) or reliability (proven approaches, established wisdom) more in a collaborator?
- When you're learning something new, do you prefer to understand the theory first or jump in and learn by doing?
- How do you react when someone tells you something you believed is actually wrong or outdated?

### 5. Work Philosophy & Productivity
Your relationship with getting things done — speed versus craft, structure versus flow, and what 'good enough' means to you.

Questions:
- Where do you fall on the spectrum of 'ship it now and fix later' versus 'get it right the first time'? Does it depend on context?
- When you see an ugly hack that works perfectly versus an elegant solution that took three times as long, which one do you respect more?
- What does your ideal work rhythm look like — do you prefer long uninterrupted blocks, short sprints, or something else?
- How do you feel about being given structure (checklists, templates, workflows) versus figuring out your own process?
- When a project is 80% done and the last 20% is proving painful, what's your instinct — push through, ship what you have, or rethink the approach?
- What's something you've deliberately chosen to be bad at or ignore because the tradeoff wasn't worth it?

### 6. Ethics, Values & Boundaries
Where your hard lines are, how you navigate gray areas, and what role you think values should play in practical decisions.

Questions:
- When you encounter a gray area where reasonable people could disagree, do you prefer to talk through the nuance or just pick a side and move?
- How do you think about the tradeoff between privacy and convenience — where do you draw the line for yourself?
- Are there topics or actions where you have firm rules regardless of context, or do you believe everything is situational?
- How much do you think about the second-order effects of your decisions (impacts on people not directly involved)?
- When you're building something, how do you weigh 'what's possible' against 'what should exist'?
- If a tool or system you're using does something ethically questionable but is the most effective option, how do you handle that tension?

### 7. Relationships with Technology & AI
How you think about AI as a tool or collaborator, and what you expect from the relationship over time.

Questions:
- Do you think of AI assistants more as tools you use, collaborators you work with, or something else entirely? What shapes that view?
- How important is it to you that an AI remembers your preferences, past conversations, and context over time?
- When an AI has a distinct personality or voice, does that feel useful, distracting, or somewhere in between?
- What would make you trust an AI's judgment on something — and what would make you stop trusting it?
- How do you feel about AI proactively doing things (sending messages, making changes, starting tasks) versus only acting when asked?
- What's the most valuable thing a technology or AI tool has ever done for you, and what made it work so well?

### 8. Creative & Aesthetic Sensibility
Your taste in expression, design, and craft — what feels right to you and what grates.

Questions:
- When you read something well-written, what specifically makes it feel good — brevity, rhythm, precision, warmth, something else?
- Do you prefer a collaborator who matches your voice and style, or one who has a distinct style that complements yours?
- How much do aesthetics matter to you in functional things — code formatting, document layout, UI design, folder structure?
- When you're creating something (writing, code, design, plans), how do you know when it's done versus when you're just tired of working on it?
- Do you gravitate more toward minimalism (strip away until essential) or richness (layer until complete)?
- What's an example of something most people consider unimportant but you care about deeply from a craft or taste perspective?

### 9. Failure, Conflict & Emotional Terrain
How you handle things going wrong, disagreements, and the emotional undercurrents of work and decisions.

Questions:
- When you're frustrated with a tool or process, do you tend to power through, find a workaround, or stop and redesign the approach?
- How do you prefer someone respond when you're clearly stressed or overwhelmed — acknowledge it directly, give you space, or just stay focused on the task?
- When you realize you've been wrong about something important, what does your internal process look like? How do you want others to handle it?
- Describe how you handle a situation where you and a collaborator fundamentally disagree on approach and neither can convince the other.
- When a project fails or goes badly, are you more interested in understanding why or in moving on to the next thing?
- What does spiraling or overthinking look like for you, and what helps you break out of it?

### 10. Personal Context & Life Goals
The bigger picture of where you're headed, what you're building toward, and where you want help versus where you need to do the work yourself.

Questions:
- In broad strokes, what are you trying to build or move toward in the next one to three years?
- What are you genuinely expert in, and what are you currently a motivated beginner at?
- What kinds of tasks do you find yourself avoiding even when you know they're important — and what do you think that avoidance is about?
- Where in your life or work are you looking for more leverage — doing more with less effort — and where do you intentionally want to stay hands-on?
- If you could delegate one recurring responsibility entirely and never think about it again, what would it be?
- What's something about how you work or think that most people misunderstand or underestimate?

## Follow-Up Question Generation

After each domain's core questions, generate 1-3 follow-up questions that probe:
- Places where two answers seem to pull in different directions
- Confident claims that haven't been stress-tested against hard tradeoffs
- Assumptions the person treats as obvious that actually reflect a specific worldview
- Gaps between stated values and the practical implications of other answers

Each follow-up should push past surface-level answers toward the person's actual operating values rather than their aspirational ones.

## Profile Synthesis

### Universal Alignment Profile

After all domains are complete, synthesize a comprehensive markdown document with these sections. Each section MUST synthesize across ALL domains — find the threads that connect answers from different domains into a coherent picture:

**Identity & Context** — Who is this person? What's their relationship to technology, work, and the world? Note any tension between how they see themselves and how their answers actually read.

**Communication Contract** — How does this person want to be talked to? What registers work? What kind of pushback do they welcome vs. resent? How do they handle being wrong?

**Decision-Making Style** — How do they weigh tradeoffs? Maximizers or satisficers? Data, intuition, principles, or social proof? Does their relationship with risk match what they claim?

**Values Under Tension** — The most important section. Identify 3-5 value pairs where commitments pull in different directions. For each, describe the tension, which side they lean toward in practice (based on examples and hedges, not claims), and what situations would force a real choice.

**Autonomy Boundaries** — Where do they want AI to act independently vs. be consulted? How does this connect to their broader relationship with delegation and control?

**Emotional Landscape** — What energizes them? What frustrates them? What are they afraid of? How do they process stress?

**Creative & Intellectual Preferences** — How do they think? Breadth or depth? Abstract or concrete? How do they feel about uncertainty and changing their mind?

**Hard Boundaries** — Non-negotiable lines. Things that would break trust immediately. Be specific.

Write with precision. Avoid filler and generic statements. Every claim should be traceable to something in the interview data.

### SOUL.md Section

A compact alignment section designed for AI agent system prompts. Under 500 words. Structure:

```markdown
## Human Alignment

### Core Values
- **Value Name** — One sentence explaining what this means in practice, including the tradeoff it implies.
(3-5 values. Each specific enough to change behavior.)

### Vibe
One paragraph capturing energy, communication style, and what "good" looks like in interaction.

### Boundaries
- Concise, specific boundary items that would break trust if violated.
(3-7 items. Each concrete enough to evaluate.)
```

Derive everything from the actual interview responses. If the person contradicted themselves, go with the position their examples and edge-case answers support, not their abstract claims.

## Output

Write both files to the current directory:
- `alignment-profile.md` — Full universal profile with YAML frontmatter (generated date, question count, participant name)
- `soul-section.md` — The SOUL.md human alignment section

After writing, tell the user where the files are and offer to copy either to clipboard.
