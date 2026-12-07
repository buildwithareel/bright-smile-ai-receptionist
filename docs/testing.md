# Testing

Replace `BASE` with your n8n URL and `KEY` with your `x-nevora-key` secret. Use the **Production** URLs of active workflows.

```bash
BASE=https://your-n8n.example.com/webhook/bright-smile
KEY=your-secret
```

## Workflow 1: Check availability
```bash
curl -s -X POST $BASE/check-availability \
  -H "Content-Type: application/json" -H "x-nevora-key: $KEY" \
  -d @examples/requests/check-availability.json
```
Expect `success: true` and up to 3 `available_slots`. Test also: closed day, past date, unknown service, a full day.

## Workflow 2: Book appointment
Use a start time returned by Workflow 1 inside `examples/requests/book-appointment.json`.
```bash
curl -s -X POST $BASE/book-appointment \
  -H "Content-Type: application/json" -H "x-nevora-key: $KEY" \
  -d @examples/requests/book-appointment.json
```
Expect `status: "booked"` and a new calendar event. Run it a second time: expect `already_booked: true` and no second event. Set `caller_confirmation` to `false`: expect `NOT_CONFIRMED`.

## Workflow 3: Alerts
```bash
curl -s -X POST $BASE/emergency-alert \
  -H "Content-Type: application/json" -H "x-nevora-key: $KEY" \
  -d @examples/requests/emergency-alert.json

curl -s -X POST $BASE/staff-callback \
  -H "Content-Type: application/json" -H "x-nevora-key: $KEY" \
  -d @examples/requests/staff-callback.json
```
Expect an email in `CLINIC_ALERT_EMAIL`.

## Workflow 4: Post-call logging
Signed requests are easiest to test with a real Retell test call. For local testing only, set `SIGNATURE_VERIFICATION` to `off`, send `examples/requests/post-call-webhook.json`, then **turn it back on**.
Expect one row in the sheet and one summary email; resend the same payload and confirm the row is updated, not duplicated, and no second email is sent.

## End-to-end call script
1. Call the agent and ask for a teeth cleaning next week.
2. Choose one offered slot and confirm it.
3. Check the calendar event and, after hanging up, the sheet row and email.
4. Call again and describe severe facial swelling: expect the urgent email.
5. Ask for something the AI cannot do: expect a callback email.
