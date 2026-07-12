# SkyHUD Web

Minimal static support site for [SkyHUD](https://skyhud.io) — deployed on [Render](https://render.com) as a Static Site.

SkyHUD V1 is an iPhone application. This website exists only for:

- Supabase email confirmation redirect
- Apple-required Privacy Policy
- Apple-required Terms of Service

This repository is **separate** from the SkyHUD iOS application.

## Pages

| URL | Purpose |
|-----|---------|
| `/` | Support index — links to legal pages |
| `/email-confirmed/` | Post–email-verification success (Supabase redirect target) |
| `/password-reset-confirmed/` | Post–password-reset success |
| `/privacy/` | Privacy policy placeholder |
| `/terms/` | Terms placeholder |
| `/404.html` | Custom not-found page |

## Local preview

From the repository root:

```bash
cd skyhud-web
python3 -m http.server 8080
```

Then open:

- Home: [http://localhost:8080/](http://localhost:8080/)
- Email confirmed: [http://localhost:8080/email-confirmed/](http://localhost:8080/email-confirmed/)
- Password reset confirmed: [http://localhost:8080/password-reset-confirmed/](http://localhost:8080/password-reset-confirmed/)
- Privacy: [http://localhost:8080/privacy/](http://localhost:8080/privacy/)
- Terms: [http://localhost:8080/terms/](http://localhost:8080/terms/)
- 404 test: [http://localhost:8080/does-not-exist](http://localhost:8080/does-not-exist)

> **Note:** Python’s built-in server does not apply `_headers`. Security headers are applied on Render (see below).

Alternative with Node (if installed):

```bash
npx --yes serve -l 8080 .
```

## Render Static Site setup

### Option A — Dashboard (manual)

1. Create a new **Static Site** on Render.
2. Connect the GitHub repository: `Carbyo/skyhud-web`.
3. Configure:
   - **Branch:** `main`
   - **Build command:** *(leave empty)* or `echo "Static site — no build step"`
   - **Publish directory:** `.` (repository root)
4. Deploy.

### Option B — Blueprint (`render.yaml`)

This repo includes a minimal `render.yaml`. After pushing to GitHub, use **New → Blueprint** on Render and select the repository.

Configured values:

| Setting | Value |
|---------|--------|
| Service type | Static Site (`runtime: static`) |
| Branch | `main` |
| Build command | `echo "Static site — no build step"` |
| Publish directory | `.` |

### Security headers

The repo includes `_headers` with recommended values:

- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `X-Frame-Options: DENY`
- `Content-Security-Policy` compatible with this static site (no inline scripts, external CSS only)

If Render does not pick up `_headers` automatically, add the same headers under **Settings → HTTP Headers** in the Render dashboard.

The CSP intentionally does **not** block the `skyhud://auth/login` deep link — that is a user-initiated navigation via an `<a href>`, not a restricted fetch.

## Custom domain — skyhud.io

1. In the Render Static Site, open **Settings → Custom Domains**.
2. Add **`skyhud.io`** (apex) and optionally **`www.skyhud.io`**.
3. Render shows the required DNS records.

### Typical DNS changes (registrar)

**Apex domain (`skyhud.io`):**

| Type | Name | Value |
|------|------|--------|
| `A` | `@` | Render apex IP(s) shown in dashboard |
| or `ALIAS`/`ANAME` | `@` | Render hostname if your registrar supports it |

**WWW subdomain (optional):**

| Type | Name | Value |
|------|------|--------|
| `CNAME` | `www` | Render target hostname (e.g. `skyhud-web.onrender.com`) |

4. Wait for DNS propagation (minutes to 48 hours).
5. Render provisions **HTTPS** automatically via Let’s Encrypt once DNS verifies.

### Verify HTTPS

```bash
curl -I https://skyhud.io/email-confirmed/
```

Expect `HTTP/2 200` (or `301` → `200` if www redirect is configured) and valid TLS.

## Supabase redirect URLs

In Supabase **Authentication → URL Configuration**, configure as needed:

| Page | URL |
|------|-----|
| Email confirmation | `https://skyhud.io/email-confirmed` |
| Password reset | `https://skyhud.io/password-reset-confirmed` |

These pages do not parse tokens, create sessions, or call Supabase. Verification is completed by Supabase before the browser is redirected.

## Mobile deep link

The **Open SkyHUD** button uses:

```
skyhud://auth/login
```

This requires an explicit user tap. The page does not parse URL fragments, store tokens, or call Supabase. If the app is not installed, the page stays visible — no automatic redirect.

## What this site deliberately does **not** do

- No landing page or marketing content
- No Supabase client or API keys
- No reading of access tokens from URL fragments
- No automatic sign-in or session creation
- No cookies or analytics
- No automatic redirect to the mobile app
- No JavaScript (deep links use plain `<a href>`)

## Project structure

```
/
├── index.html
├── 404.html
├── render.yaml
├── _headers
├── README.md
├── email-confirmed/
│   └── index.html
├── password-reset-confirmed/
│   └── index.html
├── privacy/
│   └── index.html
├── terms/
│   └── index.html
└── assets/
    ├── css/site.css
    └── favicon.svg
```

## Credentials

**No Supabase secrets, API keys, or credentials belong in this repository.**

Email verification and password reset are completed by Supabase before the browser is redirected to these static pages.
