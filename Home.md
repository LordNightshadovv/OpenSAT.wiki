# OpenSAT

OpenSAT is a local-first, bilingual SAT Reading and Writing diagnostic and deliberate-practice plugin. It is designed to help a learner understand why a response went wrong, test the smallest useful intervention, and improve through short, evidence-based practice.

OpenSAT is not a question bank, an official-score predictor, a credential scraper, or a score-gain guarantee.

## Plugin functions

- [Onboarding](Onboarding) — establishes a provisional learner model, preferences, score context, and practice constraints.
- [Daily Sprints](Daily-Sprints) — adaptive 20-minute practice with explicit purpose, success criteria, and exit conditions.
- [On-Demand Sessions](On-Demand-Sessions) — optional follow-up work selected from current response evidence after a sprint or activity.
- [Mistake Autopsy](Mistake-Autopsy) — separates observed facts from provisional hypotheses and recurring error signatures.
- [Strategy Labs](Strategy-Labs) — compares solving procedures in small paired or counterbalanced trials.
- [Progress Review](Progress-Review) — compares official evidence, transfer, timing, confidence, recurrence, and variance.
- [Learner Model and Diagnostics](Learner-Model-and-Diagnostics) — tracks skill stage, timing, confidence, response stability, review, and evidence provenance.
- [Learning Design and Materials](Learning-Design-and-Materials) — explains the cognitive-science and instructional principles behind the tracks.
- [Practice Scan and Privacy](Practice-Scan-and-Privacy) — defines the user-authorized, read-only boundary for importing derived evidence from completed practice.

## Personalization principle

The learner's score band is a starting prior, not a fixed curriculum. It mainly sets the default level of scaffolding and challenge:

- Lower bands receive more explicit teaching, worked examples, bilingual clarification, and slower fading.
- Middle bands receive procedure reliability, retrieval, distractor analysis, interleaving, and transfer.
- Higher bands receive difficult distinctions, near-miss analysis, calibration, realistic timing, and variance reduction.

The specific target is chosen from the learner's current mistakes, omissions, slow-but-correct responses, uncertainty, answer changes, help use, due reviews, and autopsy evidence. High accuracy alone does not suppress an issue-specific follow-up when another signal shows fragility.

## Learning loop

1. Establish a provisional learner model.
2. Observe a response and preserve only safe derived evidence.
3. Ask the smallest reasoning questions that reduce diagnostic uncertainty.
4. Choose a targeted intervention.
5. Revisit through retrieval, spacing, transfer, timing, and confidence calibration.
6. Confirm a broader pattern only when recurring evidence supports it.

## Learning-science foundations

The design uses retrieval practice, spacing, worked examples, gradual fading, contrastive examples, interleaving, variable practice, near/far transfer, deliberate practice, and metacognitive calibration. These are operational design choices and hypotheses to evaluate, not claims that the prototype has already proven an effect.

## Repository boundary

This repository is the installable plugin source. Personal learner data stays local to the learner's machine in the OpenSAT application-data directory. The repository contains no personal SAT workspace, learner profile, browser capture, runtime database, credentials, or copied College Board question content.

See the [source repository](https://github.com/LordNightshadovv/OpenSAT) for the manifest, skills, local MCP companion, tests, schemas, and design documents.
