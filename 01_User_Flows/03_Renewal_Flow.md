# User Flow — Existing Permit Renewal

## Purpose
Existing permit holder renews their watercraft permit for next season.

## Actor
Existing customer / permit holder

## Preconditions
- Council sends renewal due email.
- Customer account already exists.
- Password reset email is sent if customer needs access.
- Renewal window is open.
- Existing booking/permit is eligible for renewal.

## Flow Steps
| Step | Page | User Action | System Action | Business Rule |
|---:|---|---|---|---|
| 1 | Email | Opens renewal link | Navigate to portal/login | BR-003 |
| 2 | Login | Logs in | Validate session | BR-011 |
| 3 | Renewal Summary | Views permits | Load only logged-in customer's permits | BR-011, BR-012 |
| 4 | Renewal Summary | Selects permit to renew | Check renewal window and eligibility | BR-003 |
| 5 | Review | Confirms renewal | Show permit/berth release notice if relevant | BR-003 |
| 6 | Submit | Submit renewal | Create/trigger rollover renewal | BR-003 |
| 7 | Payment | Pays invoice | Use payment flow | BR-009 |
| 8 | Confirmation | Sees renewed permit | Return renewed booking id | BR-012 |

## Business Rules
- Renewal is only for logged-in customer’s own existing permits.
- Renewal cannot be performed outside renewal window.
- System must prevent duplicate renewal.
- Booking search must return renewed booking id.
- Filter by season and booking type is required.
- Rollover booking should have rollover booking id.
- Already-renewed detection must be confirmed.

## Renewal Message Rule
Portal message can show:
```txt
The following permit will be released:
#BookingsToBeRenew#
These berths will become available for bookings after renewal deadline
```

## Open Questions
- Can the same batch rollover table be reused?
- Who triggers rollover?
- How exactly do we identify already renewed bookings?
- Does renewal create a new booking directly or reuse invoice/payment flow after rollover?
