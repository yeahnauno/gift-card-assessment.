GIFT CARD SECURITY ASSESSMENT — ANDROID INSTALL GUIDE

WHAT THIS APP DOES
- Mobile-friendly assessment workspace.
- Checklist for defensive review workstreams.
- Local notes and findings register.
- Exports a plain-text report and JSON backup.
- Caches its app shell for offline use after first successful load.

IMPORTANT LIMITATIONS
- This is a documentation and assessment-tracking tool. It does not scan, probe, authenticate to, or send requests to any gift-card service.
- It does not verify that you have permission. Use only systems and synthetic test records explicitly covered by written approval.
- Data is stored in browser local storage. It is not encrypted or cloud-synchronised. Do not store passwords, API keys, tokens, full card numbers, PINs, payment information or customer personal data.

INSTALL ON A SAMSUNG GALAXY Z FLIP
1. Upload/extract this folder to a web host that serves HTTPS. PWA installation and offline caching require HTTPS (localhost is the development exception).
2. Open the HTTPS address in Samsung Internet or Chrome.
3. In Chrome, open the three-dot menu and choose "Install app" or "Add to Home screen". In Samsung Internet, use Menu > Add page to > Home screen (wording may vary).
4. Launch it from the home screen. Open it once while online so the app shell can be cached.
5. Keep the exported JSON backup somewhere secure. Clearing browser site data can erase the local assessment.

LOCAL PREVIEW
You can open index.html directly for a basic preview, but installability and service-worker offline caching will not work from a file:// address.
