# Relo website

Static landing page for Relo (nurse scheduling & shift handover). No build step.

## Files
- `index.html` — landing page and pilot request form
- `privacy.html`, `terms.html` — legal pages
- `_headers` — security headers (Netlify)
- `netlify.toml` — deploy config (publish the repo root)

## Deploy (Netlify)
1. Push this repo to GitHub.
2. Netlify → Add new site → Import an existing project → pick the repo. No build command; publish directory `.`
3. Pilot form submissions appear under Site → Forms → `pilot`. Add an email alert under Forms → Form notifications.

## Before going live
- Replace `privacy@getrelo.in` in `privacy.html` and `terms.html` with a real mailbox.
- Add legal entity name and governing law to the Terms.
