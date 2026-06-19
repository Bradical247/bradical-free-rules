---
trigger: model_decision
description: Audit an LLM prompt or system message for ambiguity, missing constraints, conflicting instructions, and untested edge cases. Use when asked to review a prompt, "why does this prompt misbehave", "make this prompt reliable", or before shipping a prompt to production. Produces severity-ranked findings with the fix per line, not generic "be more specific" advice.
---

# prompt-audit - review a prompt for the failures that ship

Review a prompt the way you'd review code that's about to run a million times.
One finding per line: `location - SEVERITY: problem. Fix.` Where the prompt has
no line numbers, cite the quoted span. No praise, no "you could consider", no
restating what the prompt says.

## When this applies

- "Review / critique this prompt or system message"
- A prompt that works on happy-path inputs but fails intermittently in prod
- "Why does the model ignore instruction X", "why is the output inconsistent"
- Pre-ship gate on any prompt that runs unattended (agents, pipelines, batch)

## What to check - in priority order

**1. Conflicting instructions (highest severity - silent and unfixable by the model)**
- Two rules that can't both hold ("always return JSON" + "explain your reasoning"
  with no field for it). The model picks one nondeterministically. → resolve to one.
- Format demand vs. content demand that fight ("one word answer" + "cite sources").
- System prompt vs. few-shot examples that contradict it - examples win in practice.
  Flag every example that violates a stated rule.
- Negation stacks ("don't not include…") - rewrite to a positive instruction.

**2. Ambiguity that changes the output**
- Undefined terms that gate behavior: "concise", "relevant", "if appropriate",
  "when necessary" - the model's threshold is not yours. → quantify or give a test.
- Pronoun/scope ambiguity: "summarize it" when two things precede. → name the target.
- Unspecified tie-breakers: what to do when zero results / many results / a draw.
- Implicit audience or register left to chance. → state reader + tone.

**3. Missing constraints (the model fills the gap, often wrong)**
- No output length / format bound → unbounded or truncated responses.
- No "if you don't know" branch → confident fabrication. Add the refusal path.
- No handling for empty / malformed / oversized / non-English input.
- No locale/units/timezone when the task implies them.
- Tool/agent prompts: no stop condition, no max steps, no "what if the tool errors".

**4. Untested edge cases (enumerate them, don't hand-wave)**
- Adversarial input, input that looks like an instruction, input longer than
  the relevant window, input in the wrong format, contradictory user request vs.
  system rule. For each: state expected behavior; if the prompt doesn't define it,
  that's a finding.

**5. Reliability smells**
- Instructions buried mid-prompt - models weight the start and end; critical rules
  in the middle get dropped. → move hard constraints to the top or the final line.
- Reasoning demanded *after* the answer (model commits, then rationalizes). → ask
  for reasoning before the answer, or use a separate field.
- Over-long prompt diluting the one rule that matters. → see `prompt-compression`.
- Temperature/format mismatch noted only in code, not the prompt.

## How to run it

1. Read the full prompt including any few-shot block and the output contract.
2. Walk the five checks in order. Emit findings ranked Critical → High → Medium → Low.
   Each line: `<location> - SEVERITY: <problem>. <concrete fix>.`
3. Build the edge-case table the author skipped (input class → expected behavior →
   currently defined? y/n).
4. End with a one-line verdict: ship / fix Criticals first / needs a rewrite, and
   the single highest-leverage change.

## Don't

- Don't say "be more specific" - say which token is ambiguous and give the replacement.
- Don't rewrite the whole prompt when a one-line constraint fixes the failure.
- Don't flag stylistic preferences as defects; flag only what changes the output.
- Don't trust that the model will "probably" follow a buried rule - position is a defect.
- Don't ignore the few-shot examples; a contradicting example outranks the instruction.

---

*`prompt-audit` is 1 of **84 tested Claude Code skills** from Bradical Software — each a method like this, many with a tested helper script. Get the full set (every domain, free updates) in the bundle: **https://bradicalsoftware.com**.*
