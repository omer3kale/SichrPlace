<context>
See 00-master-context.md, 06-decisions-and-video-funnel.md and 02-domain-model.md. Every state change must be written by a domain method that rejects illegal transitions and writes audit_log.
MACHINES:
BookingRequest: SUBMITTED -> SCREENED -> ACCEPTED | DECLINED | WITHDRAWN. Accepting one request on an apartment auto-declines other open requests (single-room flats). For multi-room flats, accepting up to the number of free rooms is allowed (stage 2 matching).
ViewingRequest: DRAFT (tenant and landlord agreed a slot) -> REQUESTED (tenant submitted the form) -> ASSIGNED (admin picked an account manager) -> SLOT_CONFIRMED (manager called the landlord) -> AWAITING_PAYMENT -> PAID -> CODE_SENT -> RECORDED -> DELIVERED -> TENANT_ACCEPTED | TENANT_REJECTED. TENANT_REJECTED triggers email #3B (next two viewings free; full refund if none work out). Videos are deleted 3 days after the first click (see VideoLink).
VideoLink: CREATED -> ACTIVATED (first click; sets first_opened_at and expires_at = first_opened_at + 3 days; token bound to the browser session) -> EXPIRED | REVOKED | DELETED (unclicked for 14 days). Streaming only, signed short-lived segments, no download. On EXPIRED/DELETED a job deletes the files and keeps metadata only.
Contract: DRAFT (admin generates; precondition: booking ACCEPTED and viewing TENANT_ACCEPTED; setting Contracts:Trigger = AdminTriggered | AutoOnTenantConfirm, same Generate method) -> SENT -> TENANT_SIGNED | LANDLORD_SIGNED -> SIGNED -> ACTIVE (move-in confirmed) -> ENDED | TERMINATED.
Payment: CREATED -> HELD -> RELEASABLE -> PAID_OUT | REFUNDED | RELEASED(deposit) | DISPUTED.
MarketplaceOrder: CREATED -> ACCEPTED -> DEPOSITED -> HANDED_OVER -> COMPLETED (buyer clicks OK) -> PAID_OUT (price minus commission) | DISPUTED | CANCELLED. Seller cannot access funds before COMPLETED.
RentScheduleItem: UPCOMING -> UNTIL_DEADLINE -> PAID | OVERDUE. Reminders at T-10, T-3 and T-0.
Verification: PENDING -> APPROVED | REJECTED.
Listing: DRAFT -> ACTIVE <-> INACTIVE -> UNLISTED. Stage 5: auto-INACTIVE after N days without landlord interaction.
TenantQualifying: completeness_pct = fulfilled criteria / total criteria x 100, equal weights; no pets and non-smoking count as fulfilled; this is the progress bar shown in the UI.
</context>

<task>
Implement each state machine as a C# class in SichrPlace.Domain (a Transition table or Stateless-library style), with guard conditions, a domain event per transition, and xUnit tests covering every legal transition and at least three illegal ones per machine. Also give a Mermaid stateDiagram-v2 for each machine.
</task>

<format>

    Mermaid diagrams (one block per machine).

    C# code per machine (file path as heading).

    xUnit tests (file path as heading).
    </format>