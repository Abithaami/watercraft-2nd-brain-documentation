# System Map

## Main New Booking Flow

```txt
Landing Page
  ↓
Select Storage Type
  ↓
Load Booking Type / Season / New Booking Window from XML/API
  ↓
Venue Selection
  ↓
Availability Calculation
  ↓
Berth / Space Selection
  ↓
Review Booking
  ↓
Login / Register
  ↓
Create Temporary Booking
  ↓
Payment
  ↓
Payment Success
  ↓
Booking status update / Council process
  ↓
Permit / Documents
```

## Waitlist Flow

```txt
Landing Page
  ↓
Select Storage Type
  ↓
Venue / Berth Unavailable
  ↓
Join Waitlist
  ↓
Login / Register
  ↓
Create Waitlist Booking
  ↓
Use WaitlistBookingStatusId from XML
  ↓
Customer sees reference / confirmation
```

## Renewal Flow

```txt
Council sends renewal due email
  ↓
Customer already has account
  ↓
Password reset email sent if required
  ↓
Customer logs in
  ↓
Portal loads existing permit/booking
  ↓
Customer reviews permits to renew
  ↓
Renewal window validation
  ↓
Renew booking / rollover flow
  ↓
Invoice / payment
  ↓
Renewed booking status from XML
```

## Backend High-Level Flow

```txt
Angular Frontend
  ↓
MVC / Portal API Layer
  ↓
Controller
  ↓
Manager / Service
  ↓
Optimo Web API / DB
  ↓
Response DTO
  ↓
Frontend View Model
```

## Availability Flow

```txt
Selected booking type = watercraft
  ↓
MVC layer calls asset search
  ↓
Return spaces/assets that have watercraft item setup
  ↓
Group by venue
  ↓
Count available assets/spaces
  ↓
Call Timeslot API
  ↓
Calculate availability
  ↓
Display Available / Unavailable / Waitlist
```
