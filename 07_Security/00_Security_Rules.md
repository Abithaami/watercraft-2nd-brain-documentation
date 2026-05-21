# Security Rules

## Main Rule
Frontend is not trusted for identity or ownership.

## Security Rules
| Rule | Explanation |
|---|---|
| Client session validation | Every protected API must validate logged-in customer session. |
| No ContactId from FE | Frontend should not pass ContactId/ClientId. |
| Server session identity | Backend should use session/contact stored server-side. |
| Ownership validation | User can only read/update own bookings. |
| Limited response | Return only data needed for UI. |
| No sensitive keys | Never expose internal keys/secrets to frontend. |
| Refresh token | Use refresh-token approach same as web portal. |
| Non-guessable APIs | Avoid easily guessable API names for sensitive actions if applicable. |

## Threat Cases
| Case | Required Protection |
|---|---|
| User changes booking id in URL | Backend checks ownership |
| User sends another ContactId | Backend ignores/rejects frontend ContactId |
| Expired access token | Refresh token flow |
| Unauthenticated submit | Redirect/login required |
| Sensitive response fields | DTO removes fields |

## Development Checklist
- [ ] Protected APIs require session.
- [ ] ContactId not accepted from request body/query.
- [ ] Booking ownership checked.
- [ ] DTO has only required fields.
- [ ] No keys/secrets in response.
