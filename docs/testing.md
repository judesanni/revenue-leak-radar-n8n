# Testing with synthetic fixtures

The workflow contains a synthetic scenario route for checking risk detection without relying on live customer records.

Recommended checks:
1. Confirm each fixture triggers only its expected risk category.
2. Confirm a clean fixture produces no false-positive risk.
3. Verify risk records are upserted without duplication.
4. Confirm the digest is sent only when there are risk items.
5. Check that the AI explanation does not introduce facts absent from the fixture.
6. Keep real CRM data and test fixtures clearly separated in the destination workspace.

Do not publish real HubSpot records, contact details or customer communications as test evidence.
