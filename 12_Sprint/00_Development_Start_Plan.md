# Development Start Plan — Second Brain Guided

## Before Coding Checklist
- [ ] Confirm watercraft type IDs for Dinghy, Kayak, Wharf Tie-Up.
- [ ] Confirm 4 venue IDs/names.
- [ ] Confirm XML file location and model mapping.
- [ ] Confirm API casing.
- [ ] Confirm availability API response.
- [ ] Confirm item/price mapping.
- [ ] Confirm payment flow.
- [ ] Confirm renewal duplicate logic.
- [ ] Confirm DFC responsibility.

## Suggested Development Order

### Phase 1 — Foundation
- Angular folder structure
- Routing
- Config service
- API endpoint constants
- Auth/session service
- Booking state service
- Shared UI components

### Phase 2 — Config + Landing
- Load WatercraftBookingSettings
- Show storage type cards
- Show season/new booking windows
- Save selected booking type

### Phase 3 — Venue Availability
- Call availability/asset search
- Group by venue
- Show counts
- Empty/error/loading states

### Phase 4 — Berth/Space Selection
- Load spaces
- Show width/details
- Available-only filter
- Select space
- Attach item/price

### Phase 5 — Review + Submit
- Review page
- Validate state
- Auth redirect
- Temporary booking creation

### Phase 6 — Waitlist
- Unavailable handling
- Waitlist form
- Waitlist booking status from XML

### Phase 7 — Renewal
- Renewal login flow
- Existing permit search
- Renewal window validation
- Duplicate prevention

### Phase 8 — Payment
- Payment gateway integration id
- Payment success/failure handling
- Confirmation page

### Phase 9 — Testing
- Smoke tests
- Security tests
- Edge cases
- Mobile responsive
