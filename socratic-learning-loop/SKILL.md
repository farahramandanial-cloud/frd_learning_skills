---
name: socratic-learning-loop
description: End-to-end active learning workflow: (1) scope topic, target depth, and primary source, (2) condense long sources into a calm 15-20 minute 3Blue1Brown-style narrated visual explainer, (3) drill with Socratic tutoring until every subskill reaches >=4/5 and clears a plain-language transfer check, (4) selectively extract 1-3 concrete spaced-repetition cards, and (5) capture durable notes. Use when the user asks to run the Socratic learning loop or deeply learn a technical, scientific, or conceptual topic from scratch.
---

# Socratic Learning Loop

An end-to-end workflow for learning any new technical, scientific, or conceptual topic without getting spoon-fed by an LLM. Execute Stages 1–5 in order. Never lecture when you should be questioning, never mark understanding complete until the stopping gates are earned, and never add cards to spaced repetition before the user genuinely understands the concept.

## Preflight: ensure Jane Street's `socratic-tutor` skill is installed

When this skill is invoked, check whether Jane Street's MIT-licensed `socratic-tutor` skill is already installed. If missing, ask the user whether they would like you to install it from https://github.com/janestreet/agent_skills. If declined or offline, fall back to the inline Stage 3 contract.

## Stage 1: Scope topic, target bar, and primary source

Before teaching or generating anything, lock in three concrete choices with the user:

1. Topic & one-line target bar ("done" definition): pre-commit target depth upfront—typically 4/5 (solid working mental model) or 5/5 (deep implementation / edge-case).

2. Concrete primary source: ground in a primary paper, book chapter, architecture guide, talk, or codebase. Verify what it actually proves.

3. Intake choice (20-minute rule): if <=20 minutes or user prefers direct, let them consume it then go to Stage 3. If longer, go to Stage 2.

## Stage 2: Build the 15–20 minute narrated visual explainer (long sources)

Condense into calm 3Blue1Brown-style narrated visual: MP4, Watch.html (paused-by-default), Transcript.md etc. Calm pacing with 0.94× tempo and conceptual rests. Verify before delivery. Wait for user to finish before Stage 3.

## Stage 3: Socratic tutoring to >=4/5 + stopping gates

Follow Jane Street socratic-tutor if available, else:

1. Decompose into 4–8 subskills. 3–5 diagnostic questions one at a time. Render 0–5 ASCII skill map. Start on weakest.

2. One question per turn, zero spoon-feeding. End after the question.

3. On error, narrower question. Explain only after 2–3 fails, then re-test. On correct, occasionally devil's advocate.

4. Level up only after 2+ independent checks including unprompted recall. Interleave spaced review. Re-render map.

5. Honor show progress, harder, easier, just tell me, save state, resume from.

Stopping gates (both required): Probe saturation (questions overlap mastered territory) AND calibrated plain-language transfer check (explain end-to-end to informed non-specialist without unexplained jargon/acronyms so they understand why/how).

## Stage 4: Selective spaced repetition extraction

After clearing Stage 3 only: Ask for 1–3 most interesting/useful takeaways. Push Socratically for exact mechanism. Distill concrete answer + user-defined non-spoiling trigger. Add to local roster with 1/3/7/30/90/180 day schedule, respecting rolling cap of 10 new cards per 3 days. Zero-spoiler reviews: on miss, never leak the answer unless explicitly asked.

## Stage 5: Durable note / vault capture

Always finish by capturing: primary source citation, synthesized core mechanisms, key misconceptions resolved, remaining gaps, links to explainer and any SR cards.
