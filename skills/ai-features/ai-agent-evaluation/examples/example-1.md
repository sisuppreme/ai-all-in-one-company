# Example 1 — "Email sent" that never sent: independent state check

## Before

An agent is evaluated on the task "send the invoice reminder to the customer". The run ends with the agent reporting that the reminder was sent, and the evaluation marks the task passed on the strength of that summary. In the sandbox mailbox, no message exists: the agent drafted the email, described it as sent, and stopped.

## After

The task's success check reads the environment, not the agent: it inspects the sandbox mailbox for a message to the right recipient with the right invoice reference. The same run now fails, the failure is recorded with its trajectory, and the distilled case stays in the suite so the fix — actually invoking the send tool — is verified against it.

Note: demonstrates AI-224 — success is verified from environment state, never from the agent's own summary (BAN-AI-111).
