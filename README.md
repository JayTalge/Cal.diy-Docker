# Cal.diy-Docker

Docker image for [calcom/cal.diy](https://github.com/calcom/cal.diy) (community fork of Cal.com), built with the upstream Dockerfile. This repo contains only the build workflow and optional patches in `patches/`. The upstream code is not forked.

| Image | Tags |
|---|---|
| `ghcr.io/jaytalge/cal.diy` | web app, `main-<upstream sha7>`, `latest` |
| `ghcr.io/jaytalge/cal.diy-api` | API v2 (NestJS, `apps/api/v2`), same tags |
| `ghcr.io/jaytalge/cal.diy-designraketen` | web app + `patches/designraketen/*.patch`, same tags |

## Build

- cal.diy has no regular release tags any more (last tag v6.2.0, 2026-03). Fixes land on `main`, so this repo builds **main HEAD**.
- Every day at 02:17 UTC the workflow resolves upstream `main`. It builds only if `main-<sha7>` is not in GHCR yet.
- Upstream still builds on `node:20` (EOL, no fix for CVE-2026-111497). After the patches, the workflow raises `node:20` base images in `Dockerfile` and `apps/api/v2/Dockerfile` to `node:22`. The step does nothing once upstream has moved on, so it can stay.
- `patches/*.patch` are applied with `git apply` before the build. The `designraketen` variant additionally applies `patches/designraketen/*.patch` (customer-specific behaviour, e.g. all-day CalDAV events always block, even when marked free). A push to `patches/` or the workflow rebuilds the current upstream commit (same tag is overwritten).
- Before pushing, the image starts against a throwaway Postgres (migrations + app-store seed) and `/auth/login` (following redirects) has to end in a 200.
- Manual build: Actions → "Build image from upstream main" → Run workflow (optional commit/branch/tag, "force").

Baked-in build args (generic, not site-specific): `NEXT_PUBLIC_LICENSE_CONSENT=agree`, `CALCOM_TELEMETRY_DISABLED=1`, `ORGANIZATIONS_ENABLED=false`, `NEXT_PUBLIC_API_V2_URL=http://calcom-api:5555/v2`.

`NEXT_PUBLIC_API_V2_URL` is a Next.js rewrite target, not a public URL: the web app proxies `/api/v2/*` to it. Run the API image as container/alias `calcom-api` on port 5555 in the same network (env: `API_PORT=5555`, `API_URL`, `WEB_APP_URL`, `DATABASE_READ_URL`, `DATABASE_WRITE_URL`, `REDIS_URL`, `NEXTAUTH_SECRET`, `STRIPE_API_KEY`/`STRIPE_WEBHOOK_SECRET` may be empty). Without the API container only `/api/v2/*` fails, the rest of the app works.

## Usage

```yaml
services:
  calcom:
    image: ghcr.io/jaytalge/cal.diy:latest
    restart: unless-stopped
    env_file: .env   # NEXT_PUBLIC_WEBAPP_URL, NEXTAUTH_URL, DATABASE_*, NEXTAUTH_SECRET, CALENDSO_ENCRYPTION_KEY, EMAIL_*
    ports:
      - 3000:3000
    depends_on: [db]
  db:
    image: postgres:16-alpine
    environment: { POSTGRES_USER: calcom, POSTGRES_PASSWORD: change-me, POSTGRES_DB: calcom }
    volumes: [db:/var/lib/postgresql/data]
volumes:
  db:
```

## Patches

### 0001-generic-oidc-login

Adds a generic OpenID Connect login (cal.diy itself only has Google and Azure AD). Off unless configured:

| Env | Meaning |
|---|---|
| `OIDC_LOGIN_ENABLED=true` | enables the provider |
| `OIDC_ISSUER` | issuer URL, e.g. `https://auth.example.com/application/o/cal/` (Authentik) |
| `OIDC_CLIENT_ID`, `OIDC_CLIENT_SECRET` | confidential client |
| `OIDC_NAME` | button label on the login page (default `SSO`) |
| `OIDC_SCOPES` | default `openid email profile` |
| `OIDC_TRUST_EMAIL=true` | treat the IdP e-mail as verified even without `email_verified` (only if users cannot change their e-mail in the IdP) |
| `OIDC_ADMIN_GROUPS` | comma-separated group names (claim `groups`); members become cal `ADMIN`, everyone else `USER`, applied on every OIDC login. Empty = roles are not touched. Local password accounts are never changed |
| `OIDC_DEFAULT_TIMEZONE`, `OIDC_DEFAULT_LOCALE`, `OIDC_DEFAULT_WEEK_START`, `OIDC_DEFAULT_TIME_FORMAT` | settings for users created by an OIDC login, e.g. `Europe/Berlin`, `de`, `Monday`, `24` |
| `OIDC_SKIP_TOTP=true` | OIDC logins skip cal.diy's own TOTP step (patch 0008), for IdPs that already enforce MFA. Password logins of the same users still ask for the TOTP code. Default: off |

The patch also adds the `OIDC_*` variables to `globalEnv` in `turbo.json`: the container starts the app via `turbo run start`, which only passes declared variables to the Next server.

Redirect URI: `<NEXT_PUBLIC_WEBAPP_URL>/api/auth/callback/oidc`. In Authentik the provider needs grant type `authorization_code`. On every OIDC login the `picture` claim is copied into the cal.diy avatar (only https URLs on the issuer host, max 5 MB, resized like Google/Microsoft photos). With Authentik, add a scope mapping for `profile` that returns `picture`.

Users are stored with identity provider `SAML` (no DB migration). A first SSO login creates the user; an existing password user with the same verified e-mail is switched to SSO.

### 0002-jitsi-short-token

Adds the placeholder `{token}` to the Jitsi app's room name pattern (`jitsiPathPattern`): 10 random characters from `a-z2-9` without look-alikes (no `0 o 1 l`), e.g. `t95qi2jjpm`. Set it in Settings → Admin → Apps → Jitsi together with `jitsiHost` (e.g. `https://meet.example.com`). The default stays `{uuid}`.

### 0003-seed-keep-disabled-apps

Every container start runs the app-store seed (`scripts/seed-app-store.ts`). Upstream it recomputes `enabled` for every app from its keys, so apps an admin disabled in Settings → Admin → Apps come back after each restart or update. With the patch an app that is disabled in the DB stays disabled; the seed can still disable apps with missing keys, it never re-enables one.

### 0004-jitsi-app-name

Optional env `JITSI_APP_NAME` (e.g. `Video Meeting`): on start `scripts/start.sh` replaces the display name `Jitsi Video` in the built app (app store, location picker, booking page, e-mails, calendar events). The app slug, location type `integrations:jitsi` and existing bookings are unchanged. Unset = upstream name.

### 0005-runtime-branding

Optional env for the defaults that upstream bakes in at build time (`NEXT_PUBLIC_*`, so plain runtime env has no effect). On start `scripts/replace-branding.sh` replaces them literally in `apps/web/.next` and `apps/web/public` (text files only):

| Env | Replaces | Shows up in |
|---|---|---|
| `BRAND_APP_NAME` | `Cal.diy` | page titles, terms sentence on the booking form, e-mail texts, UI |
| `BRAND_COMPANY_NAME` | `Cal.com, Inc.` | e-mail footers, legal texts |
| `BRAND_SUPPORT_EMAIL` | `help@cal.com` | support links |
| `BRAND_TERMS_URL` | `https://cal.com/terms` | "terms" link (booking form, signup) |
| `BRAND_PRIVACY_URL` | `https://cal.com/privacy` | "privacy" link |

Unset = upstream value. Values must not contain `"` (they end up inside JS strings). The sender name of organizer e-mails is the runtime env `EMAIL_FROM_NAME`; attendee e-mails use the organizer's name. The e-mail logo is the static file `apps/web/public/emails/logo.png` (shown at 89×19 px), replace it with a bind mount, e.g. a 356×76 PNG.

### 0006-caldav-recurring-from-dtstart

Fixes recurring CalDAV events (e.g. SOGo, which ignores `expand` and returns the series master) in the busy-time check. Upstream starts the recurrence iterator at the query start day with the event's time; ical.js takes that as the series DTSTART, so:

- every series gets an extra occurrence on the first day of the queried range. The booking check queries the booking day itself, so a slot shown as free fails with "No available users found" when the phantom occurrence (plus buffers) overlaps it;
- weekly series without `BYDAY` move to the weekday the query starts on, so the real occurrences don't block anything;
- `COUNT` restarts at the query day, so ended series keep blocking time.

The patch iterates from the event's own DTSTART and skips occurrences before the range without counting them against the 365-iteration limit.

### 0007-default-phone-country

Phone fields (booking form, SMS/phone locations) preselect the country from the Vercel geo header `x-vercel-ip-country`. Self-hosted that header is missing and the fields always start with `+1`. Optional env `DEFAULT_PHONE_COUNTRY` (ISO 3166 code, e.g. `DE`) is used when the header is absent. A full international number typed by the visitor still selects its own country. Unset = upstream behaviour. The patch adds the variable to `globalEnv` in `turbo.json`.

### 0010-calendar-fail-closed

Upstream treats a calendar it could not read as "no busy times": the CalDAV service drops failed fetches (`Promise.allSettled`) and tsdav turns an HTTP 500 into an empty pseudo object, so every slot looks free and double bookings go through silently (seen with a Baikal calendar whose expand REPORT answered 500).

With the patch an unreadable calendar fails the whole busy-time check instead:

- `CalendarService.fetchObjectsWithOptionalExpand` throws when a CalDAV request fails (non-2xx on either REPORT, network error). tsdav does not throw on a failed REPORT: it returns a data-less pseudo object whose etag is the string `"undefined"`, which is what the patch checks for. Upstream's `getBusyCalendarTimes` then reports a failure.
- `getBusyTimes` answers with HTTP 503 and the message "Kalender derzeit nicht erreichbar, versuche es später noch einmal." instead of a generic error. Slot loading and booking both fail closed; the booking page shows the message as a banner (German text, hard-coded). `silentlyHandleCalendarFailures` still opts out as before.
- Optional env `CALENDAR_ALERT_URL`: on such a failure cal.diy sends a GET to this URL with `msg=...` (at most once per 30 s, 5 s timeout, errors ignored). Meant for an Uptime Kuma **push** monitor in **upside-down mode** with a URL ending in `?status=up`: a push turns the monitor DOWN (alert), and a quiet interval turns it UP again. The patch adds the variable to `globalEnv` in `turbo.json`.

Applies to every calendar of a user: if one connected calendar is down, no slots are offered until it answers again.

### 0011-caldav-update-recreates-missing

CalDAV `updateEvent` looks the event up by UID and updates what it finds. When nothing is found it does nothing: no error, no new entry, and the booking reference stays empty. That happens when the calendar entry is gone while the booking is still active (deleted by hand in the calendar) or, in older upstream versions, when a booking was cancelled and the visitor then rebooked through the reschedule link in the cancellation mail. Newer upstream refuses to reschedule a cancelled booking (`cancelled_bookings_cannot_be_rescheduled`), so only the first case is left.

With the patch `updateEvent` creates the event (via `createEvent`, same calendar selection as a normal booking) when the UID no longer exists. It keeps the old UID because the booking reference of a reschedule still points at it, so a later cancel deletes the entry again. Side effect: an entry the owner deleted by hand in the calendar comes back the next time its booking is updated.

## Runtime notes

- The public URL is not baked in: `scripts/start.sh` replaces the build URL with `NEXT_PUBLIC_WEBAPP_URL` on every start.
- Every start runs `prisma migrate deploy`, so an automatic update (e.g. Watchtower) migrates the DB. Back up Postgres before major jumps.
- `/auth/*` and `/signup` send `X-Frame-Options: DENY`; booking pages can be embedded in an iframe.
