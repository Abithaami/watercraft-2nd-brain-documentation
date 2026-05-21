# Page — Venue Selection

## Route
`/booking/venue`

## Purpose
Show venues for selected booking type and availability count.

## User Actions
- View venues
- Check availability
- Select venue
- Join waitlist if unavailable

## Business Rules
- Group assets by venue.
- Show asset counts.
- Use timeslot API to calculate availability.
- Unavailable venue should not continue to normal booking.

## Next Page
`/booking/berth/:venueId`
