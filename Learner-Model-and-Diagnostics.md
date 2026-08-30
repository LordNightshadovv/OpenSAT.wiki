# Learner Model and Diagnostics

## Purpose

The learner model is persistent, inspectable, and provenance-aware. It records what happened, what may explain it, and what should happen next.

## Core entities

The model separates:

- Learner profile and preferences
- Official and non-official assessments
- Question-response events
- Reasoning responses
- Diagnostic hypotheses
- Recurring error signatures
- Skill stages
- Review queue
- Strategy trials
- Generated-item provenance
- Planned and completed sessions

## Skill progression

OpenSAT uses the following practical progression:

1. **Recognize** — identify the question type or relevant cue
2. **Explain** — articulate the rule, evidence, or reasoning
3. **Execute** — apply the procedure
4. **Transfer** — handle a changed surface, passage, or context
5. **Stabilize** — perform after delay, variation, timing, and confidence calibration

A learner can be at different stages for different skills.

## Tracks are compositional

OpenSAT does not create one fixed “1,300 track” and one fixed “1,500 track.”

Instead:

- Score-band evidence sets an initial difficulty and scaffold prior.
- Skill stage determines the learning operation.
- Current mistakes and response signals select the target.
- Autopsy evidence determines the mechanism and intervention.
- Review and transfer determine whether the skill is retained.

This allows a higher-scoring learner to receive foundational support for one narrow skill while a lower-scoring learner receives challenging work in another reliable skill.

## Evidence boundaries

A confirmed signature requires recurring evidence from multiple events. Official and simulated provenance remain separate.

Correct responses can still be diagnostically important when they are slow, uncertain, changed, overconfident, or dependent on help.

## Local-first privacy

Personal data remains outside the public source repository. Exports exclude passages, question text, answer choices, screenshots, page HTML, credentials, API keys, and temporary browser content.
