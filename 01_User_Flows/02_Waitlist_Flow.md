# User Flow — Waitlist

## Purpose
Customer joins waitlist when requested venue/berth/space is unavailable.

## Actor
Customer

## Flow Steps
| Step | Page | User Action | System Action | Business Rule |
|---:|---|---|---|---|
| 1 | Landing | Selects storage type | Load booking type rules | BR-001 |
| 2 | Venue/Berth | Sees unavailable item | Show Join Waitlist | BR-005 |
| 3 | Waitlist Form | Enters required details | Validate form | BR-005, BR-010 |
| 4 | Login/Register | Logs in/registers | Validate client session | BR-011 |
| 5 | Submit | Submit waitlist request | Create waitlist booking | BR-005 |
| 6 | Confirmation | Views reference | Show waitlist status | BR-005 |

## Business Rules
- Waitlist is allowed only when selected space/venue is unavailable or allocation cannot be confirmed.
- Waitlist booking status must come from XML.
- Waitlist booking should not create confirmed allocation.
- Contact/client identity should come from session.
- Backend should return only logged-in user's waitlist information.

## Required XML
```xml
<WaitlistBookingStatusId>62</WaitlistBookingStatusId>
```

## Required State
```ts
selectedBookingType
selectedVenue
selectedAssetOrSpaceOptional
waitlistReason
customerSession
waitlistBookingId
```

## Acceptance Criteria
- [ ] Unavailable spaces show Join Waitlist.
- [ ] Available spaces show Select, not waitlist as primary.
- [ ] Waitlist submit uses XML waitlist status.
- [ ] Customer sees confirmation reference.
- [ ] Another user cannot access this waitlist booking.
