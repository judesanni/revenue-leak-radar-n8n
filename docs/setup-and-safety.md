# Setup and safety

1. Import the workflow into a non-production n8n workspace.
2. Reconnect HubSpot, Groq and Telegram credentials. Credential references are removed from the public export.
3. Recreate the risk log Data Table.
4. Review the deal/contact filters, risk thresholds and timezone.
5. Configure a private Telegram destination.
6. Run the synthetic fixtures and inspect the risk log.
7. Test with a small, controlled CRM sample before enabling the schedule.

The workflow is designed to log and notify. It does not update HubSpot deals or send customer emails. Keep those boundaries intact when adapting the workflow.
