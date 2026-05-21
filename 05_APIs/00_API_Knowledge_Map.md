# Watercraft Portal — API Endpoint Reference

This document provides a comprehensive reference for all Watercraft Portal API endpoints, including endpoint details, business rules, configuration, and security requirements. Use this as the single source of truth for backend and frontend integration.

---

## 1. API Endpoint Table

| #  | Screen / UI Action                | Method & Path                                         | Required Params / Payload         | Expected Response / Notes                |
|----|-----------------------------------|-------------------------------------------------------|-----------------------------------|------------------------------------------|
| 1  | Landing: Load storage types       | — (App Settings / XML)                                | —                                 | Config values for storage cards          |
| 2  | Landing: Load season dates        | GET /api/v4.1/bookings/seasons                        | Optional: filters, page, sort     | List of season/booking period objects    |
| 3  | Venue: Load facilities by type    | GET /api/v4.1/assets?filters.AssetClassId=1&filters.AssetTypeId={facilityTypeId}&include=Venue,FacilityDayTime | AssetClassId=1, AssetTypeId      | List of facility assets with venue data  |
| 4  | Venue: Load all facilities        | GET /api/v4.1/assets?filters.AssetClassId=1&include=Venue,FacilityDayTime | AssetClassId=1                   | List of all facility assets              |
| 5  | Venue: Pagination/sorting         | GET /api/v4.1/assets?page.number={pageNo}&page.size={pageSize}&sort={sortOption} | page.number, page.size, sort     | Paged asset list                        |
| 6  | Venue/Berth: Occupied timeslots   | GET /api/v4.1/assets/timeslots?FromDate={from}&ToDate={to}&AssetId={ids} | FromDate, ToDate, AssetId        | List of occupied/booked timeslots        |
| 7  | Berth: Load berths by venue       | GET /api/v4.1/assets?filters.VenueId={venueId}&filters.AssetTypeId={facilityTypeId}&include=Venue,FacilityDayTime,Item,ItemPriceGroups | VenueId, AssetTypeId             | List of berths/facilities with pricing   |
| 8  | Berth: Load berth details         | GET /api/v4.1/assets/{assetId}?include=Venue,Item,ItemPriceGroups | assetId                          | Selected asset/berth details             |
| 9  | Pricing: Load item price          | GET /api/v4.1/products/items?filters.AssetId={assetId}&filters.FromDate={from}&filters.ToDate={to}&include=ItemPriceGroups,ItemAssets,ItemAvailability | AssetId, FromDate, ToDate        | Product/item price and availability      |
| 10 | Review: Create booking            | POST /api/v4.1/bookings                               | Booking JSON body                 | Created booking object                   |
| 11 | Review: Load booking documents    | GET /api/v4.1/bookings/{bookingId}/documents          | bookingId                         | List of documents for booking            |
| 12 | Review: Upload booking document   | POST /api/v4.1/bookings/{bookingId}/documents         | bookingId, document JSON          | Upload success / created document        |
| 13 | Login: Customer login             | POST /api/v4.1/customers/login                        | credentials JSON                  | Auth token, user info                    |
| 14 | Login: New client registration    | POST /api/v4.1/customers/clients                      | client details JSON               | Created client resource                  |
| ...| ...                               | ...                                                   | ...                               | ...                                      |

---

## 2. Sample Endpoint Detail

### Create Booking

- **Endpoint:** `POST /api/v4.1/bookings`
- **Purpose:** Create a new booking (including waitlist and renewal logic)
- **Required Payload:**
  - JSON body with:
    - client/contact info
    - selected asset/facility
    - item/product
    - season/date/time
    - booking packages/items and price details
- **Sample Request:**
```json
{
  "clientId": 123,
  "contactId": 456,
  "assetId": 789,
  "itemId": 321,
  "seasonId": 5,
  "fromDate": "2026-04-01",
  "toDate": "2026-11-30",
  "isWaitList": false,
  "price": 392.00
}
```
- **Sample Response:**
```json
{
  "bookingId": 1001,
  "status": "Draft",
  "reference": "WCBK-2026-0001"
}
```
- **Business Rules:**
  - Booking is temporary until payment is successful
  - Waitlist bookings use status from XML config
  - Renewal bookings require valid renewal window
- **Security:**
  - Only logged-in client can create booking
  - No sensitive keys/IDs exposed to frontend

---

## 3. Business Rules & Workflow
- Booking status transitions: Draft → Submitted → Waitlist → Renewed
- Waitlist logic: status IDs from XML, only available if no space
- Renewal: must be within renewal window, email sent to customer
- Space availability: group by venue, use timeslot API
- No sensitive data to frontend; session validation required

---

## 4. Configuration Reference
- Watercraft types, seasons, rollover windows, booking statuses (from XML)
- Client registration defaults, communication types
- Portal messages and supported CSS classes

---

## 5. Security & Performance
- Session validation for all API calls
- Only logged-in client data returned
- No changing other users’ bookings
- API naming should be non-guessable
- Return only minimal data needed for frontend

---

## API Design Rules
| Rule | Description |
|---|---|
| Limited data | Frontend receives only required fields. |
| No sensitive data | Do not return keys or sensitive internal fields. |
| Session identity | Use server-side session for contact/client identity. |
| Ownership check | APIs must verify booking belongs to logged-in customer. |
| Non-guessable names | Use non-guessable API names where applicable. |
| Refresh token | Use refresh token flow same as web portal. |

## Main API Groups

### Booking Type / Portal Config
Purpose:
- Load booking type mapping
- Season/new booking window
- Status IDs
- Payment gateway ID
- Client registration defaults

Source:
- Watercraft Portal Settings XML

### Space Availability API
Purpose:
- Return venues/spaces/assets for watercraft booking
- Group by venue
- Return asset counts
- Include width and details

Backend approach:
```txt
MVC Layer
  ↓
Asset search by booking type = watercraft
  ↓
Return assets/spaces with watercraft item setup
  ↓
Group by venue
  ↓
Timeslot API for availability
```

### Booking Create API
Purpose:
- Create temporary booking
- Create waitlist booking
- Create/trigger renewal booking

Business rules:
- New booking temporary until payment success.
- Waitlist status from XML.
- Contact/client from session.

### Booking Search API
Purpose:
- Return logged-in customer bookings
- Support season filter
- Support booking type filter
- Return renewed booking id

### Payment API
Purpose:
- Use configured payment gateway integration id
- Continue booking after payment success

## API Checklist Before Development
- [ ] Does API expose only required fields?
- [ ] Does API avoid returning sensitive keys?
- [ ] Does API use session user instead of frontend ContactId?
- [ ] Does API validate ownership?
- [ ] Does API support season and booking type filters?
- [ ] Does API handle refresh token?
- [ ] Does API response include enough details for UI?

---

**See also:** [SSR & Frontend Architecture Guidelines](../09_Frontend_Angular/01_SSR_and_Architecture_Guidelines.md) for safe coding, folder structure, and SSR/prerender rules.
