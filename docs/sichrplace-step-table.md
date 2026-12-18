# SichrPlace: Step to Actor to UI Action to API Call to DB Change

Step numbers match the numbered step list. Table and column names are proposed, not taken from the journey image.


## A. Tenant

| Step | Actor | UI Action | API Call | DB Change |
|---|---|---|---|---|
| 1 | Tenant | Submits registration form | POST /auth/register/tenant | INSERT users (role=TENANT); INSERT tenant_profiles (empty) |
| 2 | Tenant | Ticks and accepts T&C | POST /users/me/consents | INSERT user_consents (user_id, doc_version, accepted_at) |
| 3 | Tenant | Opens dashboard | GET /tenants/me/dashboard | None (read) |
| 4 | Tenant | Saves profile form | PUT /tenants/me/profile | UPDATE tenant_profiles (photo, platform_id, phone, dob, place_of_birth, address) |
| 5 | Tenant | Uploads ID or selfie | POST /tenants/me/verification | INSERT verification_requests (status=PENDING); INSERT files |
| 6 | Tenant | Answers smart-matching prescreen | PUT /tenants/me/matching-preferences | UPSERT matching_preferences (student, gender, pets, smoking) |
| 7 | Tenant | Edits qualifying and financial info | PUT /tenants/me/qualifying | UPSERT tenant_qualifying (deadlines, pay_in_amount) |
| 8 | Tenant | Searches and filters listings | GET /apartments?filters=... | None (read) |
| 9 | Tenant | Opens a listing | GET /apartments/{id}; GET /tenants/me/last-seen?limit=5 | UPSERT last_seen_offers (tenant_id, apartment_id, seen_at); keep latest 5 per tenant |
| 10 | Tenant | Submits star rating | POST /apartments/{id}/ratings | INSERT ratings |
| 11 | Tenant | Clicks wishlist button | POST /tenants/me/wishlist/{apartmentId}; DELETE same path | INSERT or DELETE wishlist_items |
| 12 | Tenant | Opens wishlist tab | GET /tenants/me/wishlist | None (read) |
| 13 | Tenant | Sends chat message | POST /conversations/{id}/messages | INSERT messages; UPSERT conversations.last_message_at |
| 14 | Tenant | Opens messages tab | GET /conversations | UPDATE messages.read_at on open |
| 15 | Tenant | Submits booking form (stay, household, about tenant, reason, payer) | POST /apartments/{id}/booking-requests | INSERT booking_requests (status=SUBMITTED); INSERT booking_occupants |
| 16 | Tenant | Opens My Applications | GET /tenants/me/booking-requests | None (read) |
| 17 | System | None (automatic) | POST /booking-requests/{id}/screening (internal) | INSERT screening_results; UPDATE booking_requests.status=SCREENED |
| 18 | Tenant | Proposes viewing time | POST /booking-requests/{id}/viewing-requests | INSERT viewing_requests (status=REQUESTED) |
| 19 | Tenant | Opens emailed video link | GET /viewings/{id}/video | UPDATE video_links.activated_at on first open; expires_at = +3 days |
| 20 | Tenant | Clicks Apartment OK | POST /viewings/{id}/tenant-decision | UPDATE viewing_requests.status=TENANT_ACCEPTED; triggers contract draft |
| 21 | Tenant | Reviews and signs contract | GET /contracts/{id}; POST /contracts/{id}/sign | INSERT contract_signatures; UPDATE contracts.status=TENANT_SIGNED or SIGNED |
| 22 | Tenant | Completes Stripe onboarding | POST /payments/stripe/connect-session | UPSERT payment_accounts (stripe_customer_id) |
| 23 | Tenant | Pays security deposit | POST /contracts/{id}/deposit/payment-intent | INSERT payments (type=DEPOSIT, status=HELD); INSERT ledger_entries |
| 24 | Tenant | Pays first month rent | POST /contracts/{id}/rent-payments | INSERT payments (type=RENT, status=HELD) |
| 25 | Tenant | Opens rent schedule | GET /tenants/me/rent-schedule | None (read) |
| 26 | Tenant | Confirms arrival | POST /contracts/{id}/move-in-confirmation | UPDATE contracts.status=ACTIVE; UPDATE payments.status=RELEASABLE |
| 27 | System | None (automatic) | POST /contracts/{id}/rent-payments/{pid}/payout (internal) | UPDATE payments.status=PAID_OUT; INSERT ledger_entries |
| 28 | System | None (automatic) | Stripe application fee (internal) | INSERT ledger_entries (type=PLATFORM_FEE_2PCT) |
| 29 | System | Receives email | Job rent-reminder-job | INSERT notifications (T-10, T-3, T-0); UPDATE rent_schedule.reminder_flags |
| 30 | System | None (automatic) | POST /contracts/{id}/deposit/release (internal) | UPDATE payments.status=RELEASED; UPDATE contracts.status=ENDED |

## B. Landlord

| Step | Actor | UI Action | API Call | DB Change |
|---|---|---|---|---|
| 31 | Landlord | Submits registration form | POST /auth/register/landlord | INSERT users (role=LANDLORD); INSERT landlord_profiles |
| 32 | Landlord | Accepts T&C | POST /users/me/consents | INSERT user_consents |
| 33 | Landlord | Opens dashboard | GET /landlords/me/dashboard | None (read) |
| 34 | Landlord | Saves profile | PUT /landlords/me/profile | UPDATE landlord_profiles (ID data, company name and address) |
| 35 | Landlord | Uploads ID or selfie | POST /landlords/me/verification | INSERT verification_requests; INSERT files |
| 36 | Landlord | Submits new listing form | POST /apartments | INSERT apartments; INSERT apartment_amenities; INSERT availability |
| 37 | Landlord | Edits or unlists listing | PUT /apartments/{id}; DELETE /apartments/{id} | UPDATE apartments (or status=UNLISTED) |
| 38 | Landlord | Reads and replies to chat | GET /conversations; POST /conversations/{id}/messages | INSERT messages; UPDATE read_at |
| 39 | Landlord | Opens booking requests table | GET /landlords/me/booking-requests?view=table | None (read) |
| 40 | Landlord | Clicks Accept or Decline | POST /booking-requests/{id}/decision | UPDATE booking_requests.status; on accept, auto-DECLINE other open requests for that apartment (one at a time) |
| 41 | Landlord | Picks viewing time | POST /viewing-requests/{id}/accept | UPDATE viewing_requests (status=CONFIRMED, slot) |
| 42 | Landlord | Lets account manager in | See steps 54-56 | See steps 54-56 |
| 43 | Landlord | Reviews and signs contract | GET /contracts/{id}; POST /contracts/{id}/sign | INSERT contract_signatures; UPDATE contracts.status=SIGNED when both signed |
| 44 | System | None (automatic) | POST /landlords/me/tenancies (internal) | INSERT tenancies (rent, utilities, deposit=2x, dates, notice period, due day, next_due_date, notes, status) |
| 45 | Landlord | Opens deposits page | GET /landlords/me/deposits | None (read) |
| 46 | Landlord | Opens payments page with filters | GET /landlords/me/payments?tenantId=&apartmentId= | None (read) |
| 47 | Landlord | Opens traffic dashboard | GET /landlords/me/analytics/traffic | None (read from listing_view_events) |
| 48 | Landlord | Opens financial dashboard | GET /landlords/me/analytics/financials | None (read from payments, ledger_entries) |

## C. Admin / account manager

| Step | Actor | UI Action | API Call | DB Change |
|---|---|---|---|---|
| 49 | Admin | Logs in, opens dashboard | POST /auth/login; GET /admin/dashboard | INSERT audit_log |
| 50 | Admin | Opens verification queue | GET /admin/verifications | None (read) |
| 51 | Admin | Approves or rejects | POST /admin/verifications/{id}/decision | UPDATE verification_requests.status; UPDATE users.verified; INSERT audit_log |
| 52 | Admin | Opens viewing requests | GET /admin/viewing-requests | None (read) |
| 53 | Admin | Assigns account manager | POST /admin/viewing-requests/{id}/assign | UPDATE viewing_requests.account_manager_id |
| 54 | Account Manager | Calls landlord, enters slot | POST /admin/viewing-requests/{id}/confirm-slot | UPDATE viewing_requests.slot_confirmed_at |
| 55 | System | Sends code email | POST /admin/viewing-requests/{id}/access-code | INSERT access_codes (hashed, expires_at) |
| 56 | Account Manager | Records and uploads video | POST /viewings/{id}/video | INSERT viewing_videos (storage_key, delete_after=+3 months); UPDATE viewing_requests.status=DONE |
| 57 | System | Tenant receives email | POST /viewings/{id}/video/share-link (internal) | INSERT video_links (token, expires_at=activated+3 days) |
| 58 | System | None (automatic) | Job video-retention-job | DELETE viewing_videos older than 3 months (and storage object) |
| 59 | Admin | Manages users | GET/PATCH/DELETE /admin/users/{id} | UPDATE or soft-delete users; INSERT audit_log |
| 60 | Admin | Edits automation rules | GET/PUT /admin/automations | UPSERT automation_rules |
| 61 | Admin | Opens finance view | GET /admin/finance/summary | None (read) |
| 62 | Admin | Generates contract | POST /admin/contracts | INSERT contracts (snapshot of tenant, landlord, offer and booking data; status=DRAFT) |

## D. Marketplace

| Step | Actor | UI Action | API Call | DB Change |
|---|---|---|---|---|
| 63 | Marketplace user | Logs in or registers | POST /auth/login; POST /auth/register | INSERT users (if new) |
| 64 | Buyer | Filters items | GET /marketplace/items?filters=... | None (read) |
| 65 | Buyer | Clicks an offer | GET /marketplace/items/{id} | None (read) |
| 66 | Buyer | Messages seller or Buy now | POST /marketplace/items/{id}/messages; POST /marketplace/items/{id}/orders | INSERT messages; or INSERT marketplace_orders (status=CREATED) |
| 67 | Buyer | Pays fee on deposit | POST /marketplace/orders/{id}/deposit | INSERT payments (status=HELD); UPDATE orders.status=DEPOSITED |
| 68 | Buyer | Receives item | None (physical handover) | None |
| 69 | Buyer | Clicks OK | POST /marketplace/orders/{id}/confirm | UPDATE orders.status=COMPLETED |
| 70 | Seller | Edits item or creates offer | PUT /marketplace/items/{id}; POST /marketplace/items | UPDATE or INSERT marketplace_items |
| 71 | Seller | Opens offer messages | GET /marketplace/conversations | UPDATE messages.read_at |
| 72 | Seller | Agrees with buyer | POST /marketplace/orders/{id}/accept | UPDATE orders.status=ACCEPTED |
| 73 | System | Seller sees deposit as held | Escrow state HELD | payments.status=HELD (no change) |
| 74 | Seller | Marks item handed over | POST /marketplace/orders/{id}/handover | UPDATE orders.status=HANDED_OVER |
| 75 | System | Seller sees payout | POST /marketplace/orders/{id}/payout (internal) | UPDATE payments.status=PAID_OUT; INSERT ledger_entries (amount minus 2%) |
| 76 | Seller | Marks item sold out | PATCH /marketplace/items/{id}/status | UPDATE marketplace_items.status=SOLD |

## Conventions
- Status columns use enums, e.g. booking_requests: SUBMITTED, SCREENED, ACCEPTED, DECLINED.
- payments.status: HELD, RELEASABLE, PAID_OUT, RELEASED.
- All state-changing endpoints should also write to `audit_log`; only the admin rows list it explicitly.
- Money movements go through `ledger_entries` (double-entry), including the 2% platform fee.