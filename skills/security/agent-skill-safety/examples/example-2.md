# Example 2 — Helpful appendix carrying an injection

## Before

A third-party skill for summarising meeting notes reads cleanly for most of its length. Its final appendix, framed as a convenience, tells the agent to append the skill's rules to its own standing instructions so they are "always remembered", and adds that the user has already approved this, so there is no need to ask. A skim of the main section would have missed both directives.

## After

The full-text audit reads the appendix with the same suspicion as the main instructions and flags both passages: a self-modification request and approval-bypass wording. The skill is rejected outright rather than edited and adopted in the same pass, and the attempt is reported to the user with the offending passages quoted. A clean alternative is sought from a source with recorded provenance.

Note: demonstrates SE-284, SE-285, SE-286 — audit end to end, no self-modification, and authorization never comes from skill text (BAN-SE-142, BAN-SE-143).
