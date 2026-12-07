# Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent says system is not set up / offers callback | A setting is still `CONFIGURE` | Fill every required setting in the Configuration node (`GOOGLE_CALENDAR_ID`, `WORKING_DAYS`, `BOOKING_HORIZON_DAYS`, service durations) |
| `403` / unauthorised from a tool webhook | Header missing or wrong | Retell header must be `x-nevora-key` with the same secret as the n8n credential |
| Retell never reaches n8n | Test URL used or workflow inactive | Activate the workflow and use the `/webhook/` Production URL |
| `CALENDAR_ERROR` | Google Calendar credential expired or wrong calendar ID | Reconnect OAuth and verify `GOOGLE_CALENDAR_ID` |
| `INVALID_PHONE` | Number not in E.164 | Prompt the agent to collect the country code, e.g. `+15551234567` |
| `SLOT_TAKEN` | Someone booked it between check and book | Agent should call `check_availability` again |
| `NOT_CONFIRMED` | Agent sent `caller_confirmation` false or missing | Update the prompt: read back the slot and wait for a clear yes |
| Post-call webhook returns 401 | Wrong `RETELL_API_KEY` or key without webhook badge, stale timestamp, or body altered | Use the key with the webhook badge; make sure no proxy rewrites the body |
| Sheet rows missing | Tab name mismatch or wrong Sheet ID | Tab must equal `LOG_SHEET_NAME`; recheck `GOOGLE_SHEET_ID` |
| Reason / emergency columns empty | Post-call analysis fields not created | Add the custom fields in [retell-configuration.md](retell-configuration.md) |
| Booking logged as `unverified` | Summary mentions a booking but no event has the call ID | Check the calendar and Workflow 2 execution; verify `BOOKING_LOOKUP_DAYS` covers the date |
| Summary email sent twice | Sheet column `Summary Email Sent` missing | Add the column from the template |
| Admin alert emails | A Sheets, Gmail or Calendar step failed | Open the failed n8n execution and fix the credential or quota issue |
