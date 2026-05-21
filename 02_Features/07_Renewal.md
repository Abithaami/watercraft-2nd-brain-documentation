# Feature — Existing Permit Renewal

## Purpose
Existing permit holder renews current watercraft permit.

## Business Rules
| Rule | Description |
|---|---|
| Council email | Council sends renewal due email. |
| Account | Customer account should already exist. |
| Password reset | Password reset email should be sent where required. |
| Renewal window | Renewal allowed only within rollover window. |
| Duplicate prevention | Already renewed bookings must be identified and blocked. |
| Search | Booking search returns renewed booking id and supports season/type filters. |

## Acceptance Criteria
- [ ] Renewal page loads only customer’s eligible permits.
- [ ] Renewal window validation works.
- [ ] Already renewed booking cannot be renewed again.
- [ ] Renewed booking id is visible in backend response.
