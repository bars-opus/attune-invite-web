# attune-invite-web

Standalone static site for `invite.attune.barsopus.com`. Handles:

1. **Universal/App Links verification** — `.well-known/apple-app-site-association`
   and `.well-known/assetlinks.json` let iOS and Android open
   `https://invite.attune.barsopus.com/i/<code>` directly in the Attune app
   when it's installed.
2. **Fallback page** — `/i/<code>` — shown when the app isn't installed (or
   on desktop): tries `attune://invite?code=<code>` first, then offers the
   App Store / Play Store link.

This is a plain static site — no framework, no build step. It is **not**
part of the Attune Flutter repo; it's a separate project because Vercel
hosts web apps, not Flutter builds.

## Before deploying

- [ ] Fill in the real Android signing cert fingerprint in
      `.well-known/assetlinks.json` (currently a placeholder):
      ```
      keytool -list -v -keystore <your-release-keystore>.jks -alias <your-key-alias>
      ```
      or, if using Play App Signing: Play Console → Setup → App integrity →
      App signing key certificate. Copy the `SHA256:` value.
- [ ] Fill in the real App Store / Play Store URLs in `i/index.html`
      (search for `TODO` — currently placeholders since Attune isn't
      published yet).

## Deploy

1. Push this folder to a **new, empty GitHub repo** (separate from
   `attune`).
2. In Vercel: **Add New → Project → Import** that new repo. No framework
   preset needed — plain static site.
3. **Settings → Domains → Add** → `invite.attune.barsopus.com`.
4. In Wix DNS (barsopus.com): add a CNAME record —
   - Host: `invite.attune`
   - Target: `cname.vercel-dns.com`

## Verify after deploy

```
curl -I https://invite.attune.barsopus.com/.well-known/apple-app-site-association
# Content-Type: application/json, no redirect

curl -I https://invite.attune.barsopus.com/.well-known/assetlinks.json
# same
```

On-device Android verification: `adb shell pm get-app-links com.barsopus.attune`

iOS caches the association file aggressively — reinstalling the app (not
just relaunching) is sometimes needed to see changes take effect after
first fetch.
