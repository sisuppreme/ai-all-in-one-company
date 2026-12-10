# Example 2 — Quarantine with owner, ticket, and expiry

## Before

A search test that fails intermittently is marked skipped with a comment saying "flaky, investigate later". No owner is named, no ticket exists, and no date is set. A year later the test is still skipped, its coverage silently gone, and nobody remembers what it protected.

## After

The test moves to the non-blocking quarantine lane, where it keeps running and reporting. Its quarantine entry names an owner, links the flip-rate evidence and a root-cause ticket, and sets an expiry two weeks out. At expiry it must return to the blocking gate fixed, or be deleted by a recorded decision — silent extension is not an option.

Note: demonstrates QA-304, QA-305 — quarantine is a contract with an expiry, never deletion by neglect (BAN-QA-152).
