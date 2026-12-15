STATE SCRIPT — IPHONE-FIRST PWA PROTOTYPE

Included working prototype features:
- Black, white and gold responsive interface
- Home dashboard and five navigation sections
- Local script editor with language selector (JavaScript, Python, HTML, CSS, Lua, C++, Java, C#, PHP)
- Save and reload project drafts using this browser's local storage
- Export the current editor text as a file
- Local-only test wallet; add 500,000,000 virtual credits or reset to zero
- Interface-only game feature toggles
- Local prototype security status panel
- PWA manifest, icon, and service worker for offline caching after first load

IMPORTANT LIMITATIONS
- This is a frontend prototype, not a deployed website or native signed iOS app.
- Saved drafts and test credits remain in the current browser/device storage and are not synced.
- No backend, real authentication, payment processor, subscription validation, owner admin panel, giveaway-code service, or secure role enforcement is included.
- No OneState RP integration, game modification, currency modification, anti-cheat bypass, or overlay is included. The game toggles are interface demonstrations only.
- Do not enter OneState RP credentials.

RUN / INSTALL ON IPHONE
1. Upload the entire folder contents to an HTTPS static web host (keep file names and paths intact).
2. Open the HTTPS site in Safari on iPhone.
3. Tap Share, then Add to Home Screen.
4. Launch State Script from the Home Screen. After first successful load, the service worker can cache the app for offline use.

For production, add a secure backend and authentication, server-side payment webhooks, owner-only server authorization, access expiry/revocation, privacy policy, and appropriate Apple distribution/payment compliance.
