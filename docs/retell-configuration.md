# Retell AI Configuration

## 1. Custom functions

For each function: method `POST`, URL = the n8n **Production URL**, header `x-nevora-key: <your secret>`, and payload type "args only" (Retell sends `args` plus the `call` object).

### `check_availability`
URL: `https://<your-n8n>/webhook/bright-smile/check-availability`

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `service` | string (enum) | yes | One of the supported service keys |
| `preferred_date` | string | yes | `YYYY-MM-DD` |
| `preferred_time` | string | no | `HH:mm` (24h) |
| `time_window` | string (enum) | no | `morning`, `afternoon`, `evening`, `any` |

### `book_appointment`
URL: `https://<your-n8n>/webhook/bright-smile/book-appointment`

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `service` | string (enum) | yes | Same keys as above |
| `appointment_start` | string | yes | ISO datetime from a slot returned by `check_availability` |
| `caller_name` | string | yes | |
| `caller_phone` | string | yes | E.164, e.g. `+15551234567` |
| `caller_confirmation` | boolean | yes | `true` only after the caller clearly said yes to this exact slot |

### `send_emergency_alert`
URL: `https://<your-n8n>/webhook/bright-smile/emergency-alert`

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `emergency_category` | string (enum) | no | `severe_pain`, `facial_or_gum_swelling`, `uncontrolled_bleeding`, `dental_trauma`, `breathing_or_swallowing`, `other_urgent` |
| `urgency_level` | string (enum) | no | `urgent` or `life_threatening` |
| `short_caller_statement` | string | no | One short sentence, max 240 chars |
| `caller_name`, `caller_phone` | string | no | Phone falls back to the caller's number from Retell |

### `request_staff_callback`
URL: `https://<your-n8n>/webhook/bright-smile/staff-callback`

| Parameter | Type | Required | Notes |
|---|---|---|---|
| `callback_reason` | string (enum) | no | `insurance_question`, `booking_failed`, `transfer_failed`, `wants_human`, `recording_declined`, `unanswered_question`, `other` (unknown values become `other`) |
| `note` | string | no | Short note, max 240 chars |
| `caller_name` | string | no | |
| `caller_phone` | string | **yes*** | E.164. *Falls back to the caller's number from Retell; if neither is valid the call returns `INVALID_PHONE` |

## 2. Post-call webhook
In the agent settings, set **Webhook URL** to:
`https://<your-n8n>/webhook/bright-smile/retell-post-call`

Use the Retell API key that has the **webhook badge** as `RETELL_API_KEY` in Workflow 4.

## 3. Post-call analysis (custom fields)
Add these under *Post Call Analysis → Custom*. If they are missing, the matching sheet columns stay empty.

| Field | Type | Values / description |
|---|---|---|
| `caller_name` | text | Name given by the caller |
| `caller_phone` | text | Phone number given |
| `call_reason` | text | Short reason for calling |
| `requested_service` | text | Service requested |
| `preferred_date` | text | Date the caller asked for |
| `preferred_time` | text | Time the caller asked for |
| `booking_status` | selector | `booked`, `not_booked`, `failed`, `not_applicable` |
| `booked_date` | text | Date if booked |
| `booked_time` | text | Time if booked |
| `emergency_flag` | boolean | Dental emergency discussed |
| `transfer_status` | text | Human handoff result |
| `call_outcome` | text | Final outcome in a few words |

The built-in `call_summary` is stored in the **Call Summary** column.

## 4. Agent prompt guidance
Your prompt should make the agent:
- Only offer times returned by `check_availability`
- Read the slot back and ask "Shall I book that?" before calling `book_appointment`
- Say "booked" only when the function returns `status: "booked"`
- Follow the `message` field returned by every function
- Never give medical advice or promise a callback time
- Tell callers with trouble breathing or swallowing, or bleeding that will not stop, to call emergency services immediately
