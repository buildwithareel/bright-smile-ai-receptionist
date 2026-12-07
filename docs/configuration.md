# Configuration Reference

Every workflow has a yellow **Configuration** node. Values that still equal `CONFIGURE` are treated as "not set up".

## Workflows 1 and 2 (keep identical)

| Setting | Default | Description |
|---|---|---|
| `CLINIC_NAME` | `Bright Smile Dental` | Display name |
| `CLINIC_TIMEZONE` | `America/New_York` | IANA timezone; all date logic uses it |
| `OPEN_TIME` / `CLOSE_TIME` | `09:00` / `20:00` | Daily hours (24h `HH:mm`) |
| `WORKING_DAYS` | `CONFIGURE` | Comma list of 3-letter days, e.g. `Mon,Tue,Wed,Thu,Fri,Sat` |
| `SERVICE_DURATION_MINUTES` | all `CONFIGURE` | JSON map of service to whole minutes |
| `APPOINTMENT_BUFFER_MINUTES` | `0` | Gap required between appointments |
| `BOOKING_HORIZON_DAYS` | `CONFIGURE` | How far ahead callers can book |
| `SLOT_INTERVAL_MINUTES` | `30` | Spacing of start times |
| `MIN_LEAD_MINUTES` | `60` | Earliest bookable time from now |
| `MAX_SLOTS_RETURNED` | `3` | (Workflow 1) number of slots offered |
| `GOOGLE_CALENDAR_ID` | `CONFIGURE` | Calendar to read and write |
| `EVENT_TITLE_PREFIX` | `Bright Smile Appointment` | (Workflow 2) event title start |
| `INCLUDE_NAME_IN_TITLE` | `true` | (Workflow 2) append caller name to title |

### Supported services
`general_checkup`, `teeth_cleaning`, `braces`, `teeth_whitening`, `root_canal`, `extraction`, `dental_implant`

Example:
```json
{"general_checkup": 30, "teeth_cleaning": 45, "braces": 60, "teeth_whitening": 60,
 "root_canal": 90, "extraction": 45, "dental_implant": 90}
```
A service left as `CONFIGURE` cannot be auto-booked; the agent offers a staff callback.

## Workflow 3

| Setting | Description |
|---|---|
| `CLINIC_NAME`, `CLINIC_TIMEZONE` | As above |
| `CLINIC_ALERT_EMAIL` | **Required.** Real inbox staff watch |
| `EMAIL_SUBJECT_PREFIX` | Subject prefix, default `Bright Smile Dental` |

## Workflow 4

| Setting | Default | Description |
|---|---|---|
| `CLINIC_ALERT_EMAIL` | `CONFIGURE` | Receives call summaries |
| `ADMIN_ALERT_EMAIL` | `CONFIGURE` | Receives system-failure alerts |
| `GOOGLE_SHEET_ID` | `CONFIGURE` | Call-log spreadsheet ID |
| `GOOGLE_CALENDAR_ID` | `CONFIGURE` | Same as Workflows 1 and 2 |
| `BOOKING_LOOKUP_DAYS` | `90` | Window when searching the calendar for the call's booking |
| `LOG_SHEET_NAME` | `Bright Smile Call Logs` | Tab name |
| `RETELL_API_KEY` | `CONFIGURE` | Retell key with the *webhook badge*. **Secret** |
| `SIGNATURE_VERIFICATION` | `on` | `off` only for local testing |
| `SUMMARY_MAX_CHARS` | `500` | Summary length limit |
| `SUMMARY_EMAIL_SUBJECT` | `Bright Smile Dental – New Call Summary` | Email subject |

> If your n8n plan has Variables, set `RETELL_API_KEY` to `={{ $vars.RETELL_API_KEY }}` and do not share or export the workflow with the key inside.
