# Feature — Berth / Space Selection

## Purpose
Customer selects a specific berth/space for storage.

## Business Rules
| Rule | Description |
|---|---|
| Availability | Only available spaces can be selected for normal booking. |
| Unavailable | Unavailable spaces show unavailable/waitlist state. |
| Whole season | Selected space should map to one item for whole season. |
| Price | Product/item pricing must match booking type and season. |
| Width/details | Space width and other required details should be visible where needed. |

## UI Components
- Space grid/list
- Availability badge
- Space detail panel
- Available-only filter
- Selected space cart/summary
- Waitlist action

## State Saved
```ts
selectedAssetId
selectedSpaceName
selectedVenueId
selectedPriceItemId
selectedPrice
availabilityStatus
```

## Acceptance Criteria
- [ ] Available-only filter works.
- [ ] Unavailable selection is blocked.
- [ ] Selected space appears in summary.
- [ ] Price item is attached to selection.
