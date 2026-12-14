# NIRTFI iPhone Web App (PWA)

Offline-first loan-management web app starter for iPhone and other browsers. Borrower, loan, and payment records are stored locally in IndexedDB on the current browser/device.

## Loan products and calculation rules

- Salary Loan: 1.2% flat interest per month.
- Midyear Bonus Loan: 2.0% flat interest per month.
- Year-End Bonus Loan: 2.0% flat interest per month.
- Clothing Loan: 2.0% flat interest per month.
- PEI Bonus Loan: 2.0% flat interest per month.
- All products: one-time 6% service fee deducted from approved principal before cash release.
- Total repayment = approved principal + flat interest.
- Net cash released = approved principal - service fee.
- The 15-day installment count is estimated at two payments per month; actual calendar dates and final rounding may require adjustment.

## Important limitations

- Cloud sync is NOT implemented. GitHub Pages hosts static files; it is not a secure database or server.
- No login, server-side authorization, encryption layer, multi-user access, audit trail, or automated backup is configured.
- Do not enter real borrower personal/financial data until a secure backend with authentication, access controls, encrypted transport, backups, and a privacy review is implemented.
- Browser data may be lost if Safari website data is cleared or the device is lost. Export backups and store them securely.

## Publish with GitHub Pages

1. Upload the files in this folder to the repository root.
2. In repository Settings -> Pages, choose Deploy from a branch, branch `main`, folder `/(root)`, then Save.
3. Wait for deployment and open the Pages URL over HTTPS.

## Install on iPhone

1. Open the published HTTPS URL in Safari.
2. Tap Share -> Add to Home Screen.
3. Name it NIRTFI and tap Add. Launch it from the Home Screen.
4. Open it once while online so the service worker caches the app. Then test offline.
