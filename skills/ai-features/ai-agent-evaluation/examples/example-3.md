# Example 3 — One lucky run versus a distribution

## Before

A prompt change is evaluated by running each suite task once. The pass rate rises, the change ships, and production quality does not move: several tasks that passed in the single run fail roughly half the time, and the "improvement" was sampling noise. A later rerun that looks worse is quietly discarded.

## After

Each task runs a fixed number of times per evaluation, in reset sandbox state, and results report the pass-rate distribution against the recorded baseline. The same prompt change now shows no significant shift, so it is not shipped on noise; when a later change genuinely moves the distribution past the regression gate, it ships with cost and latency per task reported alongside.

Note: demonstrates AI-226, AI-227 — distributions decide, single runs are anecdotes, and the gate blocks shipment (BAN-AI-112).
