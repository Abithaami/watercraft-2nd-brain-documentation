# XML Settings — Watercraft Portal Settings

## Purpose
XML controls important business configuration without hardcoding inside frontend components.

## Main XML Root
```xml
<WatercraftBookingSettings>
</WatercraftBookingSettings>
```

## Booking Type Config
Example fields:
| Field | Purpose |
|---|---|
| BookingTypeId | Identifies booking type |
| name | Display/logic name |
| Description | UI description |
| PackageId | Package mapping |
| ImageUrl | Card image |
| RolloverBookingPeriod | Previous/active permit period for renewal |
| RolloverWindow | Renewal allowed window |
| Season | Booking season |
| NewBooking | New booking allowed window |
| BookingWorkFlow | Status IDs |

## Example Wharf Tie-Up Values
| Setting | Value |
|---|---|
| BookingTypeId | 6 |
| Name | Wharf-Tie-Up |
| PackageId | 1 |
| Rollover period | 2025-03-01 to 2026-02-28 |
| Rollover window | 2025-12-01 to 2026-02-28 |
| Season id | 5 |
| Season | 2026-03-01 to 2027-02-28 |
| New booking | 2026-04-01 to 2026-11-30 |

## Booking Workflow Status IDs
| Status | Example ID |
|---|---:|
| DraftBookingStatusId | 78 |
| SubmittedBookingStatusId | 57 |
| WaitlistBookingStatusId | 62 |
| RenewedBookingStatusId | 62 |

## Payment Gateway
| Setting | Example |
|---|---|
| ExternalIntegrationIdForPaymentGateway | 21 |

## Client Registration Defaults
| Setting | Example |
|---|---|
| DefaultCountryId | 14 |
| AccountManager | 1112 / Not Set |
| Venue | 324 / Default Venue |
| Individual SourceType | 13 / Corporate Website |
| Individual Email | 6 / Personal Email |
| Individual Phone | 3 / Mobile |
| Corporate Office Email | 5 / Office Email |
| Corporate Office Phone | 1 / Office Phone |

## Developer Rule
Do not hardcode these values in Angular components. Read from config/settings service.
