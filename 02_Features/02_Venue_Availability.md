# Feature — Venue Availability

## Purpose
Show venues and available watercraft spaces grouped by venue.

## Business Rules
| Rule | Description |
|---|---|
| Asset search | MVC layer calls asset search using booking type as watercraft. |
| Item setup | Only spaces with watercraft item setup should be returned. |
| Grouping | Assets/spaces should be grouped by venue. |
| Count | Venue card should show space count/availability count. |
| Timeslot | Timeslot API should be used to calculate availability. |
| Width/details | Availability result should include width and required details. |

## Page Actions
| Action | Expected Result |
|---|---|
| Load page | Shows venues |
| API loading | Shows spinner/skeleton |
| No venues | Shows empty state |
| API error | Shows retry/error |
| Select available venue | Navigate to berth/space selection |
| Unavailable venue | Show waitlist option |

## State Saved
```ts
selectedVenueId
selectedVenueName
availabilityCount
assetIds
```

## Acceptance Criteria
- [ ] Venue list grouped correctly.
- [ ] Availability count shown.
- [ ] Unavailable venue cannot continue as normal booking.
- [ ] Waitlist visible where applicable.
