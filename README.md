# KiViMart Certificate Verification Page

A responsive static GitHub Pages site for the internship certificate record preview for Shivam Gupta.

## Files
- `index.html` — verification page
- `assets/kivimart-logo.webp` — your supplied KiViMart logo, included and used in the header and issuer mark
- White, unfilled page styling; the KiViMart wordmark is shown together as `KiViMart`

## Publish with GitHub Pages
1. Create a GitHub repository (for example, `kivimart-certificate-verification`).
2. Upload `index.html`, the `assets` folder, and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. GitHub will provide a public URL. You can later connect a custom domain you control.

## Before calling this an authentic verification result
This page displays an issuer-confirmed `VERIFIED · VALID` status as requested. It is still a static page: it does not validate a certificate against a secure issuer database or cryptographically validate a signed PDF.

Before treating this as a tamper-resistant verification service:
- Confirm Shivam Gupta's legal name, internship dates, issue date and certificate number against company records.
- Replace the provisional reference ID if your certificate register uses another ID.
- Build a backend-backed verification endpoint and make the QR point to that official URL.
- Make the public page show `VALID`, `REVOKED` or `NOT FOUND` based on the issuer's database.
- Protect issuance and status changes behind authenticated administrator access.
- Do not put secrets, admin keys or database write credentials in this static repository.

The displayed status is an issuer declaration, not an independent cryptographic proof. A copied QR code or edited static page cannot be reliably detected until backend verification and signed-PDF validation are added.

The CIN shown is `U46909UP2025PTC234353`; verify it against the company's current MCA master data before final publication.
