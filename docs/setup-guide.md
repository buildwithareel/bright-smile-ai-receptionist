# Setup Guide

Estimated time: 45 to 90 minutes.

## Prerequisites
- n8n instance with a public HTTPS URL (n8n Cloud or self-hosted)
- Retell AI account and an agent
- Google account (Calendar, Sheets, Gmail)

## Step 1: Import the workflows
In n8n choose **Workflows → Import from File** and import all four files from `workflows/`. Keep the names; the docs refer to them as Workflows 1 to 4.

## Step 2: Create credentials
| Credential | Type | Used by |
|---|---|---|
| `x-nevora-key` | Header Auth (Name `x-nevora-key`, Value = your own long random secret) | Webhooks in Workflows 1, 2, 3 |
| Google Calendar | OAuth2 | Workflows 1, 2, 4 |
| Gmail | OAuth2 | Workflows 3, 4 |
| Google Sheets | OAuth2 | Workflow 4 |

Generate a secret with `openssl rand -hex 32`.

## Step 3: Create the call-log spreadsheet
1. Create a new Google Sheet.
2. Import `templates/call-log-sheet-template.csv` into the first tab.
3. Rename the tab to exactly **`Bright Smile Call Logs`**.
4. Copy the Sheet ID from the URL (`.../d/<SHEET_ID>/edit`).

## Step 4: Configure each workflow
Open the yellow **Configuration** node in each workflow. All settings are described in [configuration.md](configuration.md).

Rules:
- Workflows 1 and 2 must have identical clinic settings. Copy and paste the node.
- Anything left as `CONFIGURE` makes the workflow safely refuse.
- Select the matching credential on the Webhook, Google and Gmail nodes.

## Step 5: Activate and copy URLs
Activate each workflow, then copy the **Production URL** from each Webhook node. It must contain `/webhook/` (not `/webhook-test/`).

## Step 6: Configure Retell
Follow [retell-configuration.md](retell-configuration.md): add four custom functions, the `x-nevora-key` header, post-call analysis fields and the webhook URL.

## Step 7: Test
Run the checks in [testing.md](testing.md), then place a real test call.

## Go-live checklist
- [ ] No setting still says `CONFIGURE`
- [ ] `SIGNATURE_VERIFICATION` is `on`
- [ ] Production URLs (not test URLs) are in Retell
- [ ] Alert inbox is monitored by real staff
- [ ] Test booking appears in the calendar and in the sheet
- [ ] Test emergency email arrives
- [ ] "Save successful production executions" reviewed for Workflow 4 (it holds the API key)
