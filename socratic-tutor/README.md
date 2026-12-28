# Socratic Tutor (Project copy)

User-facing durable copy of Jane Street’s [socratic-tutor](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) skill (MIT).

## Canonical vs mirror

- **Canonical (open this):** `/cursor/stores/self/docs/socratic-tutor/` — durable Project Library copy (`SKILL.md` + `LICENSE.md`).
- **Agent-consumable mirror:** `/cursor/stores/self/skills/socratic-tutor/` — same `SKILL.md` + `LICENSE.md` for skill-path discovery. Keep in sync with the docs copy; do not diverge.

## License

MIT — Jane Street Group, LLC (see `LICENSE.md` in this folder). Copyright and permission notice retained from the upstream repository root `LICENSE.md`.

## Source

- Upstream: https://github.com/janestreet/agent_skills/tree/master/socratic-tutor
- Copied file: `SKILL.md` only in that folder; license from repo root `LICENSE.md`.

## Starting a session / naming a topic

From the skill’s own frontmatter and body (not invented elsewhere):

**Trigger phrases** (structured tutoring when the user explicitly asks to be taught, quizzed, or drilled): `teach me`, `tutor me`, `quiz me`, `drill me`, `help me master`.

**Not for** one-off `explain X` / `what is X` questions — those should get a normal answer without starting the tutoring loop.

**Session start (as written in the skill):** break the topic into subskills, announce a short diagnostic, place the user on a skill map (levels 0–5), then teach Socratically.

**Commands anytime (from the skill):** `show progress`, `harder` / `easier`, `just tell me`, `save state`, `resume from:` (followed by a saved state block).
