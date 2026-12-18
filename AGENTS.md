SichrPlace rules (injected into every agent run)

Stack: C# .NET 8 modular monolith, MSSQL (EF Core), Expo RN + web (installable PWA), Stripe Connect, PayPal, Firebase (FCM, Storage), Google Maps.
Specs: agent/. Order of authority: 06 > 00 > 05 > 02/03/04 > 07. Task lists: agent/tasks/. Open questions: agent/NOTES.md.
Non-negotiable product rules

    Money only via ledger_entries (append-only, never update). Fees come from fee_rules, never hard-coded (rent 2% = 1% tenant + 1% landlord).

    State changes only through domain methods in the state machines (agent/03). Every transition writes audit_log.

    Contract generation is admin-triggered; setting Contracts:Trigger = AdminTriggered | AutoOnTenantConfirm; both call ContractService.Generate.

    Viewing videos: HLS stream only, no download route, link expires 3 days after FIRST click, files then deleted; unclicked links deleted after 14 days.

    Webhooks are idempotent (store event id). Never cache /api or /stream in the PWA service worker.

Code rules

    .NET 8, nullable on, file-scoped namespaces, EF Core code-first, parameterized queries only.

    Every endpoint: role policy + ownership check + FluentValidation + one IDOR test.

    Secrets only in user-secrets/env. No PII in logs.

Token rules

    Read only what the task names. Never open the whole agent/ folder.

    Output diffs only. No explanations unless asked. Max 5-line status at the end.

    Run only the touched module's tests.

    Unclear rule: append to agent/NOTES.md and stop; do not invent.

## File access rules
- Never read agent/NOTES.md. Only append to it with: echo "- <question>" >> agent/NOTES.md
- If a read fails ("path does not exist"), do not retry or search. Continue with the information in the task, and add one line to the final status.
- Do not list directories to look for files. Use only the paths named in the task.
- Create agent/tasks/<module>.md with a single write, never read it first.