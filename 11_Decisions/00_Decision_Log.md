# Decision Log

## DEC-001 — Storage Type Source
Status: Proposed / Existing approach

Decision:
Use Watercraft Portal Settings XML/config for booking type details and status mapping.

Reason:
Technical spec defines WatercraftBookingSettings with booking type, season, new booking, rollover, workflow status, payment, and client registration defaults.

Impact:
Frontend should not hardcode IDs. Backend/config service should expose safe values.

---

## DEC-002 — Contact Identity Handling
Status: Accepted

Decision:
Frontend must not pass ContactId/ClientId for protected operations.

Reason:
Security rule says contact/client id should be kept in session and used from there.

Impact:
Backend must derive customer identity from session and validate ownership.

---

## DEC-003 — New Booking Status
Status: Accepted

Decision:
New booking stays temporary until payment success.

Impact:
Booking creation and payment flow must be linked. Failed/cancelled payment must not create final permit.

---

## DEC-004 — Waitlist Status
Status: Accepted

Decision:
Waitlist booking status comes from XML.

Example:
WaitlistBookingStatusId = 62.

---

## DEC-005 — Renewal Duplicate Detection
Status: Open

Question:
How to identify already renewed bookings?

Options:
1. Use renewed booking id returned by booking search.
2. Use rollover booking id mapping.
3. Use status + season + booking type combination.
4. Use batch rollover table.

Need backend confirmation.
