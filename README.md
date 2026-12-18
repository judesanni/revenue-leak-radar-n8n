# Revenue Leak Radar

**A HubSpot pipeline monitor for surfacing follow-up and deal-risk signals.**

Revenue Leak Radar scans HubSpot deal and contact records, applies deterministic risk checks, uses Groq to help explain detected risks and sends a consolidated digest to Telegram. A synthetic test route is included so the logic can be exercised without presenting test fixtures as recovered revenue.

> Portfolio demo: sanitised n8n export from 10 December 2026. Credentials and instance metadata have been removed, and the workflow is set inactive. The demo uses synthetic fixtures and does not claim recovered revenue or improved conversion.

## What it monitors

- Deal records for inactivity, stalled progress and other configured risk signals.
- Contact records for new-lead response gaps.
- A risk log stored in an n8n Data Table.
- A daily digest sent to a configured Telegram destination when risks are present.
- Synthetic scenarios used to test the detection logic.

## Workflow snapshot

One workflow, 20 nodes: HubSpot deal and contact intake, deterministic risk detection, Groq GPT-OSS 20B explanations, risk log upsert, Telegram digest and synthetic test fixtures.

## Operating boundaries

- AI explains and summarises risk signals; it does not determine the underlying CRM facts.
- The workflow logs risks and sends a digest. It does not update HubSpot deals or email customers.
- The synthetic test route is separate from real CRM records.
- The workflow does not calculate recovered revenue or claim business outcomes.

## Repository map

- workflows/revenue-leak-radar.json: sanitised n8n export.
- docs/architecture.md: processing flow.
- docs/risk-signals.md: risk detection and interpretation boundaries.
- docs/testing.md: synthetic test guidance.
- docs/setup-and-safety.md: import and configuration notes.

## Stack

n8n, HubSpot, Groq GPT-OSS 20B, Telegram and n8n Data Tables.

## Importing into n8n

Import the JSON into a non-production workspace, reconnect HubSpot, Groq and Telegram credentials, recreate the target Data Table, configure the destination and test against synthetic fixtures before enabling the schedule.

## Walkthrough

[Watch the Revenue Leak Radar walkthrough on Vimeo](https://vimeo.com/1254108193).

## Snapshot note

This repository represents the archived workflow export, not a verified live deployment. Current activation state and execution counts have not been verified.
