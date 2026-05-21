# Feature — Payment

## Purpose
Take payment and finalize booking process.

## Business Rules
| Rule | Description |
|---|---|
| Integration ID | Payment gateway integration id comes from XML/config. |
| Temporary booking | New booking stays temporary until payment success. |
| Failure | Failed/cancelled payment should not create final permit. |
| Success | Payment success should continue booking status/process. |

## XML Dependency
```xml
<ExternalIntegrationIdForPaymentGateway>21</ExternalIntegrationIdForPaymentGateway>
```

## Acceptance Criteria
- [ ] Payment uses configured integration id.
- [ ] Payment success updates flow correctly.
- [ ] Payment failure keeps booking non-final.
