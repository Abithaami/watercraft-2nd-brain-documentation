# Watercraft Angular SSR / Prerender & Frontend Architecture Guidelines

**Purpose:**
This document is for all developers working on the Watercraft Angular end-user portal. It covers SSR/prerender coding rules, safe use of browser APIs, project folder structure, and best practices for maintainable, secure, and high-performance code.

---

## 1. Rendering Strategy: SSR, Prerender, Client
- **Prerender**: Use for public, static pages (landing, venue list, venue detail with known IDs). No browser storage or user/session data on first render.
- **Client**: Use for interactive/user-specific pages (booking, waitlist, login, renewal, account).
- **Server**: Not used unless a future public dynamic page needs request-time HTML and Node/server runtime is available.

### Route Example Table
| Route / Page                | Render Mode | Reason                                  |
|----------------------------|-------------|-----------------------------------------|
| /                          | Prerender   | Public landing page                     |
| /venues                    | Prerender   | Public venue list                       |
| /venues/:venueId           | Prerender   | Public venue detail (IDs known at build) |
| /booking/*                 | Client      | Needs session/cart/user state           |
| /login, /signup, /renewal  | Client      | Auth/user-specific                      |

---

## 2. Folder Structure (src/app)
- **core/**: App-wide infrastructure (API, config, guards, services, stores)
- **shared/**: Reusable UI components, pipes, directives, utils
- **features/**: Business flows (home, auth, booking, waitlist, renewal, account, not-found)
- **app.routes.ts**: Top-level route config
- **app.routes.server.ts**: Route render modes (SSR/prerender/client)

---

## 3. SSR/Prerender Coding Rules
- Never access `localStorage`, `sessionStorage`, `window`, `document`, or `navigator` directly in constructors, field initializers, `ngOnInit`, or guards for prerendered pages.
- Use `afterNextRender` or `PLATFORM_ID` + `isPlatformBrowser` for browser-only logic.
- For public filtering, use route/query params instead of browser storage.
- Only use browser storage after hydration (page is visible in browser).
- Do not render user/session/cart/payment data on prerendered pages.
- Use `getPrerenderParams` for dynamic prerender routes (e.g., `/venues/:venueId`).
- Keep initial DOM structure stable for hydration; avoid conditional browser-only templates.

---

## 4. Safe Patterns
- **afterNextRender**: For browser-only optional values after hydration.
- **PLATFORM_ID + isPlatformBrowser**: For services/stores that need browser storage.
- **Minimal typeof guard**: For small, mock/local services.

---

## 5. Refactor & Admin Removal Checklist
- Remove all admin routes, pages, components, and services.
- Move common models, stores, and services to `core/`.
- Move reusable UI to `shared/`.
- Move business flows to `features/`.
- Split route files by feature.
- Use path aliases for clean imports.
- Run `ng build` after each phase and fix errors immediately.
- Document all changes in `docs/refactor-summary.md`.

---

## 6. Security & Performance
- No secrets or PII in frontend code or logs.
- Use CSRF and CSP headers as required.
- Only return minimal, non-sensitive data to frontend.
- Enforce CORS and HttpOnly cookies for tokens.
- Use CDN and Service Worker for static assets and offline support.

---

## 7. Testing & Verification
- Unit/component tests for all services and UI.
- E2E tests for booking, waitlist, renewal, and accessibility.
- Run `ng build` and check for SSR/prerender errors.
- Use the SSR/prerender checklist before merging new code.

---

## 8. References & Further Reading
- [Angular SSR Best Practices](https://angular.dev/best-practices/performance/ssr)
- [Angular Hydration Guide](https://angular.dev/guide/hydration)
- See also: `04_Business_Rules/00_Master_Business_Rules.md`, `05_APIs/00_API_Knowledge_Map.md`, `06_XML_Settings/00_Watercraft_XML_Settings.md`

---

**For any new feature or refactor, consult this document and cross-link relevant rules in your PRs and feature docs.**
