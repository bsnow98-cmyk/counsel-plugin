---
name: counsel
description: Convene a 5-skeptic council to stress-test a decision, idea, or plan. Five independent skeptics attack from different angles in parallel (technical, market, resource, premise, execution), then synthesize what survives. Use when asked to "counsel", "council", "convene the counsel", "stress test this", "red team this", "what could go wrong", "poke holes", or when the user is about to make a big decision and wants adversarial review.
user-invocable: true
argument-hint: "<question or decision> — what to stress-test"
---

# /counsel: The 5-Skeptic Council

A red-team panel for decisions. Not a consensus engine — a disagreement-surfacing engine. Five skeptics each attack from a different angle, in parallel, without seeing each other's reasoning. Then you see what survives the gauntlet.

## When to use

- Before a meaningful commit: launching a feature, killing a feature, raising prices, hiring, rewriting, partnering, big architectural choice.
- When the room is too quiet — everyone's nodding and you suspect groupthink.
- When you're already 80% decided and want a real check before pulling the trigger.

**Not for:** small reversible decisions, code style debates, things you can A/B test cheaply. The skill has overhead — use it when the cost of being wrong is real.

## Differentiator

| Skill | Shape | Purpose |
|-------|-------|---------|
| `/autoplan` | Sequential reviews on a plan file | Lock in execution |
| `/plan-ceo-review` etc. | One advisor at a time | Deep on one dimension |
| `/codex` | Second opinion from another model | Sanity check |
| `/counsel` | **5 parallel skeptics, adversarial** | **Stress-test before committing** |

## The Five Skeptics

Each skeptic is invoked as a separate `Agent` call (general-purpose subagent) with a tightly scoped persona prompt. They run **in parallel** — single message with 5 tool calls.

| # | Skeptic | Attack angle |
|---|---------|--------------|
| 1 | **Technical Skeptic** | Will it actually work? What breaks under load, edge cases, or in 6 months? What's the hidden complexity being waved away? |
| 2 | **Market Skeptic** | Who actually wants this? Where's the demand evidence? Why hasn't someone done this already, or why did they fail? |
| 3 | **Resource Skeptic** | Is the cost/time honest? What's the real opportunity cost? What are you NOT doing because you're doing this? |
| 4 | **Premise Skeptic** | Is the framing wrong? Are we solving the right problem? What unstated assumption, if false, kills this? |
| 5 | **Execution Skeptic** | Can *this team, right now* actually pull this off? What's missing — people, skills, focus, distribution, runway? |

## Procedure

### Step 1 — Capture the question

If the user invoked `/counsel` with no argument, ask them in one sentence: "What decision should the council stress-test?" Don't ask follow-ups about scope, context, or success criteria — that's the user's job to put in the question. The council works with what's given.

If the question is shorter than ~10 words, ask once for one or two sentences of context. Otherwise proceed.

### Step 2 — Fan out to 5 skeptics in parallel

Send a **single message** with 5 `Agent` tool calls. Each gets the same question and ONE skeptic persona. They do not see each other's outputs.

Use `subagent_type: "general-purpose"` for all five. Each prompt should:
- State the persona and attack angle (from the table above)
- Pass the user's question verbatim
- Demand a structured response: **Verdict** (kill / proceed-with-changes / proceed) + **Top 3 attacks** (concrete, not generic) + **What would change my mind** (the falsifier)
- Cap at ~250 words. Adversarial, not exhaustive.

Example skeptic prompt:

```
You are the Technical Skeptic on a 5-person red-team council. Your job is to attack the
following decision from a TECHNICAL angle ONLY — will it actually work? What breaks
under load, edge cases, in 6 months? What hidden complexity is being waved away?

Decision under review:
"<verbatim user question>"

You have not seen the other skeptics. Do not hedge, do not be balanced, do not list
positives. Your role is adversarial. If you cannot find a technical attack, say so —
do not invent one.

Respond in this exact structure, max 250 words:

**Verdict:** kill | proceed-with-changes | proceed
**Top 3 technical attacks:** (concrete and specific to this decision, not generic
software-engineering wisdom)
1. ...
2. ...
3. ...
**What would change my mind:** (one specific piece of evidence that, if true, would
flip my verdict)
```

The other four skeptics are identical templates with the persona and attack angle swapped.

### Step 3 — Synthesize

Once all 5 return, produce a synthesis with this structure:

```
## Council Verdict

**Tally:** kill: N | proceed-with-changes: N | proceed: N

## Where the council agrees
- [bullet] — flagged by Technical, Resource, Execution

## Where the council disagrees
- [Skeptic A says X / Skeptic B says opposite] — note the disagreement; do not resolve it

## The strongest attack
[The single most concrete, specific objection from across all five — quote it directly]

## The cheapest test
[One concrete experiment or piece of evidence that would resolve the most disagreement
or kill the weakest assumption. If multiple skeptics named the same falsifier, that's
the test.]

## My read
[2-3 sentences. NOT a vote — a synthesis. What pattern do you see across the five?
What's the user actually deciding here?]
```

### Step 4 — Hand back, do not act

`/counsel` is advisory. Do not start implementing changes, do not edit files, do not
spawn `/autoplan` automatically. End with: "Want to proceed, kill it, or run the
cheapest test first?"

## Rules

- **Parallel, not sequential.** The five skeptics MUST be invoked in a single message with 5 tool calls. Sequential invocation contaminates later skeptics with earlier framings.
- **No cross-pollination.** Do not pass any skeptic's output into another's prompt. Independence is the whole point.
- **No consensus engineering.** If they split 3-2 or 2-2-1, surface that — don't smooth it into a recommendation.
- **Quote, don't paraphrase.** In the synthesis, quote the strongest attacks verbatim. Paraphrasing dilutes adversarial signal.
- **Don't add a sixth voice.** You (the orchestrating Claude) are not a skeptic. You are the synthesizer. Your "My read" is a pattern observation, not a vote.
- **If a skeptic returns weak/generic attacks**, say so in the synthesis ("Market Skeptic returned generic objections, low signal"). Don't pretend all five voices are equally strong.

## Failure modes to watch for

- **Skeptics agreeing too neatly** → likely the question was framed in a leading way. Flag this in the synthesis.
- **All five return "proceed"** → either it's genuinely a strong decision, OR the question was too narrow to attack. Note which.
- **All five return "kill"** → strong signal to actually kill or fundamentally reframe. Don't soften this.
