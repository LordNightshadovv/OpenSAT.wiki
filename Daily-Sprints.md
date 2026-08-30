# Daily Sprints

## Purpose

A Daily Sprint is OpenSAT’s short, adaptive practice loop. It gives the learner one useful intervention within a planned 20-minute budget instead of maximizing question count.

The sprint uses:

- Current section and skill evidence
- Recent correctness and omissions
- Timing and rereading
- Confidence and answer changes
- Help use and fatigue
- Open review items
- Provisional error signatures
- The learner’s score-band prior

The score band is a starting prior, not a fixed curriculum.

## The 20-minute contract

A standard sprint contains exactly 20 planned minutes:

- One coherent activity, or
- Two substantial activities

Retrieval, calibration, timing, reflection, and near-miss capture are embedded inside the activity. They are not turned into a distracting chain of tiny stop-and-start tasks.

Every activity has:

- A purpose
- A selection reason
- A success criterion
- An exit condition

Optional on-demand work is separate. It never silently extends or changes the Daily Sprint.

## Band-adaptive defaults

| Section band | Typical emphasis |
| --- | --- |
| 600–640 | Explicit teaching, bilingual clarification, worked examples, blocked practice, and slower fading |
| 650–690 | Procedure reliability, rule retrieval, distractor analysis, delayed review, and guided fading |
| 700–740 | Difficult distinctions, interleaving, contrastive examples, transfer, and efficiency |
| 750–800 | Near-miss analysis, calibration, realistic timing, rare traps, fatigue, and variance reduction |

These defaults describe the form of support, not the learner’s entire curriculum.

## How a sprint is selected

1. Load the learner’s current profile, review queue, test date, skill stages, and practice preferences.
2. Review recent evidence and identify the smallest high-value intervention.
3. Use the score-band prior together with skill-specific evidence to set the target and stretch difficulty.
4. Select original simulated practice or authorized diagnostic material for the purpose.
5. Define the success criterion and exit condition before practice begins.
6. Record timing, confidence, answer changes, fatigue, and outcome after completion.
7. Offer an optional follow-up when the evidence indicates a current issue.

Difficulty recommendations control future item selection. They do not rewrite an already-issued sprint and are not official score estimates.

## After the sprint

After a persisted sprint or activity result, OpenSAT can call `get_on_demand_recommendations`.

A high overall accuracy rate does not suppress follow-up when the learner is:

- Incorrect or omitting answers
- Correct but slow
- Correct but uncertain
- Changing answers without stronger evidence
- Dependent on help
- Carrying due review

A clean run of fast, confident, stable correct answers may correctly produce no issue-specific session. Older diagnostic evidence is not reopened as a current weakness without newer supporting evidence.

## Learning design

Daily Sprints use retrieval practice, worked examples, gradual fading, contrastive examples, interleaving, variable practice, transfer, deliberate practice, and confidence calibration.

When a native OpenSAT practice interface is unavailable, Visualize may provide the temporary interaction surface. Only validated derived evidence is persisted.
