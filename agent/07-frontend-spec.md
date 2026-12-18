<context>
See 00-master-context.md. Expo (React Native + RN Web), TypeScript, Expo Router, React Query, a generated API client from openapi.yaml, i18n (EN, DE; TR optional). Static export deployed to GitHub Pages (use hash routing or a 404.html redirect).
DESIGN SYSTEM (from the PDF): primary blue #2563EB (shades #b1c7f8, #82a6f4, #5484ef, #134cca, #0e3b9c, #0a296d), backgrounds #F9FAFB and #E5E7EB, accent emerald #10B981 or amber #F59E0B; headings Poppins/Inter, body Inter/Roboto. Slogan options: "Your safe search starts here.", "Safe spaces, smart choices.", "Easy search. Secure offers.", "Smart search. Smooth move." Inspiration: wunderflats, HousingAnywhere, uni-view (landing); ImmobilienScout and WG-Gesucht (search); Booking.com (offer page); Subframe, Muzli, Dribbble (visual).
SCREENS: Landing with platform description, guidelines and 12-step instructions; top bar [Apartments] [Viewing request] [Marketplace] [Login]; Search with a top filter row and a map toggle; Offer card = left (main photo, exact address), middle (rent/month incl. utilities, TV fee, cleaning, wifi), right (type, m2, single/double beds, move-in/out); Offer detail = gallery + floor plan + share + wishlist; address; price/deposit/size/type/furnished/rooms/beds; amenities block; descriptions of flat and area; full amenities list; availability (min stay, move-in/out); a sticky side card (landlord name, message, request to book, how to book, customer service, contact); Booking form (wunderflats-style); Viewing request form (apartment ID, hh:mm, date, questions, attention points); Tenant dashboard (profile, applications with status chips, smart matching, qualifying progress bar, wishlist, last seen 5, messages); Landlord dashboard (listings, booking requests table to compare, tenants-in-slots with paid/until deadline/overdue chips, money-flow graphs, traffic); Video player page (streamed, no download, countdown to expiry); Contract sign page; Admin web console (can be a separate web-only route group).
</context>

<task>
Create the Expo app structure and implement the MVP screens with mock data first (MSW or JSON fixtures), then wire them to the generated API client. Start with: theme tokens, navigation, Landing, Search + OfferCard, OfferDetail, Auth screens, Tenant dashboard with the qualifying ProgressBar component. Include accessibility basics (labels, contrast, focus order) and an e2e smoke test using Playwright against the web export.
</task>

<format>

    File tree.

    Code per file in its own fenced block (path as heading).

    Commands to run the web export and publish to GitHub Pages.

    A checklist of which screens are done and which are mocked.
    </format>