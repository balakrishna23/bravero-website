# Incident: bravero.ai website and email outage (6–30 Nov 2026)

**Status:** resolved on 30 Nov 2026
**Affected:** email to @bravero.ai addresses, the bravero.ai website, the website contact form

## Summary

On 6 Nov 2026, Hostinger disabled the hosting set-up for bravero.ai. As part of that, it reset the domain's DNS to its own default records. That removed the Google Workspace email records. Mail to @bravero.ai went to Hostinger instead, where there are no mailboxes, and the old website stopped resolving.

The new Next.js site was put on Hostinger on 30 Nov. It had two more problems: no SSL certificate, so `https://bravero.ai` failed, and a contact form that failed with `Missing required environment variable: GOOGLE_CLIENT_ID`.

All three problems were fixed on 30 Nov.

## Impact

| What | From | To (UTC) | Effect |
|---|---|---|---|
| Email to @bravero.ai | 6 Nov, 05:18 | 30 Nov, ~07:50 | Incoming mail was not delivered. Senders most likely got bounce messages. That mail cannot be recovered. |
| Website | 6 Nov | 30 Nov, ~07:55 | Old site unreachable. New site reachable over `http://` only until SSL was installed. |
| Contact form | 30 Nov (new site) | 30 Nov, 08:07 | Every submission failed with an error; nothing was sent or stored. |

Anyone who emailed an @bravero.ai address during this period may need to resend.

## Timeline (UTC)

- **6 Aug 2026:** DNS for bravero.ai is set up in Hostinger with Google Workspace email (MX, SPF, DKIM, DMARC). The website at that time is hosted on ChatGPT Sites through Cloudflare.
- **6 Nov, 05:18:** Hostinger records a "Hosting domain disabled" event. The DNS zone is reset to Hostinger defaults, so MX points to `mx1/mx2.hostinger.in` and the Google records are gone. Email stops arriving.
- **30 Nov, 07:42:** A new Hostinger website is created for bravero.ai and the Next.js app is deployed. No SSL certificate is installed.
- **30 Nov, ~07:50:** The Google Workspace DNS records are restored from Hostinger's DNS snapshot of 6 Nov. An SSL certificate is installed, and HTTP now redirects to HTTPS.
- **30 Nov, ~07:55:** The contact form fails with `Missing required environment variable: GOOGLE_CLIENT_ID`. Restarting the app does not fix it.
- **30 Nov, 08:04:** A rebuild fails: Turbopack (the default build engine in Next.js 16) crashes on Hostinger's build server while processing `app/globals.css`.
- **30 Nov, 08:07:** A rebuild with `next build --webpack` succeeds. A test enquiry is delivered: email sent and calendar event created.

## Root causes

1. **Email depended on DNS records held at the web host.** The domain is registered at GoDaddy, but its nameservers are Hostinger's. When Hostinger reset the zone, the Google Workspace records went with it.
2. **The environment variables were never applied to the running app.** Hostinger stores them and only writes them into the app when it builds it. The app was deployed before the Google credentials were added, and a restart does not apply them.
3. **Next.js 16 builds with Turbopack by default, and Turbopack fails on Hostinger's build servers.** It processes CSS in a separate helper process, which exits immediately there. Webpack does this work inside the main build.
4. **No SSL certificate was installed** when the new site was set up.

## Fixes applied

- Restored the Google Workspace DNS records (see the table below).
- Installed a Let's Encrypt certificate through Hostinger, covering `bravero.ai` and `www.bravero.ai`. It renews automatically, and HTTP redirects to HTTPS.
- Changed `build:hostinger` in `package.json` to `next build --webpack`.
- Rebuilt and redeployed the site so the Google credentials are loaded, then confirmed the contact form sends the email and creates the calendar event.

## DNS records email depends on

If email ever stops arriving, check these first, for example with `nslookup -type=MX bravero.ai`.

| Name | Type | Value |
|---|---|---|
| `@` | MX | `1 smtp.google.com.` |
| `@` | TXT | `v=spf1 include:_spf.google.com ~all` |
| `@` | TXT | `google-site-verification=PE1uKmRlW4CrbibzZekcYipmDK36hgr-RdmQ7Z1Tp7Y` |
| `google._domainkey` | TXT | DKIM key from Google Admin → Apps → Google Workspace → Gmail → Authenticate email |
| `_dmarc` | TXT | `v=DMARC1; p=quarantine; adkim=r; aspf=r; rua=mailto:dmarc_rua@onsecureserver.net;` |

The website records (`@` A/AAAA pointing to the Hostinger server, and `www` CNAME to `bravero.ai`) are managed by Hostinger.

## Deploying to Hostinger

- **Build settings:** Next.js, Node 22, npm, root `.`, output `.next`, build script `build:hostinger`.
- Don't use `npm run build`. It builds for the old ChatGPT Sites/Cloudflare set-up.
- **Environment variables** are set in hPanel → Websites → bravero.ai → Node.js → Environment variables. After changing any of them, **redeploy**; a restart alone does not apply them.
- **Deploy source:** either upload a zip of the repository (`git archive --format=zip -o app.zip HEAD`), or deploy from GitHub. GitHub deploys need the Hostinger GitHub app to have access to this repository; at the time of this incident it did not.

## Follow-ups

- [ ] After any change to the Hostinger hosting plan or website for bravero.ai, check that MX still points to `smtp.google.com`.
- [ ] Optional: give the Hostinger GitHub app access to this repository, so every push to `master` deploys automatically.
- [ ] Optional: add uptime monitoring for `https://bravero.ai` and an alert if MX changes.
