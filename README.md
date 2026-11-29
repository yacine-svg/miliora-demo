# MILIORA 2080 — interactive demo

*L’échange qui améliore le commerce.*

An interactive mobile demo of **MILIORA 2080**, built as one self-contained `index.html` file. It runs in any browser (iPhone Safari, Android Chrome, desktop) with no build step and no server.

> **Everything is simulated.** No real payments, SMS, identity checks, bank transactions, GPS, camera or security protections take place. The SMS code for the demo is **1234**.

## Try it

- **Online:** turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch, root folder), then open the published address.
- **Locally:** download `index.html` and open it in a browser.

On a published address, phones can install it from the browser (“Add to Home Screen”).

## What's inside

- **Access:** phone number + SMS code (simulated), PIN, simulated fingerprint, PIN lockout after 5 errors, auto-lock after inactivity, “new device detected”.
- **Buyer:** seller map with the 50 m circle, search ranked by distance, explorer of 18 domains × 4 levels (72 markets), 3-step purchase (scan → buyer confirmation with a 60 s timer → seller confirmation), score out of 50, ranking, winner designation day, prize funds per level.
- **Seller:** quota, purchases to confirm, products with photos (create / edit / delete), single-use QR that renews every 60 s, invoices, renting a place (HT / TVA / TTC), tie-break vote, transparency.
- **Rules:** Lock 1 (1,000 places → countdown starts), Lock 2 (all sellers at quota → normal closure), fallback closure when the countdown expires, 10 % buyer / 10 % seller / 80 % MILIORA split of revenue excluding tax (HT).
- **Admin console:** 72 markets, time simulation, scenarios (partially filled market, ineligible buyers, sellers under quota, fraud attempt), double validation by two administrators, disputes, settings, chained audit log.
- **Security screen:** account, protections planned for production (never shown as active), security report form, user advice.

Data is kept only in the visitor's own browser (`localStorage`). The **Réinitialiser la démo** button starts over.

## Disclaimer

This demo is not a secure application and protects no real data. A production version requires a secure back-end where the server decides everything, KYC, licensed payment integrations (CIB, Edahabia, BaridiMob), an escrow account validated by an authorised institution and Algerian legal counsel, and independent security testing (OWASP MASVS).
