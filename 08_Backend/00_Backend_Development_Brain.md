# Backend Development Brain

## Backend Purpose
Backend/MVC layer protects sensitive logic and converts frontend request into safe Optimo API/database operations.

## Standard Flow
```txt
Controller
  ↓
Validate request/session
  ↓
Manager/Service
  ↓
Business rules
  ↓
Data Access / Optimo API Client
  ↓
Map response DTO
  ↓
Return limited frontend response
```

## Backend Responsibilities
- Validate session.
- Read contact/client from session.
- Enforce ownership.
- Read XML config.
- Apply booking window/status rules.
- Hide sensitive fields.
- Create bookings/waitlist/renewals.
- Integrate payment.
- Handle refresh token.

## Key Backend Modules
| Module | Purpose |
|---|---|
| Portal Settings Service | Read WatercraftBookingSettings XML |
| Availability Service | Asset search + venue grouping + timeslot availability |
| Booking Service | Temporary booking, waitlist booking, renewal |
| Client Service | Login/register/session |
| Payment Service | Gateway integration |
| Renewal Service | Existing permit renewal/rollover |

## Backend Checklist
- [ ] XML values are cached safely.
- [ ] XML cache invalidation/reload strategy confirmed.
- [ ] ContactId is server-derived.
- [ ] DTOs return limited data.
- [ ] Booking ownership validated.
- [ ] Payment status controls final booking state.
