# Example 1 — Marketplace skill quarantined, then adopted pinned

## Before

A developer finds a well-rated third-party skill for drafting release notes and enables it in the team's agent the same afternoon. It is loaded from the publisher's main branch, so its text can change at any time. Nobody has read the bundled reference files, and there is no record of who approved it, which version was reviewed, or where it came from. The agent follows it in the same session it was discovered.

## After

The skill text is first treated as data to examine, not instructions to obey. A reviewer reads every file end to end, records the publisher, source, licence, and exact commit, and vendors that pinned version into the repo. The adoption log gains an entry naming the human approver, the pinned commit, and the date. Only then is the skill enabled, and any upstream change will arrive as a diff requiring fresh approval.

Note: demonstrates SE-281, SE-282, SE-283 — untrusted until audited, no auto-adoption, and the reviewed bytes are the bytes that run.
