<context>
See 00-master-context.md and 06-decisions-and-video-funnel.md. Targets: one developer plus AI assistants, a single droplet, GDPR (IDs, passports, videos), payments held in escrow-like flows.
CONSTRAINTS:

    GitHub Pages is static hosting only: the frontend must be an Expo web export, with hash routing or a 404.html redirect. The API is on another origin, so it needs HTTPS and CORS for the Pages origin.

    One identity system: ASP.NET Core Identity + JWT (access 15 min, refresh rotation). Firebase is NOT the identity provider; it is used for FCM push and Storage.

    Chat: SQL tables + SignalR (Firestore is optional later).

    Payments behind interface IPaymentProvider (StripeProvider, PayPalProvider). Webhooks are the source of truth and must be idempotent (store event id).

    Money is only written through an append-only ledger (double-entry).

    Hangfire (SQL Server storage) for: rent-reminder-job (T-10, T-3, T-0), video-expiry-job (every 15 min: expire links 3 days after first click, delete files; 14-day cap for unclicked), deposit-release, feedback-email-job (move-in day, +1 month, +6 months, end).

    Google Maps: Places autocomplete + Geocoding on the backend (store lat/lng); map views in the app. Use the exact address only for verified, logged-in users.
    </context>

<task>
Produce the repository skeleton and the cross-cutting infrastructure code for the SichrPlace backend, with no business modules yet.
Solution: SichrPlace.Api, .Domain, .Application, .Infrastructure, .Jobs, .Tests, plus mobile/ (Expo).
Implement: Program.cs (DI, Serilog, Swagger, CORS policy "Pages", rate limiting), Identity + JWT with the four roles and policy-based authorization, EF Core DbContext + first migration (users, roles, user_consents, audit_log, files), a global exception handler returning RFC 7807 problem details, an audit-log interceptor for every state-changing request, health checks, appsettings structure with user-secrets for Stripe/PayPal/Firebase/Maps keys, docker-compose (mssql, api, caddy) for the droplet, and a GitHub Actions pipeline (build, test, deploy mobile web export to Pages, deploy API by SSH).
</task>

<format>

    File tree.

    Each file in its own fenced block with its path as a heading.

    A final "Run it" list: exact commands for local run, migration and deploy.

    A short list of anything you assumed.
    Target .NET 8, nullable enabled, file-scoped namespaces.
    </format>