# Angular Development Brain

## Core Frontend Principles
- Components handle UI only.
- Services call APIs.
- State service stores booking selections.
- Endpoint strings should be constants.
- XML/config values should be loaded via settings/config service.
- Frontend never owns security decisions.

## Suggested Folder Structure
```txt
src/app/
├── core/
│   ├── api/
│   ├── auth/
│   ├── config/
│   ├── interceptors/
│   ├── models/
│   └── utils/
├── features/
│   ├── landing/
│   ├── venue/
│   ├── berth/
│   ├── review/
│   ├── waitlist/
│   ├── renewal/
│   └── payment/
└── shared/
    ├── components/
    ├── pipes/
    └── directives/
```

## Booking State Model
```ts
export interface WatercraftBookingState {
  bookingTypeId?: number;
  bookingTypeName?: string;
  packageId?: number;
  seasonId?: number;
  seasonFrom?: string;
  seasonTo?: string;
  newBookingFrom?: string;
  newBookingTo?: string;

  venueId?: number;
  venueName?: string;

  assetId?: number;
  assetName?: string;
  width?: number;

  itemId?: number;
  price?: number;

  flowType?: 'new-booking' | 'waitlist' | 'renewal';
  existingBookingId?: number;
  renewedBookingId?: number;
}
```

## Frontend Flow Guards
| Guard | Purpose |
|---|---|
| selectedBookingTypeGuard | Prevent venue page without selected type |
| selectedVenueGuard | Prevent berth page without venue |
| selectedSpaceGuard | Prevent review without selected space |
| authGuard | Protect submit/payment/renewal actions |
| bookingWindowGuard | Prevent booking outside window |

## Interceptor Rules
- Add auth token where needed.
- Handle 401.
- Trigger refresh token if supported.
- Add tracking/correlation id if project requires.
- Do not add sensitive data to logs.
