<context>
See 00-master-context.md, 06-decisions-and-video-funnel.md and 01 to 04. Build in this order. Each module is done only when its acceptance criteria pass in automated tests. Give an implementing model ONE module at a time with files 00, 06 (section A), 02, 03 and the module's OpenAPI slice only.
M1 Foundation (see 01-architecture.md).
M2 Profiles + consents + qualifying progress bar. AC: profile completeness pct updates when fields are saved; public-profile hides sensitive fields.
M3 Listings + search + Google Maps. AC: all filters work in combination; short stays (<2 weeks) and exchange offers excluded on request; exact address is hidden from anonymous users; last-seen keeps 5; wishlist toggles.
M4 Chat (SignalR) + notifications + FCM. AC: unread counts; 7-day reply reminder job (stage 4 flag, off by default).
M5 Booking requests + screening + landlord comparison table. AC: one-at-a-time acceptance for single-room flats; the request form fields as in the PDF; landlord sees limited applicant profile.
M6 Verification + admin queue. AC: ID/selfie stored encrypted; approve/reject writes audit.
M7 Viewings (before M7b, no video funnel yet): tenant request form -> admin assign -> manager call -> pay (Stripe/PayPal) -> access code -> video upload -> streaming link with 48h expiry -> tenant decision -> emails #1, #2, #3, #3B. AC: payment, assignment, access code and decision work.
M7b Video funnel (spec: 06 section B): HLS transcode, link service, token and cookie binding, streaming endpoints, expiry job deleting files 3 days after first click, 14-day unclicked cap, watermark in the player, landlord filming consent. AC: link unusable after expiry; second session cannot reuse the token; no download route; files deleted by the job.
M8 Contracts: admin generates a snapshot-based PDF; e-sign by both; tenancy created on SIGNED.
M9 Money: Stripe Connect onboarding, deposit (2 months rent) + first rent held, release on move-in confirmation, recurring rent with 2% application fee, rent schedule + reminder emails, ledger. AC: ledger always balances; webhooks idempotent; refunds supported.
M10 Landlord administration: tenant slots per apartment, status paid/until deadline/overdue, rent sums, money-flow graphs, traffic dashboard.
M11 Admin dashboard: platform health, listings, users, viewing map, upload queue, turnaround analytics, payments/refunds/disputes, trust and safety, GDPR queue, analytics.
M12 Marketplace (Vinted-style escrow, configurable commission).
M13 Stage 2+: ratings, applicant matching, feedback emails, advanced filters, recommendation badges, referrals, preference matching.
</context>

<task>
When I paste "IMPLEMENT M<n>", do this:

    Restate the acceptance criteria in a checklist.

    List files to create or change.

    Write the code, small commits at a time.

    Write the tests (xUnit + WebApplicationFactory integration tests against SQL Server in Testcontainers).

    End with a self-review against the checklist and the list of things not done.
    Do not touch other modules. Do not invent business rules; if something is missing, add it to agent/NOTES.md.
    </task>

<format>
Use the sections: Checklist, Files, Code (one fenced block per file with its path), Tests, Self-review. Keep each answer to a single module.
</format>