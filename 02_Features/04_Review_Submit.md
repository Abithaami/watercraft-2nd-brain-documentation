# Feature — Review and Submit

## Purpose
Customer reviews selected booking before login/payment/submission.

## Business Rules
| Rule | Description |
|---|---|
| Required data | Booking type, season, venue, space, item, price required. |
| Booking window | Validate new booking or renewal window before submit. |
| Temporary status | New booking remains temporary until payment success. |
| Security | Contact/client id should not be passed from frontend. |
| Sensitive data | Do not expose keys or sensitive values to frontend. |

## Review Page Must Show
- Booking type
- Season
- Venue
- Selected space/berth
- Price
- Customer details after login
- Terms/confirmation checkbox if required

## Acceptance Criteria
- [ ] Missing state redirects user to correct previous page.
- [ ] Submit blocked if required data missing.
- [ ] Submit blocked if user not logged in.
- [ ] Temporary booking created before/with payment as agreed.
