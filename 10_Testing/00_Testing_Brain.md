# Testing Brain

## Smoke Test — New Booking
- [ ] Landing loads.
- [ ] 3 watercraft types visible.
- [ ] Select Dinghy.
- [ ] Venue page loads.
- [ ] Availability count shown.
- [ ] Select available venue.
- [ ] Berth page loads.
- [ ] Select available space.
- [ ] Review page shows correct data.
- [ ] Login/register works.
- [ ] Submit creates temporary booking.
- [ ] Payment success completes flow.

## Smoke Test — Waitlist
- [ ] Unavailable space shows Join Waitlist.
- [ ] Waitlist form opens.
- [ ] Login required before submit.
- [ ] Submit creates waitlist booking with XML status.
- [ ] Confirmation/reference shown.

## Smoke Test — Renewal
- [ ] Renewal link/login works.
- [ ] Only logged-in customer's permits shown.
- [ ] Renewal window validation works.
- [ ] Already renewed permit blocked.
- [ ] Renewal payment flow works.
- [ ] Renewed booking id returned.

## Security Tests
- [ ] Try changing ContactId in request.
- [ ] Try accessing another user's booking id.
- [ ] Try submitting without login.
- [ ] Try expired token.
- [ ] Check response for sensitive keys.
- [ ] Verify frontend only receives required fields.

## Edge Cases
- [ ] Booking window closed.
- [ ] Renewal window closed.
- [ ] No venues.
- [ ] No available spaces.
- [ ] Missing price item.
- [ ] Payment cancelled.
- [ ] Payment failed.
- [ ] Timeslot API down.
- [ ] XML setting missing.
- [ ] API casing mismatch.
