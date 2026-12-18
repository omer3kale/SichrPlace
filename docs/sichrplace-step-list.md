# SichrPlace: Numbered Step List (Actor + Action + Endpoint)

Endpoints are proposed REST routes under `/api/v1`. The journey image has no endpoint names. Adjust them to your controller naming. Format: `N. [Actor] Action -> METHOD /path`

## A. Tenant flow
1. [Tenant] Registers an account -> `POST /auth/register/tenant`
2. [Tenant] Accepts terms and conditions -> `POST /users/me/consents`
3. [Tenant] Opens dashboard (profile, applications, smart matching, qualifying, wishlist, last seen, messages) -> `GET /tenants/me/dashboard`
4. [Tenant] Creates or edits profile (photo or Verif selfie, platform ID, ID, phone, date and place of birth, address) -> `PUT /tenants/me/profile`
5. [Tenant] Uploads ID or selfie for verification -> `POST /tenants/me/verification`
6. [Tenant] Answers smart-matching prescreen (student, gender, pets, smoking) -> `PUT /tenants/me/matching-preferences`
7. [Tenant] Sets tenant-qualifying and financial info (deadlines, pay-in amount) -> `PUT /tenants/me/qualifying`
8. [Tenant] Browses and filters apartment listings -> `GET /apartments?filters=...`
9. [Tenant] Opens a listing; the last 5 viewed are recorded -> `GET /apartments/{id}` and `GET /tenants/me/last-seen?limit=5`
10. [Tenant] Rates an apartment -> `POST /apartments/{id}/ratings`
11. [Tenant] Adds or removes a wishlist item -> `POST /tenants/me/wishlist/{apartmentId}` and `DELETE /tenants/me/wishlist/{apartmentId}`
12. [Tenant] Lists the wishlist -> `GET /tenants/me/wishlist`
13. [Tenant] Messages the landlord -> `POST /conversations/{id}/messages`
14. [Tenant] Reads message threads -> `GET /conversations`
15. [Tenant] Submits a booking request (stay duration, household, about tenant, reason for moving, payer, explanation) -> `POST /apartments/{id}/booking-requests`
16. [Tenant] Checks application status (accepted, waiting, rejected) -> `GET /tenants/me/booking-requests`
17. [System] Runs screening on the request -> `POST /booking-requests/{id}/screening` (internal)
18. [Tenant] Discusses viewing time with the landlord and sends a viewing request -> `POST /booking-requests/{id}/viewing-requests`
19. [Tenant] Receives the account-manager video link (non-downloadable, expires 3 days after activation) -> `GET /viewings/{id}/video` (signed URL)
20. [Tenant] Confirms the apartment is acceptable after the viewing -> `POST /viewings/{id}/tenant-decision`
21. [Tenant] Reviews the generated contract and signs -> `GET /contracts/{id}` and `POST /contracts/{id}/sign`
22. [Tenant] Connects Stripe (Stripe Connect onboarding) -> `POST /payments/stripe/connect-session`
23. [Tenant] Pays the security deposit into the SichrPlace deposit account -> `POST /contracts/{id}/deposit/payment-intent`
24. [Tenant] Pays the first month's rent -> `POST /contracts/{id}/rent-payments`
25. [Tenant] Views the rent schedule (days to pay in, amount, amount left to pay) -> `GET /tenants/me/rent-schedule`
26. [Tenant] Confirms arrival, which lifts the deposit hold -> `POST /contracts/{id}/move-in-confirmation`
27. [System] Releases the first rent to the landlord -> `POST /contracts/{id}/rent-payments/{pid}/payout` (internal)
28. [System] Takes the 2% platform fee on recurring rent and routes it to the SichrPlace account -> Stripe application fee (internal)
29. [System] Sends reminder emails 10 days before, 3 days before and on the deadline day -> scheduled job `rent-reminder-job`
30. [System] Releases the security deposit when the rent period is over -> `POST /contracts/{id}/deposit/release` (internal)

## B. Landlord flow
31. [Landlord] Registers an account -> `POST /auth/register/landlord`
32. [Landlord] Accepts terms and conditions -> `POST /users/me/consents`
33. [Landlord] Opens dashboard (profile, listings, payments, messages, booking requests) -> `GET /landlords/me/dashboard`
34. [Landlord] Creates or edits profile (photo or selfie, platform ID, ID, student flag, phone, date and place of birth, address, company name and address) -> `PUT /landlords/me/profile`
35. [Landlord] Uploads ID or selfie for verification -> `POST /landlords/me/verification`
36. [Landlord] Creates a listing (exact address, price, deposit, size, type, furnished, rooms, beds, amenities, descriptions, availability, notice period, payment due date) -> `POST /apartments`
37. [Landlord] Edits or unlists a listing -> `PUT /apartments/{id}` and `DELETE /apartments/{id}`
38. [Landlord] Reads and replies to messages -> `GET /conversations` and `POST /conversations/{id}/messages`
39. [Landlord] Views booking requests in a comparison table -> `GET /landlords/me/booking-requests?view=table`
40. [Landlord] Accepts or declines a booking request (only one accepted at a time) -> `POST /booking-requests/{id}/decision`
41. [Landlord] Accepts a viewing time -> `POST /viewing-requests/{id}/accept`
42. [Landlord] Lets the SichrPlace account manager in (code check) -> handled in A-Admin steps 54-56
43. [Landlord] Reviews and signs the generated contract -> `GET /contracts/{id}` and `POST /contracts/{id}/sign`
44. [System] Copies contract data into landlord tenant administration (customer, ID/passport, status, rent, utilities warm/kalt, deposit = 2 months, dates, notice period, due date, next due date, unit data, notes) -> `POST /landlords/me/tenancies` (internal, on contract signed)
45. [Landlord] Views deposits -> `GET /landlords/me/deposits`
46. [Landlord] Checks payments per tenant and apartment -> `GET /landlords/me/payments?tenantId=&apartmentId=`
47. [Landlord] Views traffic dashboard (best times for listing views) -> `GET /landlords/me/analytics/traffic`
48. [Landlord] Views financial dashboard (income, profitability) -> `GET /landlords/me/analytics/financials`

## C. Admin / account manager flow
49. [Admin] Logs in and opens dashboard -> `POST /auth/login` and `GET /admin/dashboard`
50. [Admin] Reviews user accounts and the verification queue (tenant and landlord ID data) -> `GET /admin/verifications`
51. [Admin] Approves or rejects verification -> `POST /admin/verifications/{id}/decision`
52. [Admin] Sees incoming viewing requests -> `GET /admin/viewing-requests`
53. [Admin] Assigns an account manager to a viewing request -> `POST /admin/viewing-requests/{id}/assign`
54. [Account Manager] Calls the landlord to confirm date and time -> `POST /admin/viewing-requests/{id}/confirm-slot`
55. [System] Emails a one-time code so the door is opened for the right person -> `POST /admin/viewing-requests/{id}/access-code`
56. [Account Manager] Visits, films the apartment and surroundings (no landlord face, voice not needed), uploads the video -> `POST /viewings/{id}/video`
57. [System] Emails the tenant a non-downloadable video link, which expires 3 days after activation -> `POST /viewings/{id}/video/share-link` (internal)
58. [System] Keeps apartment videos 3 months, then deletes them -> scheduled job `video-retention-job`
59. [Admin] Manages website user data (strong data security and storage needed) -> `GET/PATCH/DELETE /admin/users/{id}`
60. [Admin] Configures communication automation (emails, reminders) -> `GET/PUT /admin/automations`
61. [Admin] Tracks finances (deposits, 2% fees, payouts) -> `GET /admin/finance/summary`
62. [Admin] Generates a contract from the booking request, offer, and both parties' data -> `POST /admin/contracts` (also auto-triggered after the viewing, step 20)

## D. Marketplace flow
63. [Marketplace user] Logs in or creates an account (any type) -> `POST /auth/login` or `POST /auth/register`
64. [Buyer] Chooses to buy and filters items -> `GET /marketplace/items?filters=...`
65. [Buyer] Clicks an offer -> `GET /marketplace/items/{id}`
66. [Buyer] Messages the seller or taps "buy now" -> `POST /marketplace/items/{id}/messages` or `POST /marketplace/items/{id}/orders`
67. [Buyer] Pays the fee on deposit -> `POST /marketplace/orders/{id}/deposit`
68. [Buyer] Receives the item -> physical handover (no API)
69. [Buyer] Clicks OK, which confirms the transaction -> `POST /marketplace/orders/{id}/confirm`
70. [Seller] Chooses to sell, then edits an item or creates an offer -> `PUT /marketplace/items/{id}` or `POST /marketplace/items`
71. [Seller] Receives messages for offers -> `GET /marketplace/conversations`
72. [Seller] Agrees with the buyer -> `POST /marketplace/orders/{id}/accept`
73. [System] Deposit arrives but is held until handover (seller cannot reach it) -> escrow state `HELD`
74. [Seller] Offloads the item -> `POST /marketplace/orders/{id}/handover`
75. [System] Transfers the payment minus the 2% fee to the seller -> `POST /marketplace/orders/{id}/payout` (internal)
76. [Seller] Marks the item as sold out -> `PATCH /marketplace/items/{id}/status`

## Open questions
- The image does not say who triggers contract generation: Admin manually or the system after the viewing. Step 62 assumes both are possible.
- The image does not say who verifies viewing codes. Step 55 assumes the account manager checks the code on site.
- The image says "2% sent to SichrPlace" for rent and "fee minus 2%" for the marketplace. I assumed the 2% is a platform fee in both flows.
- Step 7 ("Tenant qualifying?") is marked uncertain in the image.
