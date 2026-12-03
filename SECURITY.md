# Security Policy

This repository holds the public website for Complete Home Today LLC (completehomellc.com): static HTML pages served by GitHub Pages. There is no server code or database here.

## Reporting a problem

If you find a security or privacy issue on the site — for example a way to misuse the quote, review or hiring forms, or personal information that shouldn't be public — please email **darrell@completehomellc.com** with "Security" in the subject line. Please don't open a public GitHub issue for it.

Include the page, what you found and how to reproduce it. We aim to reply within 3 business days.

## What the site does to protect visitors

- **Content Security Policy** on every page limits which outside services can run scripts or receive data. The legal pages (privacy policy, terms, do-not-call policy, notice of cancellation) run no scripts at all.
- **Clickjacking guard**: the homepage hides itself if another site loads it inside a frame.
- **Form spam protection**: each form has a hidden honeypot field, rejects submissions sent faster than a person could type, and locks while sending.
- **Input cleaning**: emails, phone numbers, ZIP codes and states are format-checked; line breaks and control characters are stripped from one-line fields, and values that start like a spreadsheet formula are neutralized, so exported leads can't run code in Excel or Google Sheets.
- **Photo uploads** on the review form are limited to JPEG, PNG, WebP and HEIC images up to 5 MB, and are re-encoded in the browser before upload, which strips location and camera data. If a phone can't re-encode the photo, it is left off rather than sent with its location inside.
- **TrustedForm** (consent certificates) loads only after a visitor starts filling in a form, not for everyone who reads the page.
- **Analytics** (Google Tag Manager and Google Analytics 4) load only once real IDs are set, and default to "denied" consent until the visitor chooses in the cookie banner.

## Post-quantum cryptography (NIST PQC)

The site does no encryption of its own; all of it happens in the HTTPS connection, so post-quantum protection comes from the hosts that serve each request.

- **Pages on GitHub Pages** are served through Fastly, which supports the hybrid key exchange X25519MLKEM768 (ML-KEM-768, NIST FIPS 203, combined with X25519) on TLS 1.3. Current Chrome, Edge, Firefox and Safari (iOS/macOS 26 and later) negotiate it automatically, which protects visits against "harvest now, decrypt later" attacks.
- **The completehomellc.com address** must be served directly by GitHub Pages (custom domain set in the repository's Pages settings, DNS pointed at GitHub, "Enforce HTTPS" on) for that protection to cover the address visitors type. A registrar's forwarding or masking service sits in front of the site with its own TLS and may not offer post-quantum key exchange.
- **Every outside service the pages contact uses HTTPS only**, and `upgrade-insecure-requests` in each page's Content Security Policy blocks plain-HTTP loads. Post-quantum key exchange on those connections (Web3Forms, TrustedForm, Google Fonts, Google Analytics) depends on each provider.
- **Certificates** are still signed with classical algorithms. Post-quantum signatures (ML-DSA, NIST FIPS 204) are not yet issued for public website certificates; the hybrid key exchange above is what protects the content of a connection today.
- **Checking it**: in Chrome, open DevTools → Security for the page; the connection should list `X25519MLKEM768` as the key exchange.

## Notes for maintainers

- The Web3Forms access key in `index.html` is a public form key by design: it can only submit forms to the inbox, not read submissions. Keep it restricted to `completehomellc.com` in the Web3Forms dashboard.
- Never commit passwords, API secrets, private keys or customer data to this repository: it is public, and anything pushed stays in its history.
