---
trigger: model_decision
description: Design an LLM-as-judge that you can trust. Use when asked to "use an LLM to grade", "set up LLM-as-a-judge", "auto-evaluate outputs", or when an eval needs scoring of open-ended quality. Covers bias mitigation (position, verbosity, self-preference), calibration against human labels, and when NOT to use a judge at all.
---

# llm-judge-design - trustworthy LLM-as-judge

An LLM judge is a measurement instrument. Like any instrument it has known biases;
ship it only after you've controlled them and calibrated it against ground truth.
An uncalibrated judge is a confident random-number generator.

## When this applies

- "Have a model grade the outputs" for open-ended tasks (summaries, chat, writing)
- Scaling evals past what humans can hand-grade
- Pairwise model comparisons / preference judging

## First: should you even use a judge?

Use a cheaper, deterministic check instead whenever the output is verifiable:
- Code → run it / run its tests.  SQL → execute it.  JSON → parse + schema-check.
- Math/extraction → exact or numeric match.  Retrieval → check the doc contains it.
A judge is for **genuinely open-ended quality** where no programmatic check exists.
Don't use a judge for objective correctness you can verify directly - you'd be
adding noise and cost to a thing you can check exactly. And never let a single
judge score be the only merge gate.

## Method - in priority order

**1. Give the judge a rubric, not "rate 1-10".**
A bare score is unreproducible. Hand it explicit, atomic criteria (see
`rubric-writer`) and require it to check each one. Prefer **binary/low-cardinality
verdicts** (pass/fail per criterion, or pairwise A/B) over a fine numeric scale -
they're far more consistent across runs.

**2. Control the known biases - these are real and measured:**
- **Position bias:** in pairwise judging the model favors the first (sometimes
  last) option regardless of content. Mitigate: run both orders, average; or
  randomize order and track flip rate. A high flip rate means the judge is guessing.
- **Verbosity bias:** judges reward longer, more elaborate answers even when wrong.
  Mitigate: rubric criterion for concision, or length-match the candidates, and
  watch for score-correlates-with-length.
- **Self-preference / family bias:** a model rates its own (or same-family) outputs
  higher. Mitigate: use a different model family as judge than the one under test;
  at minimum flag it.
- **Sycophancy / leniency:** judges drift toward "looks fine, pass". Mitigate:
  require a stated failure reason before any pass; seed in known-bad items and
  confirm the judge fails them.
- **Formatting/authority cues:** confident tone, citations-shaped text, markdown
  → inflate scores. Tell the judge to verify substance, not presentation.

**3. Force reasoning before the verdict, but score only the verdict.**
Have the judge cite the specific evidence for each criterion *then* emit a
structured verdict. This raises consistency. Parse only the structured field -
never regex a number out of free prose.

**4. Calibrate against human labels - this is non-negotiable.**
Hand-label 50-100 items. Measure judge-vs-human agreement (e.g. Cohen's κ, or
accuracy on the gates). If the judge doesn't agree with humans, its scores are
noise no matter how reasonable they read. Recalibrate when you change the judge
model, its version, or the prompt - a model upgrade can silently move the scale.

**5. Quantify and report judge error.**
Track agreement, position-flip rate, and score variance across reruns. Report eval
results *with* the judge's known error bars. A 2-point "improvement" inside the
judge's noise band is not an improvement.

## Don't

- Don't ship a judge you haven't compared to human labels - you don't know what it
  measures.
- Don't judge a model with itself or its own family without flagging self-preference.
- Don't use raw 1-10 scores as if they're calibrated or linear.
- Don't ignore position order in pairwise - always counterbalance.
- Don't let judge cost/latency make you sample so few items the result is noise.
- Don't use a judge for things you can check programmatically.
- Don't reuse a judge prompt across a model upgrade without re-calibrating.

---

*`llm-judge-design` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
