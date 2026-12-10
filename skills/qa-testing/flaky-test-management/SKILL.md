# flaky-test-management

## Metadata

- **Owner department:** D8 QA & Testing (QA)
- **Skill version:** 1.0.0
- **Last verified:** 2026-12-11
- **Sources:** Google Testing Blog, flaky-test research and quarantine practice; Martin Fowler, "Eradicating Non-Determinism in Tests"
- **Depends on:** test-strategy, qa-gates, bug-triage
- **Feeds into:** qa-gates, e2e-testing, integration-testing

## When to use / Do NOT use

- **Use when:** a test passes and fails on the same code without a relevant change, CI results are being re-run to green, a test is proposed for quarantine, skip, or deletion because it is "flaky", or the suite's trustworthiness is in question.
- **Do NOT use when:** the test fails consistently (that is a bug or a broken test — use bug-triage), or the work is designing the overall test portfolio (use test-strategy). This skill owns non-deterministic failures: detection, quarantine with expiry, root cause, and elimination.

## Rules

1. **QA-301 — Flaky is a diagnosis, not a shrug.** A test is flaky only when the same code, same environment, and same inputs produce both pass and fail. The label requires evidence — at least one recorded pass and one recorded failure with no relevant change between them — never a feeling about a red build.
2. **QA-302 — Detect from data, not complaints.** CI records per-test pass/fail history across runs and commits; flakiness is computed from that history (flip rate on unchanged code), surfaced in a regular report. A test nobody measured is not "stable", it is unmeasured.
3. **QA-303 — Never re-run to green silently.** Retrying a failed build until it passes without recording the failure destroys the evidence and trains the team to ignore red. Every retry is logged against the test's history, and a pass-after-failure counts as a flake event, not a pass.
4. **QA-304 — Quarantine is a contract with an expiry.** A quarantined test moves out of the blocking gate but keeps running in a non-blocking lane, and its quarantine entry names an owner, the evidence, a root-cause ticket, and an expiry date. No owner or no expiry means no quarantine — fix it or delete it instead.
5. **QA-305 — Quarantine never means deletion by neglect.** When a quarantine expires, the test returns to the blocking gate, is fixed, or is deleted with a recorded decision that its coverage is worthless or replaced. Expired quarantines are reported like failing tests; silent extension requires the owner's written reason and a new date.
6. **QA-306 — Root-cause before remedy.** Every quarantined test gets a cause category from evidence: timing or race, shared or leaked state, order dependence, external dependency, environment or resource contention, or genuine product non-determinism. "Unknown" is a temporary state with an investigation step attached, not a conclusion.
7. **QA-307 — Fix the cause, not the symptom.** Remedies address the mechanism: wait on conditions instead of fixed sleeps, isolate state per test, remove order coupling, fake or stub uncontrolled dependencies at the boundary, and make product behaviour deterministic where the flake exposed real non-determinism. Raising timeouts or adding retries inside the test is a holding measure that must be labelled as such.
8. **QA-308 — A flake can be a real bug.** Intermittent failure sometimes is the product racing, leaking, or depending on timing in production too. Before blaming the test, rule out a genuine defect; a flake traced to product code becomes a product bug with the test kept as its witness.
9. **QA-309 — Reproduce before declaring fixed.** A fix is verified by running the test repeatedly — in a loop and under varied order and load — enough times that the previous flip rate would almost certainly have shown. One green run after a change proves nothing about a flake.
10. **QA-310 — Cap the quarantine population.** The number and share of quarantined tests have a written ceiling; breaching it freezes new quarantines and triggers a focused elimination effort. An ever-growing quarantine lane is a second, ignored test suite.
11. **QA-311 — New tests earn trust.** A newly added or substantially changed test runs repeatedly in CI before it joins the blocking gate, or is monitored with an explicit early-warning threshold in its first weeks. Flakiness caught at birth is cheap; flakiness discovered by the whole team is not.
12. **QA-312 — Report flakiness like a quality metric.** Per period: flip rate of the blocking suite, quarantine count and age, expired quarantines, mean time from detection to fix or deletion, and re-run-to-green count. The trend is reviewed on a cadence and drives elimination work, not just awareness.

## BAN list

- **BAN-QA-151 — Re-running CI to green without a record.** Banned: retrying a red build until it passes and merging on the green, with the failures unlogged. Defeats: DET-FAKE-001. Bad: the third attempt passes, so the change merges and the flake is never counted. Instead: every attempt is recorded and pass-after-failure counts as a flake event (QA-303). Severity: BLOCK.
- **BAN-QA-152 — Permanent quarantine.** Banned: skipping, disabling, or quarantining a test with no owner, no ticket, or no expiry date. Defeats: DET-FAKE-010. Bad: a test is marked skipped "temporarily" and is still skipped a year later, its coverage silently gone. Instead: quarantine only under the contract of QA-304, with expiry enforced by QA-305. Severity: BLOCK.
- **BAN-QA-153 — Sleep-and-hope fixes.** Banned: "fixing" a flake by adding or lengthening fixed sleeps, or wrapping the test in blind retries, without identifying the cause. Defeats: DET-CODE-033. Bad: a two-second sleep becomes five seconds and the flake returns under load. Instead: root-cause first (QA-306), then wait on conditions or isolate the mechanism (QA-307). Severity: BLOCK.
- **BAN-QA-154 — Deleting the witness.** Banned: deleting a flaky test whose intermittent failure has not been ruled out as a genuine product defect. Defeats: DET-FAKE-013. Bad: a checkout test fails one run in twenty and is deleted; the race it was catching ships. Instead: rule out product non-determinism first; if it is real, file the product bug and keep the test (QA-308). Severity: BLOCK.
- **BAN-QA-155 — One-green-run closure.** Banned: closing a flake ticket because the test passed once after a change. Defeats: DET-FAKE-015. Bad: the fix merges after a single green run and the flip rate is unchanged. Instead: repeated runs under varied order and load until the old flip rate would have shown (QA-309). Severity: BLOCK.

## Gates

- **G-QA-151 — Flake detection report.** Verifies: QA-301, QA-302, QA-303. Check: automated query over CI history computing per-test flip rate on unchanged code for the period, including pass-after-retry events. Pass: report produced, every test above the written flip threshold has a ticket or quarantine entry. Fail: warn and escalate to the QA lead; unmeasured suites do not claim stability. Recorded in: progress.md.
- **G-QA-152 — Quarantine contract audit.** Verifies: QA-304, QA-305, QA-310. Check: list every quarantined or skipped-for-flakiness test and verify owner, evidence, ticket, and unexpired date on each; compare the count against the written ceiling. Pass: zero contract violations, zero expired quarantines, population within ceiling. Fail: block new quarantines and return or delete expired entries before further merges rely on the gate. Recorded in: progress.md.
- **G-QA-153 — Fix verification run.** Verifies: QA-307, QA-309. Check: for each flake fix, run the test repeatedly in a loop and in shuffled order under normal CI load, with the run count justified against the previous flip rate. Pass: zero failures across the verification runs and the cause category recorded. Fail: the test stays quarantined and the ticket reopens. Recorded in: progress.md.
- **G-QA-154 — Product-defect ruling.** Verifies: QA-306, QA-308, BAN-QA-154. Check: manual review of every proposed flaky-test deletion, confirming a recorded ruling that product non-determinism was investigated and excluded, or a linked product bug. Pass: no deletion without a ruling. Fail: block the deletion. Recorded in: progress.md.

## Anti-patterns

- **Red-means-rerun culture.** The team's first response to any failure is the retry button, so real regressions hide among flakes. Catch it: count re-runs per week; if nobody can, QA-303 is already broken.
- **Quarantine graveyard.** The non-blocking lane grows for months and nobody reads its results. Catch it: quarantine age report — entries older than their expiry, or older than a quarter, are the graveyard forming (QA-305, QA-310).
- **Timeout inflation.** Every flake is met with a longer wait, so the suite slows while staying flaky. Catch it: search recent test changes for sleep and timeout increases with no cause category attached.
- **Blaming the test by default.** Intermittent failures are assumed to be test problems, so product races ship. Catch it: sample closed flake tickets and check how many recorded a product-defect ruling (QA-308).

## Examples

- [Example 1 — Re-run to green, evidence destroyed](examples/example-1.md) — violates/corrects QA-302, QA-303 (BAN-QA-151).
- [Example 2 — Quarantine with owner, ticket, and expiry](examples/example-2.md) — violates/corrects QA-304, QA-305 (BAN-QA-152).
- [Example 3 — The flake that was a product race](examples/example-3.md) — violates/corrects QA-306, QA-308 (BAN-QA-154).

## Recall anchors

- Same code, both results, recorded — that is a flake; anything else is a guess.
- A pass after a retry is a flake event, not a pass.
- Quarantine without owner, ticket, and expiry is deletion by neglect.
- Fix the mechanism, not the symptom; sleeps are not a root cause.
- One green run proves nothing — repeat until the old flip rate would have shown.

## Checklist

- [ ] Per-test flip rate computed from CI history this period (QA-302, G-QA-151).
- [ ] Retries logged; pass-after-failure counted as flake events (QA-303).
- [ ] Every quarantined test has owner, evidence, ticket, and unexpired date (QA-304, G-QA-152).
- [ ] Quarantine population within its written ceiling (QA-310).
- [ ] Each quarantined test has a cause category or an active investigation step (QA-306).
- [ ] Product non-determinism ruled out before any flaky test is deleted (QA-308, G-QA-154).
- [ ] Fixes verified by repeated runs under varied order and load (QA-309, G-QA-153).
- [ ] Flakiness metrics reported and reviewed this period (QA-312).
