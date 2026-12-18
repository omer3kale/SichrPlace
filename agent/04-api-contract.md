<context>
See 00-master-context.md and 06-decisions-and-video-funnel.md. REST under /api/v1, JSON, JWT bearer. Attached are the existing step list and step table (sichrplace-step-list.md, sichrplace-step-table.md); they define 76 endpoints. Apply these corrections to them:

    Step 19/57: video link expires 3 days after first click, stream-only; files deleted afterwards (see 06 section B).

    Step 62: contract generation is admin-only; remove the auto trigger on step 20. Step 20 only sets viewing TENANT_ACCEPTED and notifies admin.

    Step 18: replace with POST /viewing-requests (separate company service form: apartment_id, date, time hh:mm, questions, "what should we pay attention to"). Precondition: the booking is ACCEPTED and slot agreed. Outsiders (no search history) register first and supply place details.

    Fees come from fee_rules (rent 2% = 1% tenant + 1% landlord; marketplace Vinted-style).

    Add: GET /tenants/me/qualifying/progress (returns pct), POST /apartments/{id}/activate and /deactivate, POST /reports (listing or user), GET /apartments/map?bbox=, GET /users/{id}/public-profile (limited view: hobbies, habits, personality, no private data), POST /landlords/me/apartments/{id}/match-applicants (stage 2), GET/POST /tickets, POST /support/problem-report (MVP email), GDPR: POST /me/gdpr/export and /me/gdpr/delete.

    Add: POST /me/devices (FCM token), POST /admin/viewings/{id}/video, POST /admin/viewings/{id}/video/publish, GET /viewings/{id}/video/session, GET /stream/{linkId}/playlist.m3u8, GET /stream/{linkId}/seg/{n}, POST /admin/video-links/{id}/revoke, POST /landlords/me/apartments/{id}/filming-consent.

    Search filters: city/area, beds single/double, max people, amenities, equipment, price range, timeslot, flexible/fixed, furnished, earliest move-in, move-in/out dates, exclude stays under 2 weeks, exclude room exchanges, pets, property type (shared room, private room, studio, apartment), rooms. Landlord-side applicant filters: student or not, habits, timeslot, flexible terms, minimum security guarantee.

    Search card (left/middle/right blocks) and detail page layout from the PDF.
    </context>

<task>
Create the full OpenAPI 3.1 document (YAML) for the MVP and stage-2 endpoints: auth, consents, profiles, verification, apartments (CRUD, search, map, wishlist, ratings, last-seen), conversations/messages (+SignalR hub contract), booking requests, viewing requests, video links, contracts, payments (Stripe Connect, PayPal, webhooks), tenancies/rent schedule, landlord dashboards, admin (verifications, viewings, users, finance, reports, tickets, automations), marketplace.
For each endpoint include the roles allowed, request/response schemas, error codes and the state-machine precondition it enforces. Mark each endpoint with the stage (MVP, S2, S3, S4, S5).
</task>

<format>

    openapi.yaml in one fenced block (split into 3 parts if long: paths, components, webhooks).

    A table: endpoint | role | stage | state precondition.

    List of any ambiguities for 06-open-questions.md.
    </format>