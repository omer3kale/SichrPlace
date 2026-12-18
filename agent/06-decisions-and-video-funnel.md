<context>
Replaces the old 06-open-questions.md. Read 00-master-context.md first. Where this file disagrees with 00-05 and 07, this file wins and 00 must be updated by the same change.
A. Resolved decisions (owner answers, 18 Dec 2026)

D7 Payments run through Stripe Connect's regulated flow (separate charges and transfers). The owner is a registered company in Germany. Implement via IPaymentProvider; never move money outside Stripe/PayPal.
D8 Contract generation: admin-triggered now. Keep the confirm logic in code behind a setting: Contracts:Trigger = AdminTriggered (default) | AutoOnTenantConfirm. Both paths share the same domain method ContractService.Generate(bookingId, actor), so switching is a config change only.
D9 Viewing-service fee: paid by two parties, 1% each (tenant 1%, landlord 1%). Apply the same 1% + 1% split to the 2% rent fee (rent flow). Refund rule in email #3B stays: next two viewings free, full refund if none works out. Percentages live in table fee_rules, never hard-coded.
D10 Marketplace: Vinted-style buyer protection (buyer pays, funds held, buyer clicks OK, seller paid minus fee). Fee comes from fee_rules (type MARKETPLACE).
D11 Qualifying progress bar: every criterion has equal weight. "No pets", "non-smoking" etc. count as positive. pct = fulfilled criteria / total criteria x 100. Criteria: verified ID, complete profile, photo, matching prefs answered, financial info, reason for stay, payer defined, hobbies/personality filled, no pets, non-smoking, student/employment proof.
D12 E-signature: self-built "simple electronic signature". Per signature store: user_id, contract_id, SHA-256 of the exact PDF, timestamp, IP, user agent, an email or SMS OTP confirmation, and a consent text version. Generate PDFs with a C# library (e.g. QuestPDF or iText); store the hash and make the PDF immutable after SIGNED.
D13 Security baseline (C#): GDPR + input validation (FluentValidation on every DTO, reject unknown fields), parameterized queries only (EF Core; Dapper with parameters; no string-built SQL), authN/authZ (JWT, role + resource-ownership policies on every endpoint, IDOR tests), TLS everywhere + HSTS, data encryption (ASP.NET Data Protection for PII fields, TDE or column encryption for ID data, keys outside the repo), secrets in user-secrets/env, rate limiting, audit log. The owner is the DPO.
D14 Video funnel: see section B (the video is deleted 3 days after the first click; this supersedes the 48h rule in 00 Decision 5 and the 3-month retention).
D15 Account manager: the owner, at this stage. Keep the ACCOUNT_MANAGER role and the assignment table so more managers can be added later.
D16 PayPal and Stripe both are payment options for the same flows. Aim: users who pay through SichrPlace services pay no extra SichrPlace commission beyond the fee_rules above; provider processing fees still apply (see 06b risks).
B. Video funnel (subject of this file)

GOAL: the tenant watches the viewing video once, comfortably, but cannot keep, sell or pass it on.
FLOW:

    Landlord consent: before filming, the landlord signs a filming consent listing allowed and excluded areas (table landlord_filming_consents: apartment_id, allowed_areas, excluded_areas, signed_at, version). The viewer must tick each area on a checklist in the upload form. No faces of the landlord or other people; no documents, mail or screens in frame.

    Recording: the account manager films with phone/GoPro, uploads to private storage (Firebase Storage or a private bucket). The original is never public.

    Transcode: a job converts the upload to HLS (segmented, multiple bitrates). Original MP4 is deleted after transcoding. No direct file URL exists.

    Delivery email (#3): contains a link with an opaque one-time token (random 256-bit, stored hashed). The token is created in state CREATED.

    First click: the server checks entitlement (logged in as the tenant, payment PAID, token valid and unused-or-same-session), sets first_opened_at = now, expires_at = now + 3 days, state ACTIVATED, and binds the token to the browser session (secure, HttpOnly cookie) and optionally to a device id.

    Playback: the player requests the HLS playlist and segments from the API/CDN with a short-lived (minutes) signed token that is refreshed while the viewer is active and checked at every request. Limit concurrent streams per account to 1. Add a visible and invisible watermark with the viewer's email and platform id. Disable right-click/download controls in the web player; there is no download endpoint.

    Expiry: when expires_at passes, or the owner revokes, the link returns 410 Gone. A Hangfire job (video-expiry-job, every 15 minutes) then deletes the HLS files and the storage object, sets viewing_videos.deleted_at, and writes audit_log (who/what/when, no content).

    Unclicked links: a cap of 14 days after delivery (configurable, Video:UnclickedMaxDays) so a never-opened video does not live forever; then delete and notify the tenant.

    Decision: the tenant clicks "apartment OK" or "not OK" (email #3B on not OK). The decision is stored; the video is not needed after that.

    Disputes: keep only metadata (video id, hash, duration, timestamps) after deletion, not the footage.
    STATES: CREATED -> ACTIVATED -> EXPIRED | REVOKED | DELETED(unclicked cap).
    DB: viewing_videos(storage_key, hls_prefix, sha256, duration_s, recorded_at, consent_id, deleted_at); video_links(token_hash, session_binding_hash, first_opened_at, expires_at, revoked_at, last_access_at, access_count); video_access_log(link_id, ip_hash, ua, ts).
    API: POST /admin/viewings/{id}/video (upload init, returns signed upload URL); POST /admin/viewings/{id}/video/publish (sends email #3); GET /viewings/{id}/video/session (activates and returns a player session); GET /stream/{linkId}/playlist.m3u8 and /stream/{linkId}/seg/{n}.ts (token-checked); POST /admin/video-links/{id}/revoke.
    BEST PRACTICES TO FOLLOW: HLS/DASH instead of direct MP4; signed expiring URLs issued only after an entitlement check; short token lifetimes for segments, refreshed while the viewer is active; bind the token to a single object and to the browser session (cookie); rotate signing keys; limit concurrent streams; log access. These are deterrents, not DRM: a determined user can screen-record. Dynamic watermarking is the main answer to redistribution; add DRM (Widevine/FairPlay) later only if abuse appears.
    GDPR: the DPO (owner) keeps a record of processing for videos; legal basis = contract (viewing service) plus the landlord's written consent; retention = 3 days after first click (14 days max if unclicked); deletion is logged; data subjects can request erasure via POST /me/gdpr/delete.

C. Remaining risks to track

R1 Stripe holding limits: a connect guide states transfers must happen within 90 days in most countries, while rent deposits are held for months. Design the deposit flow so that the deposit is held by an approved mechanism (confirm with Stripe), for example capture later, a separately held balance, or fund segregation (private preview). Do not start the deposit module until this is confirmed in writing by Stripe.
R2 German deposit rules (maximum amount and segregation) must be checked against the contract template; the domain model currently uses 2x monthly rent.
R3 "No fees or commissions" (D16) conflicts with the 2% rent fee and the marketplace fee unless it means "no additional fee beyond those". Stripe and PayPal charge processing fees on every payment; decide who bears them.
R4 The "1% each" rule must be shown in the UI before payment.
</context>

<task>

    Update 00-master-context.md: replace Decisions 1, 3, 5 with D8, D9/D10 and the new D14 video rule; add D7, D11-D16.

    Update 02-domain-model.md and 03-state-machines.md for the video tables and VideoLink states in section B, landlord_filming_consents, and fee_rules(type, payer, percent).

    Implement the video funnel (module M7b) per section B: HLS transcoding job, link service, token and cookie binding, streaming endpoints, expiry and delete jobs, audit logging, watermark overlay in the Expo player (web).

    Add the contract-trigger setting and a test that both modes call the same Generate method.

    Write xUnit tests: link cannot be used after expiry, a second session cannot reuse the token, the file is deleted by the job, the unclicked cap works, the download route does not exist.
    </task>

<format>
Output in this order: (1) a diff for 00/02/03; (2) code per file with its path as a heading; (3) tests; (4) a list of the config keys added (Video:*, Contracts:Trigger, FeeRules). Keep all code in C# (.NET 8) and TypeScript (Expo). No prose beyond the lists.
</format>