# Feature — Login / Register

## Purpose
Authenticate customer and keep secure client session.

## Business Rules
| Rule | Description |
|---|---|
| Session validation | Client session validation is mandatory. |
| No ContactId from FE | Contact/client id should not be passed from frontend. |
| Data ownership | Only logged-in client related data should be returned. |
| Refresh token | API call should use refresh token same as web portal. |
| Client defaults | Registration default values come from XML/settings. |

## XML Defaults
| Setting | Example |
|---|---|
| DefaultCountryId | 14 |
| AccountManager | 1112 / Not Set |
| Default Venue | 324 / Default Venue |
| Individual Email Type | 6 / Personal Email |
| Individual Phone Type | 3 / Mobile |
| Source Type | 13 / Corporate Website |

## Acceptance Criteria
- [ ] Login creates valid session.
- [ ] Register uses XML defaults.
- [ ] User is redirected back to original booking flow.
- [ ] APIs never trust client id from browser.
