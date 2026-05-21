# Feature — Waitlist

## Purpose
Allow customer to submit interest when no space is available.

## Business Rules
| Rule | Description |
|---|---|
| Status | Waitlist status comes from XML. |
| Allocation | Waitlist does not allocate confirmed space. |
| Availability | Waitlist appears for unavailable spaces/venues. |
| Security | Only logged-in customer can view their own waitlist. |

## XML Dependency
```xml
<WaitlistBookingStatusId>62</WaitlistBookingStatusId>
```

## Acceptance Criteria
- [ ] Waitlist button shown for unavailable item.
- [ ] Waitlist submit creates booking/status using XML.
- [ ] Confirmation page shown.
- [ ] No confirmed allocation is created.
