# API Reference

All tool endpoints accept `POST` with JSON and require the header `x-nevora-key: <secret>`.
Retell sends `{ "call": { "call_id": "...", ... }, "args": { ... } }`. Every response is `{ "result": { ... } }`.
Base path: `https://<your-n8n>/webhook/bright-smile`

## POST `/check-availability`

Request `args`: `service`, `preferred_date`, `preferred_time?`, `time_window?`.

Success:
```json
{ "result": {
  "success": true, "service": "teeth_cleaning", "duration_minutes": 45,
  "timezone": "America/New_York", "requested_date": "2026-12-11",
  "available_slots": [
    { "start": "2026-12-11T10:00:00-05:00", "end": "2026-12-11T10:45:00-05:00", "spoken": "Friday, December 11 at 10:00 AM" }
  ],
  "message": "Offer these real openings. Only offer times listed here." } }
```
Closed day or full day returns `success: true` with an empty `available_slots` array.

Errors (`success: false`): `NOT_CONFIGURED`, `INVALID_SERVICE`, `SERVICE_DURATION_NOT_CONFIGURED`, `INVALID_DATE`, `INVALID_TIME`, `DATE_IN_PAST`, `BEYOND_BOOKING_HORIZON`, `CALENDAR_ERROR`.

## POST `/book-appointment`

Request `args`: `service`, `appointment_start`, `caller_name`, `caller_phone`, `caller_confirmation`.

Success:
```json
{ "result": {
  "success": true, "status": "booked", "already_booked": false, "event_id": "abc123",
  "start": "2026-12-11T10:00:00-05:00", "end": "2026-12-11T10:45:00-05:00",
  "spoken": "Friday, December 11 at 10:00 AM", "service": "teeth_cleaning", "duration_minutes": 45,
  "message": "Appointment confirmed in the calendar. You may now tell the caller it is booked." } }
```
A repeated request for the same slot in the same call returns `already_booked: true`.

Errors: `NOT_CONFIGURED`, `MISSING_CALL_ID`, `NOT_CONFIRMED`, `INVALID_NAME`, `INVALID_PHONE`, `INVALID_SERVICE`, `SERVICE_DURATION_NOT_CONFIGURED`, `INVALID_SLOT`, `SLOT_IN_PAST`, `BEYOND_BOOKING_HORIZON`, `CLOSED_DAY`, `OUTSIDE_HOURS`, `SLOT_TAKEN`, `DUPLICATE_CALL_BOOKING`, `CALENDAR_ERROR`, `BOOKING_FAILED`.

## POST `/emergency-alert`

Request `args`: `emergency_category?`, `urgency_level?`, `short_caller_statement?`, `caller_name?`, `caller_phone?`.

Success: `{ "result": { "success": true, "notified": true, "kind": "emergency", "message": "..." } }`
Errors: `NOT_CONFIGURED`, `ALERT_FAILED`.

## POST `/staff-callback`

Request `args`: `callback_reason?` (enum, see Retell configuration), `note?`, `caller_name?`, `caller_phone?` (a valid phone must come from `caller_phone` or Retell's `from_number`).

Success: `{ "result": { "success": true, "notified": true, "kind": "callback", "message": "..." } }`
Errors: `NOT_CONFIGURED`, `INVALID_PHONE`, `CALLBACK_FAILED`.

## POST `/retell-post-call`

Called by Retell, signed with `X-Retell-Signature: v=<timestamp_ms>,d=<hex digest>` where digest = HMAC-SHA256(rawBody + timestamp, `RETELL_API_KEY`). Timestamps older than 5 minutes are rejected.

| Case | Response |
|---|---|
| Valid signature | `200 OK`, then processing continues |
| Invalid / stale / missing signature | `401` and dropped |
| Event is not `call_analyzed` | `200`, ignored |

See [`examples/`](../examples) for sample payloads.
