# Feature — Landing / Storage Type Selection

## Purpose
Customer starts booking by selecting watercraft storage type: Dinghy, Kayak, or Wharf Tie-Up.

## Business Rules
| Rule | Description |
|---|---|
| Storage type list | Must support 3 watercraft types. |
| Season display | Dinghy/Kayak = Oct-Sep; Wharf Tie-Up = Mar-Feb. |
| Config source | Booking type labels, IDs, images, package IDs should come from XML/config. |
| Booking window | If new booking window closed, page should show message or disable booking. |
| No hardcoding | UI should not hardcode status IDs or integration IDs. |

## Page Actions
| Action | Expected Result |
|---|---|
| View landing page | Display storage type cards |
| Select type | Save selected booking type |
| Continue | Navigate to venue selection |

## State Saved
```ts
selectedBookingTypeId
selectedBookingTypeName
seasonFrom
seasonTo
newBookingFrom
newBookingTo
packageId
```

## Acceptance Criteria
- [ ] Displays Dinghy, Kayak, Wharf Tie-Up.
- [ ] Shows correct season period.
- [ ] Selection is saved in booking state.
- [ ] Closed booking window is handled.
- [ ] Mobile responsive.
