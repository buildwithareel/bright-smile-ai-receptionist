# Architecture

## 1. System overview

The system has two halves:

- **Retell AI** runs the live phone conversation (speech-to-text, reasoning, text-to-speech).
- **n8n** runs the business logic. Retell calls n8n webhooks as *custom functions* (tools), and n8n replies with a JSON result the agent reads aloud.

The AI is never trusted for facts. Availability, bookings and logging all come from Google services via n8n.

```mermaid
sequenceDiagram
    participant P as Patient
    participant R as Retell Agent
    participant N as n8n
    participant C as Google Calendar
    participant G as Gmail
    participant S as Google Sheets

    P->>R: "I need a cleaning on Friday"
    R->>N: check_availability(service, date)
    N->>C: read events for the day
    C-->>N: events
    N-->>R: up to 3 real slots
    R->>P: "I have 10:00, 10:30 or 11:00"
    P->>R: "10:30 please"
    R->>N: book_appointment(slot, name, phone, confirmation=true)
    N->>C: duplicate check, re-check, create event
    C-->>N: event ID
    N-->>R: status = booked
    R->>P: "You're booked."
    R-->>N: post-call webhook (call_analyzed)
    N->>C: find event by call ID
    N->>S: upsert one row per call
    N->>G: email call summary
```

## 2. Workflow 1: Check Availability

```mermaid
flowchart TD
    A[Webhook] --> B[Configuration]
    B --> C[Validate Input]
    C --> D{Calendar lookup needed?}
    D -- no --> Z[Respond to Retell]
    D -- yes --> E[Get Calendar Events]
    E -- ok --> F[Build Slots]
    E -- error --> G[Calendar Error Response]
    F --> Z
    G --> Z
```

Validation checks configuration, service, date, optional time (`HH:mm`) and time window (`morning`, `afternoon`, `evening`, `any`). Build Slots creates every possible start inside opening hours, removes slots that clash with events (all-day events block the day) or fall before the minimum lead time, and returns up to `MAX_SLOTS_RETURNED` closest matches.

## 3. Workflow 2: Book Appointment

```mermaid
flowchart TD
    A[Webhook] --> B[Configuration] --> C[Validate Input] --> D{Input valid?}
    D -- no --> Z[Respond to Retell]
    D -- yes --> E[Find Existing Booking by call ID]
    E --> F[Check Duplicate] --> G{Proceed?}
    G -- no --> Z
    G -- yes --> H[Recheck Calendar] --> I[Verify Slot Free] --> J{Slot free?}
    J -- no --> Z
    J -- yes --> K[Create Calendar Event]
    K -- ok --> L[Build Success Response] --> Z
    K -- error --> M[Create Event Error Response] --> Z
    E -- error --> N[Calendar Error Response] --> Z
    H -- error --> N
```

Safety rules: explicit confirmation, call ID from Retell's `call` object, hours/day/horizon/slot-grid checks, duplicate search, final re-check, and "booked" only after Google Calendar returns an event ID. Event titles never include health details.

## 4. Workflow 3: Emergency Alert and Staff Callback

Two webhooks feed one pipeline. A `Set` node marks the request as `emergency` or `callback`, then both flow through the same validation and email node.

```mermaid
flowchart TD
    A1[Webhook: emergency-alert] --> M1[Mark Emergency]
    A2[Webhook: staff-callback] --> M2[Mark Callback]
    M1 --> C[Configuration]
    M2 --> C
    C --> V[Validate Request] --> D{Valid and configured?}
    D -- no --> Z[Respond to Retell]
    D -- yes --> E[Send Staff Email]
    E -- ok --> S[Build Success Response] --> Z
    E -- error --> F[Alert Failed Response] --> Z
```

Emergencies are never blocked by validation: missing data gets safe defaults and the alert still goes out. If the email fails, Retell is told staff were **not** notified.

## 5. Workflow 4: Call Logging and Summary (v2)

```mermaid
flowchart TD
    A[Post-call webhook] --> B[Configuration] --> C[Verify Signature] --> D{Valid?}
    D -- no --> X[401 Rejected]
    D -- yes --> OK[200 OK immediately] --> E{call_analyzed?}
    E --> F{Has call ID?}
    F --> G[Find Booking in Calendar]
    G --> H[Extract Call Data] --> I[Lookup Existing Row]
    I --> J[Decide Email] --> K[Upsert Call Log Row]
    K --> L{Send summary?} --> M[Send Summary Email] --> N[Mark Email Sent]
    I -. fail .-> AL[Send Admin Alert]
    K -. fail .-> AL
    M -. fail .-> AL
    N -. fail .-> AL
```

Key behaviours:
- Replies `200` immediately so Retell does not time out and retry.
- Only `call_analyzed` events are processed; `call_ended` is acknowledged and ignored.
- One row per call ID; retries update the same row and the summary email is sent once.
- Booking details come from **your calendar** (the event carrying the call ID). A booking is logged as `booked` only if that event exists; otherwise a claimed booking is logged as `unverified`.
- Failures in Sheets, Gmail or Calendar email the admin.

## 6. Data model

**Calendar event description** (written by Workflow 2, read by Workflow 4):

```
Caller name: <name>
Caller phone: <E.164 phone>
Service: <service key>
Retell Call ID: <call id>
```

**Google Sheet columns:** see [`templates/call-log-sheet-template.csv`](../templates/call-log-sheet-template.csv).
