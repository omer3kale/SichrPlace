<context>
SichrPlace must also be an installable PWA. Frontend = Expo Router web export (npx expo export -p web) on GitHub Pages; backend = ASP.NET Core API on the droplet. Read 00, 01, 07 first. This file adds to 01 and 07; where they differ, this file wins for the web build.
FACTS: Expo Router does not generate a PWA manifest automatically. Put manifest.json in public/ and link it in the head; add service workers with Workbox run after the export (build:web = expo export -p web && workbox-cli generateSW). GitHub Pages serves project sites under /<repo>/, so manifest start_url and scope, the service-worker registration scope and every asset URL must use the same base path (or use relative ./ paths). iOS web push works only after the user adds the app to the Home Screen, over HTTPS, with a manifest using display standalone, and the permission prompt must follow a user tap.
DESIGN DECISIONS:

    Base path: either a custom domain (e.g. app.sichrplace.de via CNAME on Pages, so base = /) or the /<repo>/ subpath. A custom domain is simpler; use it if available. Set experiments.baseUrl in app.json to match.

    Hash or 404.html routing for deep links (Pages has no SPA fallback).

    Caching rules: cache the app shell and static assets only. NEVER cache API responses containing personal data, ID documents, contracts, payments, or video segments. Video streaming endpoints must bypass the service worker (network only).

    Offline: show the app shell and last viewed listings (public data only); a clear "you are offline" banner; queue nothing that involves money.

    Push: Firebase Cloud Messaging web (firebase-messaging-sw.js at the scope root). Native build later can reuse the same server-side FCM sender. Prompt for permission after a user tap, never on load.

    Security: HTTPS only, CSP header from the API and meta tag, no tokens in localStorage if avoidable (prefer secure, HttpOnly cookies for the web session; the video session binding in 06 section B already uses cookies, so the web build must send credentials and the API must set CORS allow-credentials for the Pages origin only).

    Payments: Stripe and PayPal checkout run in redirect or hosted mode inside the PWA; no card data touches your code.

    Google Maps: the JS API key is public, so restrict it by HTTP referrer to the web origin.

    Stripe Connect onboarding returns to a deep link; make sure the return URL is valid in the PWA.
    </context>

<task>

    Add public/manifest.json (name SichrPlace, short_name SichrPlace, display standalone, start_url and scope per the base path, theme_color #2563EB, background_color #F9FAFB, icons 192/512 including maskable, lang en).

    Add the manifest link, theme-color meta, apple-touch-icon and apple-mobile-web-app-capable tags in the root HTML template.

    Add workbox-config.js and the build:web script; precache the shell and hashed assets; runtime caching: stale-while-revalidate for public listing images, network-only for /api/ and /stream/.

    Add firebase-messaging-sw.js and a registerPush() function that is called after a user tap; store the FCM token through POST /me/devices (add the endpoint and the device_tokens table to 02 and 04).

    Add an install prompt component (beforeinstallprompt on Android/desktop; instruction sheet for iOS Add to Home Screen).

    Update the GitHub Actions deploy to run build:web and publish dist/ to Pages, and add a Lighthouse PWA check as a CI step.

    Add Playwright tests: manifest is valid, service worker registers, offline shell loads, /api and /stream are never served from cache.
    </task>

<format>
Output: (1) a file tree of changes; (2) each file in its own fenced block with its path as heading; (3) the commands to build and test locally; (4) a list of the config values that depend on the base path. Code in TypeScript/JS only for the frontend; C# only for the endpoint and migration.
</format>