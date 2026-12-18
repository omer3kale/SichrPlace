<context>
See 00-master-context.md, 06-decisions-and-video-funnel.md and 01-architecture.md. Database: MSSQL via EF Core code-first. Naming: snake_case tables, Guid PKs, UTC datetimeoffset, soft-delete on users and listings, rowversion for concurrency on payments, contracts, booking_requests.
ENTITIES (group -> tables):
IDENTITY: users(role, email, verified, platform_id, status), user_consents(doc_version, accepted_at), tenant_profiles(photo, phone, dob, place_of_birth, address, is_student, company_name, personality_type, hobbies, habits), landlord_profiles(same plus company address), matching_preferences(student, gender, pets, smoking, habits), tenant_qualifying(completeness_pct = fulfilled equal-weight criteria / total, deadlines, pay_in_amount), verification_requests(status, files), recommendation_badges, referrals.
LISTINGS: apartments(landlord_id, exact address, lat, lng, price, deposit, size, property_type, furnished, rooms, single_beds, double_beds, notice_period, payment_due_day, min_stay, status ACTIVE/INACTIVE/UNLISTED/EXPIRED, is_exchange), apartment_rooms, apartment_amenities, availability(move_in, move_out, flexible), included_services, apartment_media, ratings, wishlist_items, last_seen_offers (keep 5), listing_view_events.
COMMUNICATION: conversations, messages(read_at), notifications, tickets, automation_rules, email_log.
BOOKING: booking_requests(status, stay dates, extend_later, reason, institution, payer_type, explanation), booking_occupants(adult/child/pet), screening_results.
VIEWING: viewing_requests(status, apartment_id, tenant_id, agreed_slot, questions, account_manager_id), viewing_payments, access_codes(hashed, expires), landlord_filming_consents(apartment_id, allowed_areas, excluded_areas, signed_at, version), viewing_videos(storage_key, hls_prefix, sha256, duration_s, recorded_at, consent_id, deleted_at), video_links(token_hash, session_binding_hash, first_opened_at, expires_at=first_opened_at+3 days, revoked_at, last_access_at, access_count), video_access_log(link_id, ip_hash, ua, ts).
CONTRACT: contracts(snapshot json, status, generated_by_admin_id), contract_signatures.
TENANCY: tenancies(rent, utilities warm/kalt, deposit = 2x monthly rent, dates, notice_period, due_day 1-31, next_due_date, status NEW/CUSTOMER/CONTRACT_SIGNED/COMPLETE/MISSING_DATA, notes), rent_schedule(due_date, amount, status PAID/UNTIL_DEADLINE/OVERDUE, reminder_flags).
MONEY: fee_rules(type VIEWING/RENT/MARKETPLACE, payer TENANT/LANDLORD/BUYER/SELLER, percent), payments(type VIEWING_FEE/DEPOSIT/RENT/MARKETPLACE, provider, provider_ref, status), ledger_entries(double entry, account, debit, credit, type incl. PLATFORM_FEE), payment_accounts, webhook_events(event_id unique).
MARKETPLACE: marketplace_items, marketplace_orders.
DEVICES: device_tokens(user_id, fcm_token, platform, created_at) for PWA/native push.
ADMIN: audit_log, reports(listing/user), gdpr_requests.
</context>

<task>
Generate the EF Core entity classes (Domain project), enums, IEntityTypeConfiguration classes with indexes and constraints, and one migration for the IDENTITY and LISTINGS groups only. Then output SQL-agnostic DBML (dbdiagram.io syntax) for ALL groups so I can view the whole schema.
Rules: money as decimal(18,2); unique index on (apartment_id, tenant_id) for active booking requests; unique webhook_events.event_id; ledger rows are never updated; every FK has an index.
</task>

<format>

    DBML for the full schema.

    C# per group, one file per entity, grouped under folder headings.

    Notes on index choices (max 10 lines).
    </format>