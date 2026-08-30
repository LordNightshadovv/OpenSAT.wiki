# Mistake Autopsy

## Purpose

Mistake Autopsy analyzes an incorrect, omitted, slow, uncertain, or changed response.

The goal is not to explain the answer immediately. The goal is to determine what the learner actually did and identify the smallest useful intervention.

## The three evidence layers

Every autopsy separates:

1. **Observed fact** — what the response, timing, confidence, or explanation directly shows.
2. **Diagnostic hypothesis** — a possible mechanism explaining the observation.
3. **Confirmed recurring pattern** — a mechanism supported by repeated evidence.

A single miss can create a provisional hypothesis. It cannot establish a broad confirmed weakness.

## Adaptive prompts

OpenSAT asks only the questions that reduce uncertainty:

- What did you think the question was asking?
- What evidence or grammatical structure did you use?
- Which options were you deciding between?
- How confident were you?
- Did rereading, time pressure, or an answer change affect the decision?

The assistant asks these questions before delivering a full explanation.

## Example mechanisms

- `qualifier_omission`
- `unsupported_strengthening`
- `scope_expansion`
- `task_goal_drift`
- `structural_misparse`
- `premature_answer_selection`
- `weak_evidence_threshold`
- `unsupported_answer_change`
- `time_triggered_rushing`
- `overconfidence`
- `vocabulary_neighbor_confusion`

“Careless” is not a terminal diagnosis. It must be replaced by an observable mechanism and condition.

## Output format

A useful autopsy returns:

- Observed fact
- Current hypothesis and confidence
- Evidence for and against
- Student-facing guardrail
- Next review or transfer condition

The autopsy can trigger an On-Demand Session:

- Miss or omission → worked example and near transfer
- Slow correctness → retrieval and precision work
- Uncertain or changed correctness → calibration and contrast
