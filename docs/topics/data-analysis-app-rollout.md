# Topic 1: Data analysis for app rollout impact

**Goal:** Master data analysis to evaluate the work impact of a newly rolled-out operator-training app (whether training levels operators up and improves product quality).
**Target mastery:** 5/5 on all subskills
**Status:** Active (Module 1: Metric framing & baselines)

## Skill map

```
Topic: App rollout impact analysis          overall: █░░░░░░░░░ 10%
-------------------------------------------------------------------
Metric framing & baselines    [██░░░░░░░░]  1/5  <- current focus
Data audit & logging checks   [██░░░░░░░░]  1/5
Distributions & segmentation  [░░░░░░░░░░]  0/5
Isolating rollout impact      [░░░░░░░░░░]  0/5
Confounding & bias            [██░░░░░░░░]  1/5
Statistical significance      [░░░░░░░░░░]  0/5
-------------------------------------------------------------------
```

## Notes & progress

- **Strengths from diagnostic:** Separates surface activity from real outcomes (training leading to better product quality); naturally questions comparability across teams and unlogged activity.
- **Key gaps to build:** Formal metric definitions (numerators, denominators, units, guardrails, baselines), reading distributions vs averages, causal isolation designs, statistical significance vs noise.
- **Covered so far (Metric framing & baselines):**
  - Why module completion rate fails as a primary metric (measures attendance, not skill gain).
  - Why tracking only 6-month product quality fails (other variables confound attribution, plus no early signal).
- **Current open question:** For the operator-training app, propose one specific, measurable leading indicator and one specific, measurable lagging indicator, and explain why the first should predict the second.

## Portable resume block

Paste this into a new chat (using the [socratic-tutor](/cursor/stores/self/docs/socratic-tutor/SKILL.md) skill) if you want a dedicated chat for this topic:

```
resume from:
Topic: Data analysis for app rollout impact (operator-training app -> product quality)
Target: 5/5 mastery
Skill map:
- Metric framing & baselines: 1/5 (current focus)
- Data audit & logging checks: 1/5
- Distributions & segmentation: 0/5
- Isolating rollout impact: 0/5
- Confounding & bias: 1/5
- Statistical significance: 0/5
Notes:
- Diagnostic complete (4 questions). Good product intuition (outcomes vs activity) and spots team comparability / logging gaps. Gaps: distributions (missed mean vs median/skew), causal isolation designs, statistical significance (missed sample-size noise on 14% vs 10%, n=100).
- Covered in Metric framing & baselines: flaw of completion rate alone; flaw of 6-month product quality alone. User brought up leading vs lagging metrics.
- Next prompt waiting on user: propose one specific, measurable leading indicator and one specific, measurable lagging indicator for the operator-training app, and explain why the first should predict the second.
```
