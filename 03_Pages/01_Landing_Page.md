# Page — Landing

## Route
`/`

## Purpose
Select watercraft type and start booking.

## User Actions
- View storage cards
- Read season / booking window information
- Select Dinghy/Kayak/Wharf Tie-Up

## Business Rules
- Show 3 watercraft types.
- Respect new booking window.
- Use config/XML values.
- Do not hardcode BookingTypeId or PackageId in component.

## API / Config
- Portal Settings XML
- Seasons API if used

## Next Page
`/booking/venue`
