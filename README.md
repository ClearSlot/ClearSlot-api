# ClearSlot API

Neutral booking coordination infrastructure for the hospitality industry.

ClearSlot prevents duplicate reservations across competing booking platforms
by issuing deterministic, advisory conflict signals. It operates as neutral
infrastructure — no platform receives preferential treatment, no guest PII
is stored, and bookings proceed normally if ClearSlot is unreachable.

## How it works

A guest books a table through Platform A. ClearSlot receives an anonymised
signal. When the same guest attempts to book through Platform B for the same
time slot, ClearSlot returns an advisory score. The platform decides what to
do with it — ClearSlot never blocks a booking directly.

This is fail-open by design. If ClearSlot is unreachable, the booking
proceeds normally. No platform ever depends on ClearSlot to function.

## API surface

```
POST /v1/booking-intent     Submit anonymised booking metadata
GET  /v1/score/{hash}       Retrieve advisory score (0–100)
POST /v1/event              Report confirmed outcome (optional)
```

All endpoints are stateless. No session management required.
Response time SLA: <50ms p99. Timeout: 2 seconds (fail-open).

## Hash specification

Guest identity tokens are derived as follows:

```
algorithm : SHA-256
input     : E.164-normalised phone number
            lowercased, whitespace trimmed, no formatting
salt      : none
```

Reproducible test vector:

```
input  : +4512345678
output : 7d5574e4ec1f7e9b606eadd8d76eab15510a93ca476ee1705145b32cd6ab6504
```

## Design principles

**Neutral** — ClearSlot does not compete with the platforms it serves.
No platform receives preferential treatment. Ever.

**Advisory** — Signals are recommendations, not enforcement.
The platform operator retains full control at all times.

**Fail-open** — If ClearSlot is unreachable or exceeds the 2-second
timeout, bookings proceed normally. No booking is ever blocked by
ClearSlot infrastructure.

**Privacy-first** — No personally identifiable information is stored.
Guest phone numbers are hashed before transmission. EU-hosted. GDPR-compliant
by architecture, not afterthought.

## Documentation

- Product overview: https://clearslot.io
- Technical architecture: https://clearslot.io/technical-brief
- Integration guide: https://clearslot.io/docs/integrate
- Neutrality promise: https://clearslot.io/neutrality-promise
- API glossary: https://clearslot.io/what-is

## Contact

API access and sandbox: https://clearslot.io
