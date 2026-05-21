# Watercraft Storage Portal — Second Brain Dashboard

## Project Goal
Northern Beaches Council Watercraft Storage Portal development-ku single source of truth.

This Second Brain contains:
- Feature-wise knowledge
- User-flow-wise business rules
- Page-wise implementation notes
- API mapping
- XML configuration rules
- Security rules
- Renewal / waitlist rules
- Sprint and development tracking templates

## Core Business Context
Watercraft portal-la customer:
1. Storage type select pannuvanga.
2. Venue availability check pannuvanga.
3. Berth / space select pannuvanga.
4. Login / register pannuvanga.
5. Booking submit pannuvanga.
6. Council review pannum.
7. Invoice / payment complete pannuvanga.
8. Permit issue aagum.

## Confirmed Watercraft Types
| Storage Type | Season Period | Notes |
|---|---:|---|
| Dinghy | Oct - Sep | Existing business rule |
| Kayak | Oct - Sep | Existing business rule |
| Wharf Tie-Up | Mar - Feb | Existing business rule |

## Known Scope
- 3 watercraft types
- 4 venues
- New booking
- Waitlist
- Existing permit renewal
- Booking status workflow from XML
- Payment gateway integration
- Secure logged-in customer flow

## Main Folders
| Folder | Purpose |
|---|---|
| `01_User_Flows` | End-to-end user journeys |
| `02_Features` | Feature-wise implementation knowledge |
| `03_Pages` | Page-wise frontend rules |
| `04_Business_Rules` | All business rules in one place |
| `05_APIs` | API contracts and usage rules |
| `06_XML_Settings` | Portal setting XML mapping |
| `07_Security` | Auth, session, data protection rules |
| `08_Backend` | Controller / Manager / Data Access flow |
| `09_Frontend_Angular` | Angular architecture and state rules |
| `10_Testing` | QA, smoke, edge cases |
| `11_Decisions` | Project decisions and open questions |
| `12_Sprint` | Sprint planning and daily logs |

## Development Rule
Before implementing any feature, check:
1. Which user flow does this belong to?
2. Which page owns this action?
3. Which API is needed?
4. Which XML config/status is used?
5. What business rule controls this action?
6. What security rule must be applied?
7. What is the acceptance criteria?

## Open Questions to Confirm
- Exact 4 venue names and IDs
- Exact AssetTypeId / BookingTypeId mapping for Dinghy and Kayak
- Final API casing: `/api/v4.1` or `/api/V4.1`
- Renewal create endpoint or reuse booking/invoice flow
- How to identify already renewed bookings
- Exact DFC record creation responsibility
