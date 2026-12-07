# Security and Privacy

## Authentication
| Endpoint | Protection |
|---|---|
| Workflows 1, 2, 3 | Header Auth: `x-nevora-key` must match the n8n credential |
| Workflow 4 | `X-Retell-Signature` HMAC-SHA256 verification with a 5-minute window; fails closed (`401`) |

## Secrets
- `RETELL_API_KEY` sits in Workflow 4's Configuration node. Do not share or export that workflow after filling it in. Prefer n8n Variables where available.
- Consider disabling "Save successful production executions" for Workflow 4.
- Repository exports contain only placeholders.
- `SIGNATURE_VERIFICATION = off` is for local testing only.

## Data minimisation
- Call transcripts are **not** stored.
- Calendar titles contain at most the prefix and caller name, never health details. The service name appears only in the event description.
- Emergency and callback emails are plain text and contain only what staff need (no transcript, no diagnosis).
- The agent never gives medical advice.

## Reliability and integrity
- The AI cannot claim a booking: status is `booked` only after Google Calendar returns an event ID.
- The call log marks a claimed booking as `unverified` if no calendar event carries that call ID.
- Retell retries are idempotent: one row per call ID and one summary email per call.

## Before using with real patients
This is a demonstration system. Before production use:
1. Review HIPAA or the privacy law that applies to you.
2. Obtain data-processing or business-associate agreements with Retell, Google and your n8n host.
3. Inform callers that the call is handled by AI and recorded or analysed, as the law requires.
4. Add monitored, faster emergency paging (SMS or phone) rather than email alone.
5. Restrict access to the calendar, sheet and inbox to authorised staff.
