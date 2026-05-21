# User Flow — New Booking

## Purpose
New customer or existing customer creates a new watercraft storage booking.

## Actor
Customer

## Entry Points
- Landing page
- Booking type card
- Council website link
- Direct portal URL

## Flow Steps
| Step | Page | User Action | System Action | Business Rule |
|---:|---|---|---|---|
| 1 | Landing | Opens portal | Load watercraft types and season details | BR-001, BR-002 |
| 2 | Landing | Selects Dinghy/Kayak/Wharf Tie-Up | Save selected booking type | BR-001 |
| 3 | Venue Selection | Views venues | Asset search by booking type watercraft | BR-006 |
| 4 | Venue Selection | Checks availability | Group spaces by venue and count availability | BR-006 |
| 5 | Berth/Space Selection | Selects available space | Save selected asset/space | BR-006, BR-007 |
| 6 | Review | Reviews booking | Show selected type, venue, space, price | BR-007 |
| 7 | Login/Register | Logs in or registers | Validate client session | BR-010, BR-011 |
| 8 | Submit | Confirms booking | Create temporary booking | BR-004 |
| 9 | Payment | Pays | Use payment gateway integration id | BR-009 |
| 10 | Confirmation | Payment success | Finalize booking/council workflow | BR-004, BR-009 |

## Business Rules
- Customer cannot submit booking outside new booking window.
- Customer cannot select unavailable space.
- Booking remains temporary until payment success.
- Price/item should be for whole season.
- Sensitive keys should not be returned to frontend.
- Frontend must not send ContactId/ClientId.
- Backend must use logged-in session to identify customer.

## Required State
```ts
selectedBookingType
selectedSeason
selectedVenue
selectedAssetOrSpace
selectedPriceItem
customerSession
temporaryBookingId
paymentStatus
```

## API / Backend Needs
| Need | API / Backend |
|---|---|
| Booking type and config | Portal settings XML or config endpoint |
| Venue/space availability | Asset search + timeslot API |
| Price | Products/items API |
| Customer session | Login/register/session API |
| Booking submit | Booking create API |
| Payment | Payment gateway integration |

## Validation Checklist
- [ ] Booking type selected
- [ ] Booking window open
- [ ] Venue selected
- [ ] Space selected
- [ ] Space available
- [ ] Price item exists
- [ ] User logged in
- [ ] Session valid
- [ ] Payment success before final confirmation
