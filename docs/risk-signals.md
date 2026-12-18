# Risk signals

The workflow evaluates deal and contact records for configurable follow-up and pipeline-risk conditions.

Examples of signal families represented in the logic include stalled deals and limited recent activity, deals with missing or overdue next steps, and newly created leads without timely first response.

The exact thresholds depend on the configured workflow logic and CRM data. Review them against the sales process before production use.

## AI boundary

The deterministic checks establish whether a risk condition is present. Groq is used to explain the signal and suggest a next action. AI output should not be treated as a CRM fact or as proof that revenue has been lost.
