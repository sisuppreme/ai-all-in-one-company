# Example 1 — Re-run to green, evidence destroyed

## Before

A CI build goes red on a checkout test. The developer re-runs the pipeline; it passes on the second attempt and the change merges. Nothing records the failure, so the test's history shows only green, the flake is never counted, and the same test keeps taxing every subsequent build with silent retries.

## After

Every attempt is recorded in the per-test history, and the pass-after-failure is counted as a flake event. The weekly flip-rate report surfaces the checkout test above threshold, a ticket is opened with the pass/fail evidence attached, and the test enters quarantine under contract while its cause is investigated.

Note: demonstrates QA-302, QA-303 — flakiness is measured from history, and a pass after a retry is a flake event, not a pass (BAN-QA-151).
