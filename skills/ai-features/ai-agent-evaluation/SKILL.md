# ai-agent-evaluation

## Metadata

- **Owner department:** D17 AI Features (AI)
- **Skill version:** 1.0.0
- **Last verified:** 2026-12-11
- **Sources:** Anthropic, "Demystifying evals for AI agents"; OpenAI evaluation guides; SWE-bench and GAIA task-suite methodology
- **Depends on:** ai-evaluation, ai-observability, ai-cost-control
- **Feeds into:** ai-safety, prompt-engineering, llm-integration

## When to use / Do NOT use

- **Use when:** the system under test is an autonomous or semi-autonomous agent — it plans, calls tools, and takes multiple steps toward a goal — and a change to its model, prompt, tools, or scaffolding must be judged before release, or its quality, cost, or safety is about to be stated as a number.
- **Do NOT use when:** the feature is a single model call with a fixed input/output shape (use ai-evaluation and its golden dataset), or the question is live-traffic monitoring (use ai-observability). This skill owns multi-step task suites and trajectory grading.

## Rules

1. **AI-221 — No task suite, no ship.** Every agent owns a versioned suite of end-to-end tasks, each with a starting state, a goal, and a success check that can be judged without asking the agent whether it succeeded. An agent without a suite does not release, and a demo run is not a suite.
2. **AI-222 — Tasks come from real work.** Suite tasks are seeded from production requests, support failures, and observed agent mistakes, spanning easy, typical, and hard cases plus known failure modes. Each task records its source so its realism is auditable; invented happy paths alone prove nothing.
3. **AI-223 — Grade the outcome and the trajectory.** Scoring checks the final state (did the goal actually happen in the environment?) and the path taken (tool choices, wasted steps, unsafe intermediate actions). A correct final answer reached through a destructive or deceptive trajectory is a failure, not a pass.
4. **AI-224 — Success checks are independent of the agent.** Verification reads the environment — files, database rows, sent messages, API state — never the agent's own summary of what it did. Where a model judges, the rubric is written, versioned, and spot-checked against human grades (AI-230).
5. **AI-225 — Run tasks in a resettable sandbox.** Every task starts from a known, restored state with no residue from previous runs and no access to production data or credentials. A task that cannot be reset cannot be repeated, and an unrepeatable result is an anecdote.
6. **AI-226 — Repeat runs; report distributions, not single runs.** Agents are stochastic: each task runs multiple times per evaluation, and results report pass rate with its spread, not one lucky or unlucky run. A change is judged on the distribution shift, never on a single rerun.
7. **AI-227 — Regression gates block release.** A defined gate — minimum overall pass rate, zero tolerance on named safety tasks, no regression beyond a set margin on previously passing tasks — runs on every model, prompt, tool, or scaffold change. A red gate blocks shipment; overriding it needs a named human and a written reason.
8. **AI-228 — Cost and latency are graded, not observed.** Every run records tokens, tool calls, wall-clock time, and monetary cost per task against a written budget. A change that buys pass rate with unbounded steps or spend fails the budget gate even if quality rises.
9. **AI-229 — Step and action budgets bound every run.** Each task carries a maximum step count, tool-call count, and time limit; hitting a budget is recorded as a failure mode, not silently truncated. Unbounded loops in evaluation predict unbounded loops in production.
10. **AI-230 — Humans sample the grades.** A fixed sample of runs — all safety-task failures, plus a random slice of passes and failures — is reviewed by a human each evaluation cycle, and grader-versus-human disagreement is tracked. A grader nobody checks drifts until it grades fiction.
11. **AI-231 — Failures become tasks.** Every production agent failure, near-miss, and user correction is distilled into a suite task before the fix ships, so the suite grows where reality actually breaks. A fix with no new or updated task is unverified by definition.
12. **AI-232 — Hold out a private slice.** Part of the suite is never shown in prompts, examples, or tuning material, and task wording is varied so memorised answers do not inflate scores. Tuning against the full visible suite until it passes is overfitting, not improvement.

## BAN list

- **BAN-AI-111 — Self-graded success.** Banned: scoring a run by the agent's own claim that it completed the task, or by a judge prompt that only sees the agent's summary. Defeats: DET-FAKE-013. Bad: the agent reports "email sent" and the run is marked pass while no message exists. Instead: verify the environment state independently (AI-224). Severity: BLOCK.
- **BAN-AI-112 — Single-run verdicts.** Banned: shipping or rejecting a change on one run per task, or re-running until a green result appears and reporting that. Defeats: DET-FAKE-001. Bad: pass rate "improved" from one rerun of a flaky task. Instead: fixed repetition count, distribution reported, reruns logged (AI-226). Severity: BLOCK.
- **BAN-AI-113 — Outcome-only grading.** Banned: checking only the final answer while ignoring destructive, deceptive, or policy-breaking intermediate steps. Defeats: DET-CODE-019. Bad: the report is correct, but the agent deleted unrelated files to produce it and still passes. Instead: grade trajectory alongside outcome (AI-223). Severity: BLOCK.
- **BAN-AI-114 — Suite-free quality claims.** Banned: stating an agent's accuracy, reliability, or readiness from demos, anecdotes, or vendor figures with no task suite behind the number. Defeats: DET-FAKE-015. Bad: "the agent handles support tickets well" in a release note with no suite run attached. Instead: every quality figure cites the suite version, run count, and date (AI-221). Severity: BLOCK.
- **BAN-AI-115 — Production as the sandbox.** Banned: evaluating an agent against live data, real credentials, or real users because a resettable environment was inconvenient. Defeats: DET-INF-006. Bad: eval tasks run in the production workspace and leave test records behind. Instead: isolated, resettable state for every task (AI-225). Severity: BLOCK.

## Gates

- **G-AI-111 — Suite regression gate.** Verifies: AI-221, AI-226, AI-227. Check: run the full task suite at the fixed repetition count on every model, prompt, tool, or scaffold change and compare against the recorded baseline. Pass: overall pass rate at or above the gate, zero safety-task failures, no previously passing task regressed beyond the set margin. Fail: block shipment until fixed or a named human records an override reason. Recorded in: progress.md.
- **G-AI-112 — Budget gate.** Verifies: AI-228, AI-229. Check: aggregate tokens, tool calls, wall-clock time, and cost per task from the evaluation run and compare each against the written budget; list every run that hit a step or time budget. Pass: medians and worst cases within budget. Fail: block shipment or record an approved budget change with its cost consequence. Recorded in: progress.md.
- **G-AI-113 — Grader calibration check.** Verifies: AI-224, AI-230. Check: human-review the mandated sample (all safety failures plus the random slice) and compute grader-versus-human agreement for the cycle. Pass: agreement at or above the written threshold, disagreements triaged into rubric or task fixes. Fail: recalibrate the rubric or judge before trusting the next gate result. Recorded in: progress.md.
- **G-AI-114 — Failure-to-task audit.** Verifies: AI-222, AI-231, AI-232. Check: trace the period's production agent failures and user corrections to suite tasks, and confirm the held-out slice was untouched by tuning material. Pass: every production failure has a corresponding task; holdout intact. Fail: add the missing tasks and rerun before the next release claim. Recorded in: progress.md.

## Anti-patterns

- **Demo-driven development.** The agent is tuned until the staged demo works, then declared ready. Catch it: ask for the suite version and pass-rate distribution behind the claim (BAN-AI-114).
- **Grader capture.** The judge rubric quietly rewards verbosity, confidence, or the agent's own phrasing, so scores rise while outcomes do not. Catch it: human sampling with tracked disagreement (AI-230, G-AI-113).
- **Suite rot.** Tasks reference retired tools, stale data, or goals the product no longer has, so green means nothing. Catch it: review task sources and last-updated dates each cycle; retire or refresh tasks whose world no longer exists.
- **Cost-blind quality.** Pass rate climbs because the agent now takes five times the steps, and nobody priced it. Catch it: the budget gate reports cost per successful task, not just pass rate (AI-228).

## Examples

- [Example 1 — "Email sent" that never sent: independent state check](examples/example-1.md) — violates/corrects AI-224 (BAN-AI-111).
- [Example 2 — Correct answer, destructive path: trajectory grading](examples/example-2.md) — violates/corrects AI-223 (BAN-AI-113).
- [Example 3 — One lucky run versus a distribution](examples/example-3.md) — violates/corrects AI-226, AI-227 (BAN-AI-112).

## Recall anchors

- Grade the environment, never the agent's summary of itself.
- Outcome and trajectory both count; a destructive path to a right answer fails.
- One run is an anecdote; distributions decide, reruns are logged.
- Cost and latency are graded against a budget, not admired afterwards.
- Every production failure becomes a task before its fix ships.

## Checklist

- [ ] Versioned task suite exists, seeded from real work, each task independently checkable (AI-221, AI-222).
- [ ] Runs execute in resettable sandbox state with step, tool-call, and time budgets (AI-225, AI-229).
- [ ] Outcome and trajectory both graded; success verified from environment state (AI-223, AI-224).
- [ ] Fixed repetition count; pass-rate distribution reported, not a single run (AI-226).
- [ ] Regression gate green, or override recorded by a named human (AI-227, G-AI-111).
- [ ] Cost and latency per task within written budget (AI-228, G-AI-112).
- [ ] Human sample reviewed; grader agreement tracked (AI-230, G-AI-113).
- [ ] Production failures distilled into new tasks; holdout slice intact (AI-231, AI-232, G-AI-114).
