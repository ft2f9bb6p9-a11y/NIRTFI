# NIRTFI iPhone Web App (PWA)

This is an offline-first static web app starter. It stores borrower, loan, and payment records in IndexedDB in the current browser on the current device.

## Important limitations
- Cloud sync is NOT implemented. GitHub Pages only hosts static files; it is not a secure database or server.
- No login, server-side authorization, encryption layer, multi-user access, audit trail, or automated backup is configured.
- Do not enter real borrower personal/financial data until a secure backend with authentication, row-level access controls, encrypted transport, backups, and a privacy review is implemented.
- Browser data may be lost if Safari website data is cleared or the device is lost. Use Export backup and store the file securely.
- Loan calculation currently uses flat monthly interest: principal × 1.2% × number of months; 6% service fee deducted from proceeds; total repayment = principal + interest. Payment count is estimated as 2 per month. A final installment may need adjustment for calendar dates and rounding.

## Publish with GitHub Pages
1. Create a GitHub repository named `nirtfi-pwa`.
2. Upload all files in this folder to the repository root (including `.nojekyll` if present).
3. In repository Settings → Pages, choose `Deploy from a branch`, branch `main`, folder `/(root)`, then Save.
4. Wait for deployment and open the Pages URL shown in Settings → Pages.
5. Confirm the URL starts with `https://`.

## Install on iPhone
1. Open the published HTTPS URL in Safari (not an in-app browser).
2. Tap Share → Add to Home Screen.
3. Name it NIRTFI and tap Add. Launch it from the Home Screen.
4. Open once while online so the service worker caches the app. Then test offline.

## Files
- `index.html`: app interface and local data logic
- `manifest.webmanifest`: install metadata
- `sw.js`: offline cache
- `icon-192.png`, `icon-512.png`: app icons
