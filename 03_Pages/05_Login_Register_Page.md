# Page — Login / Register

## Route
`/login`, `/register`

## Purpose
Authenticate customer before protected booking actions.

## User Actions
- Login
- Register
- Reset password

## Business Rules
- Preserve booking state through login.
- Use server session for customer identity.
- Do not pass ContactId/ClientId from frontend.
