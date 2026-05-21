# Master Business Rules

## BR-001 — Watercraft Type Rules
| Rule | Description |
|---|---|
| BR-001.1 | Portal must support 3 watercraft types: Dinghy, Kayak, Wharf Tie-Up. |
| BR-001.2 | Dinghy season is Oct-Sep. |
| BR-001.3 | Kayak season is Oct-Sep. |
| BR-001.4 | Wharf Tie-Up season is Mar-Feb. |
| BR-001.5 | Portal must support 4 venues. |
| BR-001.6 | Storage type display data comes from configuration/XML, not hardcoded inside page components. |

## BR-002 — Booking Window Rules
| Rule | Description |
|---|---|
| BR-002.1 | Each booking type can have its own season period. |
| BR-002.2 | Each booking type can have a new booking open date and close date. |
| BR-002.3 | Customer should not create a new booking outside the allowed new booking window. |
| BR-002.4 | If outside booking window, UI should show clear message instead of allowing submit. |
| BR-002.5 | Example Wharf Tie-Up season: 2026-03-01 to 2027-02-28. |
| BR-002.6 | Example Wharf Tie-Up new booking window: 2026-04-01 to 2026-11-30. |

## BR-003 — Rollover / Renewal Rules
| Rule | Description |
|---|---|
| BR-003.1 | Renewal is for existing permit holders. |
| BR-003.2 | Council must send renewal due email before customer renewal. |
| BR-003.3 | All renewal customers should already have account created. |
| BR-003.4 | Password reset email should be sent to customers if needed. |
| BR-003.5 | Renewal window is 2 months before booking season according to technical spec comment. |
| BR-003.6 | Example Wharf Tie-Up rollover booking period: 2025-03-01 to 2026-02-28. |
| BR-003.7 | Example Wharf Tie-Up rollover window: 2025-12-01 to 2026-02-28. |
| BR-003.8 | Rollover booking should have rollover booking id. |
| BR-003.9 | Booking search should return renewed booking id. |
| BR-003.10 | System must have a way to identify already renewed bookings. This is still an open confirmation item. |

## BR-004 — Booking Status Rules
| Rule | Description |
|---|---|
| BR-004.1 | New booking remains temporary until payment success. |
| BR-004.2 | Waitlist booking status must come from XML. |
| BR-004.3 | DraftBookingStatusId example: 78. |
| BR-004.4 | SubmittedBookingStatusId example: 57. |
| BR-004.5 | WaitlistBookingStatusId example: 62. |
| BR-004.6 | RenewedBookingStatusId example: 62. |
| BR-004.7 | Status IDs should not be hardcoded in components. Load from portal settings/config. |

## BR-005 — Waitlist Rules
| Rule | Description |
|---|---|
| BR-005.1 | Waitlist item is used for new tentative bookings. |
| BR-005.2 | Customer can join waitlist when venue/berth/space is unavailable. |
| BR-005.3 | Waitlist booking should be placed on status defined in XML. |
| BR-005.4 | Waitlist submit must not pretend space is allocated. |
| BR-005.5 | Waitlist confirmation should show reference/status. |

## BR-006 — Space Availability Rules
| Rule | Description |
|---|---|
| BR-006.1 | MVC layer calls asset search using booking type as watercraft. |
| BR-006.2 | Asset search should return spaces/assets that have watercraft item setup. |
| BR-006.3 | Assets should be grouped by venue. |
| BR-006.4 | UI should display asset/space count per venue. |
| BR-006.5 | Timeslot API should be used to calculate availability. |
| BR-006.6 | Availability response/DTO should include width and other needed details. |
| BR-006.7 | Unavailable spaces should not be selectable for normal booking. |
| BR-006.8 | Unavailable spaces may show Join Waitlist. |

## BR-007 — Booking and Allocation Rules
| Rule | Description |
|---|---|
| BR-007.1 | One item is used for whole season. |
| BR-007.2 | Booking creation must create one item detail for whole season. |
| BR-007.3 | DFC record creation/change is needed; exact owner/implementation must be confirmed. |
| BR-007.4 | Product/item pricing must match selected booking type and season. |
| BR-007.5 | Frontend must carry selected venue, berth/space, item, price, season, and booking type to review page. |

## BR-008 — Client Registration Rules
| Rule | Description |
|---|---|
| BR-008.1 | DefaultCountryId example: 14. |
| BR-008.2 | Default AccountManager example: Id 1112, Name Not Set. |
| BR-008.3 | Default Venue example: Id 324, Name Default Venue. |
| BR-008.4 | Individual client email communication type example: Personal Email Id 6. |
| BR-008.5 | Individual client phone communication type example: Mobile Id 3. |
| BR-008.6 | Individual client source type example: Corporate Website Id 13. |
| BR-008.7 | Corporate client office email communication type example: Office Email Id 5. |
| BR-008.8 | Corporate client office phone communication type example: Office Phone Id 1. |
| BR-008.9 | Client registration defaults should come from XML/settings, not frontend hardcoding. |

## BR-009 — Payment Rules
| Rule | Description |
|---|---|
| BR-009.1 | Payment gateway integration id example: 21. |
| BR-009.2 | New booking stays temporary until payment success. |
| BR-009.3 | Payment success should trigger booking status/confirmation process. |
| BR-009.4 | Payment failure/cancel must not create a final confirmed permit. |
| BR-009.5 | Payment integration id should be read from configuration. |

## BR-010 — Frontend Data Rules
| Rule | Description |
|---|---|
| BR-010.1 | Frontend should get only limited details needed for UI. |
| BR-010.2 | Backend must not return keys or sensitive data to frontend. |
| BR-010.3 | API calls should use refresh token same as web portal. |
| BR-010.4 | Frontend should not pass ContactId/ClientId for protected customer actions. |
| BR-010.5 | Contact/customer identity should come from secure session/server side. |

## BR-011 — Security Rules
| Rule | Description |
|---|---|
| BR-011.1 | Client session validation is mandatory. |
| BR-011.2 | Contact/client id should not be passed from frontend. |
| BR-011.3 | Only logged-in client related data should be returned. |
| BR-011.4 | APIs must not allow changing another user's booking. |
| BR-011.5 | API names should be non-guessable where applicable. |
| BR-011.6 | Backend must validate ownership before returning or updating bookings. |

## BR-012 — Booking Search Rules
| Rule | Description |
|---|---|
| BR-012.1 | Booking search should support filter by season. |
| BR-012.2 | Booking search should support filter by booking type. |
| BR-012.3 | Booking search should return renewed booking id. |
| BR-012.4 | Booking search should only return logged-in customer related data. |
