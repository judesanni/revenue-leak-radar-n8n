# Architecture

Scheduled HubSpot scan -> fetch deals and contacts -> deterministic risk checks -> Groq risk explanation -> finalise risk record -> upsert risk log -> merge daily risk items -> build digest -> send Telegram notification when risks are present.

A separate synthetic fixture route runs scenario checks without relying on live customer records.

## Processing principles

- CRM fields and timestamps are the evidence.
- Deterministic rules identify the risk condition.
- AI adds a readable explanation and possible next action.
- The risk log records findings for review.
- The daily digest helps an operator prioritise follow-up.
