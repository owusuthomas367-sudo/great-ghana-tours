# Great Ghana Tours

A responsive, installable travel-tour website/PWA starter project.

## Included
- Mobile-friendly website and Android-installable Progressive Web App (PWA)
- Ghana destination and sample tour sections
- Booking enquiry form with WhatsApp/email handoff
- Web app manifest and service worker for basic offline caching

## Important before launch
1. Replace `233XXXXXXXXX` in `app.js` with your verified WhatsApp Business number. Use country code and digits only, e.g. `233XXXXXXXXX`.
2. Replace sample tour descriptions/photos and add your real business contact details, policies, guide information, confirmed prices and availability.
3. The booking form currently sends an enquiry, NOT a confirmed reservation.
4. Online payment is NOT activated in this starter. Do not collect or store card details in this website.

## Run on Android
1. Extract this ZIP using your phone's Files app.
2. Upload the extracted folder to a static hosting service that supports HTTPS (for example, GitHub Pages).
3. Open the published HTTPS website in Chrome on Android.
4. Use Chrome menu (⋮) > **Install app** or **Add to Home screen**.
5. The installed PWA opens like an app. A PWA is not yet a Play Store APK/AAB.

## Publish with GitHub Pages (free)
1. Sign in or create a GitHub account.
2. Create a public repository named `great-ghana-tours`.
3. Upload all files from this folder to the repository root (not the ZIP file).
4. Open repository **Settings > Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for the deployment link to appear. Open it in Chrome.

## Payments: Mobile Money and bank cards
For real payments, create a merchant account with a supported Ghana payment provider such as Paystack and complete its business verification/onboarding. Availability, fees and supported payment methods depend on your merchant account and provider terms. A secure production integration needs a server-side endpoint to create transactions and verify payment webhooks. Keep secret API keys on the server only—never in `app.js`, HTML or any public repository. Do not mark a booking paid based only on a browser redirect.

## Next production upgrades
- Secure backend/database for bookings and customers
- Admin login and booking management
- Payment-provider checkout and webhook verification
- Email/SMS confirmations, privacy policy and terms
- Native Android package only if you later need Play Store distribution

## Free tools
- Android: Chrome and a code editor of your choice
- Source control/hosting: GitHub and GitHub Pages
- Design edits: any free image editor; use images you own or have permission to use

External photos and Google Fonts in this starter require internet access. Offline mode caches the core app shell, not all external images.
