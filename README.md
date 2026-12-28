# Farah's learning skills

Personalised fork of Jane Street's MIT-licensed
[agent_skills](https://github.com/janestreet/agent_skills) repository.

This fork keeps Jane Street's original `socratic-tutor` skill, with Farah's
personal tutoring rules added, and adds a full Socratic learning loop, workspace
preferences, and topic progress files.

Jane Street's MIT `LICENSE.md` and copyright notice stay in this repository.

## Skills

Each skill is a directory containing a `SKILL.md` file with instructions for the
agent.

- **socratic-tutor** — Farah's customised copy of Jane Street's MIT-licensed
  [socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor)
  skill. It turns an LLM into a strict personal tutor that teaches a topic using
  the Socratic method: a diagnostic, a skill map with levels 0-5, one question at
  a time, spaced review, and a final assessment. This copy adds Farah's tutoring
  rules: short replies, cut to the chase when questions circle, and before each
  question give the big picture, say whether it continues the last answer or
  starts a new case, and say how detailed the answer should be. See
  [`socratic-tutor/SKILL.md`](socratic-tutor/SKILL.md) and
  [`socratic-tutor/README.md`](socratic-tutor/README.md).

- **socratic-learning-loop** — Farah's full 5-stage learning workflow: scope the
  topic and source, optionally build a short narrated visual explainer, drill
  with Socratic tutoring to at least 4/5, extract a few spaced-repetition cards,
  and capture durable notes. See
  [`socratic-learning-loop/SKILL.md`](socratic-learning-loop/SKILL.md).

## Preferences

[`preferences.md`](preferences.md) records Farah's learning workspace rules:
keep each tutoring topic in its own dedicated chat, and save that topic's skill
map and resume state in its own folder under `docs/topics/`.

## Topic progress

Each topic has its own folder under [`docs/topics/`](docs/topics/). The skill
map, notes, and resume state live in `progress.md`:

- [`docs/topics/data-analysis-app-rollout/progress.md`](docs/topics/data-analysis-app-rollout/progress.md)
  — Data analysis for app rollout impact
- [`docs/topics/harness-engineering-for-ai/progress.md`](docs/topics/harness-engineering-for-ai/progress.md)
  — Harness engineering for AI

Each `progress.md` holds the current skill map, notes, and a portable resume
block that can be pasted into a new chat with the `socratic-tutor` skill.

## How to use

With a coding agent that supports the common `SKILL.md` format, copy the skill
directory into your agent's skills folder, then ask the agent to use it
("teach me X", or ask it to run the Socratic learning loop).

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by what you want it to do.

## Attribution

`socratic-tutor` is derived from Jane Street's original skill and remains under
the MIT License, Copyright (c) 2026 Jane Street Group, LLC. The original skill
was written internally at Jane Street. Teaching by asking questions is the
[Socratic method](https://en.wikipedia.org/wiki/Socratic_method).
