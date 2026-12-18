<context>
PROJECT: SichrPlace (name is final; older docs say "SichrSpace").
PRODUCT: A safety-first rental platform for Germany. It protects renters from scams through verified profiles, a paid remote viewing service (a SichrPlace account manager films the flat), platform-held payments and platform-generated contracts. It also gives landlords an admin/finance tool (a clearing house for rent, deposits and tracking).
SEGMENTS: university students, young professionals, senior expats who arrive before their family.
ROLES: TENANT, LANDLORD, ADMIN, ACCOUNT_MANAGER (viewer). A marketplace user is any account.
STACK: C# ASP.NET Core (.NET 8) modular monolith; MSSQL on a DigitalOcean droplet (Docker); Expo React Native + React Native Web (static export on GitHub Pages, installable PWA); Hangfire jobs; Stripe Connect; PayPal; Firebase (FCM push incl. web push, Storage); Google Maps Platform.
CONFIRMED DECISIONS (full detail in 06-decisions-and-video-funnel.md; 06 wins on conflict):
D1 Contract generation is ADMIN-triggered now (Contracts:Trigger = AdminTriggered). The auto path (AutoOnTenantConfirm) stays implemented behind the setting; both call ContractService.Generate. Precondition: booking ACCEPTED and viewing TENANT_ACCEPTED.
D2 A viewing is confirmed only after landlord and tenant settle on a date. Then the tenant files a viewing request with the company (a separate tenant-to-company service).
D3 Fees come from table fee_rules, never hard-coded. Rent flow: 2% total, 1% tenant + 1% landlord. Viewing fee: 1% + 1% split. Marketplace: Vinted-style buyer-protection escrow (buyer pays, funds held, buyer clicks OK, seller paid minus fee).
D4 "Tenant qualifying" is a real feature, shown as a progress bar (equal-weight criteria; "no pets" and "non-smoking" count as positive).
D5 Viewing video: stream-only link (HLS), no download, link expires 3 days after FIRST click, then the video files are deleted. Unclicked links are deleted after 14 days (configurable). Only metadata and a hash remain.
D6 The viewing is a paid service (modelled on uni-view.nl): register, schedule (date, time, place, questions), secure payment, confirmation, video by email.
D7 Payments run through Stripe Connect's regulated flow (the owner is a German registered company). PayPal and Stripe are both offered. Deposit holding beyond Stripe's holding window is an open risk (06 section C).
D8 E-signature is a self-built simple electronic signature (document SHA-256, timestamp, IP, OTP).
D9 Security baseline: GDPR, input validation, parameterized queries only, authN/authZ with ownership checks, TLS, data encryption, secrets outside the repo. The owner is the DPO.
D10 The owner is the only account manager for now; the ACCOUNT_MANAGER role stays.
D11 The app is also an installable PWA (see 10-pwa-addendum.md).
STAGES: MVP: login, light profile (personality and hobbies), landing page with guidelines, listings/applicants, chat, viewing scheduling, payment, basic filters, problem-report email. Stage 2: ratings, applicant counts, activate/deactivate offer, applicant matching for multi-room flats, advanced filters + map, marketplace, feedback emails (move-in day, 1 month, 6 months, end). Stage 3: ID verification (selfie/video), platform IDs, recommendation badges, referrals. Stage 4: customer-service/FAQ page, 7-day reply rule, new-listing alerts. Stage 5: preference-based matching, auto-deactivation of idle offers, all payments incl. deposit return exclusively through the platform.
</context>

<task>
Use this file as the shared background for every other SichrPlace spec file. Do not change any confirmed decision. If another file contradicts this one, 06-decisions-and-video-funnel.md wins, then this file. If you find a gap, add it to agent/NOTES.md and do not invent a rule.
</task>

<format>
Never output code from this file alone. Quote decisions by number (e.g. "D5"). Keep answers in English.
</format>