# ARCHITECTURE.md

## 1. System diagram

```
                         Readers (mobile first, Nigeria)
                                      |
                                      v
  +------------------------------- Vercel ---------------------------------+
  |  Edge network: static HTML from ISR cache, security headers, WAF       |
  |                                                                        |
  |  One Next.js 16 app (App Router)                                       |
  |  +-------------------------+   +------------------------------------+  |
  |  | (frontend) route group  |   | (payload) route group              |  |
  |  | Server Components, ISR  |   | /admin  Payload admin UI           |  |
  |  | /, /blog/[slug], ...    |   | /api/*  Payload REST (GraphQL off) |  |
  |  | /api/subscribe          |   | /api/payload-jobs/run  job runner  |  |
  |  | /api/events             |   +------------------------------------+  |
  |  +-----------+-------------+               |                           |
  |              |  Payload Local API (in-process, no HTTP)                |
  |              +-----------------------------+                           |
  |                                            |                           |
  |  Vercel Cron (every 5 min) --Bearer CRON_SECRET--> /api/payload-jobs/run
  +--------------------------------------------|---------------------------+
                                               |
        +--------------------------------------+-------------------+
        |                                      |                   |
        v                                      v                   v
  Supabase Postgres                    Supabase Storage        Resend
  transaction pooler :6543 (runtime)   S3 API (writes,         transactional +
  session/direct (migrations only)     presigned client         newsletter email
  schema "payload", not exposed        uploads)                 (batch API, 100/call)
  to the Supabase Data API             public bucket URL
                                       (reads, CDN)

        Sentry (server errors)   Plausible (cookieless pageviews)   Uptime monitor
```

Key properties:
- **One deployable.** Payload 3 runs inside the Next.js app, so the public site reads content through the Payload Local API in-process. There is no separate CMS server and no public content API needed by the site.
- **Content changes never need a deploy.** Pages are statically generated and cached with tags. Payload `afterChange` and `afterDelete` hooks call Next's revalidation functions in-process on publish, unpublish and delete.
- **Uploads bypass Vercel's 4.5MB request limit** using the storage adapter's `clientUploads` (the browser uploads straight to Supabase Storage with a presigned URL).
- **Public files are served by Supabase's CDN**, not proxied through a Vercel function.
- **All timed work runs as Payload jobs** (scheduled publish, scheduled newsletter sends, cleanup), driven by Vercel Cron calling the job runner endpoint.

## 2. Key flows

### 2.1 Publish
1. Editor clicks Publish in /admin.
2. `beforeChange` hooks compute `readingTime` and `searchText`, auto-fill SEO fields if blank, and run the publish checklist. If anything is missing, they throw a `ValidationError` listing every missing item in plain English.
3. Save. Payload writes a new version (history and one-click restore come from Payload versions).
4. `afterChange` hook: if `_status` changed to or from `published`, or the slug changed while published, revalidate tags `post:<id>`, `posts`, `pillar:<id>`, `series:<id>`, `author:<id>`, `sitemap` and `rss`. If the slug changed on a published post, create a 301 redirect from the old path.
5. The next request regenerates the page. Target: live in under 5 seconds, with no deploy.

### 2.2 Scheduled publish
Payload's `versions.drafts.schedulePublish` creates a job. Vercel Cron calls `/api/payload-jobs/run` every 5 minutes with `Authorization: Bearer CRON_SECRET` (the pattern in Payload's jobs docs). The runner publishes the document, which fires the same hooks as 2.1. Worst-case delay is about 5 minutes. **This requires Vercel Pro**: Hobby crons run at most once a day, give or take 59 minutes (verified in Vercel docs). See OPEN_QUESTIONS.md Q-A1.

### 2.3 Subscribe (double opt-in)
1. `POST /api/subscribe` with email, topics, source post id, a honeypot field and a form-render timestamp.
2. Zod validation, honeypot check, minimum fill time check, then rate limit (per IP hash and per email, counters in Postgres).
3. Upsert the subscriber as `pending` with a snapshot of the consent text, `consentAt` and source. A repeat submission from a confirmed address gets the same neutral success message, so the endpoint does not reveal who is subscribed.
4. Send a confirmation email via Resend with an HMAC-signed, expiring token.
5. `GET /newsletter/confirm?token=` verifies the token and sets `confirmed` and `confirmedAt`.
6. Every newsletter carries a one-click unsubscribe link with a signed token, plus `List-Unsubscribe` and `List-Unsubscribe-Post` headers (RFC 8058), which Gmail and Yahoo require from bulk senders.

### 2.4 Newsletter issue send
1. Editor creates an Issue from a published post (or writes a body), clicks "Send test to me", and receives it.
2. "Send now" or "Schedule" queues a `sendIssue` job.
3. The job pages through confirmed subscribers in batches of 100 (the Resend batch API limit) and records an `issueDeliveries` row per subscriber, so a re-run after a timeout skips addresses already sent. Each run stays inside Vercel's function duration limit.

### 2.5 Search
- `searchText` is computed on save from title, excerpt and body (Lexical JSON flattened to plain text), Unicode-normalized (NFD) with combining marks stripped, so "Osun" finds "Ọ̀ṣun". Queries are normalized the same way.
- A migration adds a generated `tsvector` column (title weight A, excerpt B, body C) with a GIN index, and a `pg_trgm` index on title for typo tolerance.
- The query runs `websearch_to_tsquery` first and falls back to trigram similarity on zero hits. It is server-rendered at `/search?q=`, so it works without JS.

## 3. Data model

All collections use Payload access control. "Public read" means anonymous users can read **published** documents only, enforced by an access function that returns a `_status = published` query constraint.

### Roles

| Capability | admin | editor | contributor | developer |
|---|---|---|---|---|
| Create and edit own drafts | yes | yes | yes | yes |
| Edit others' posts | yes | yes | no | yes |
| Publish, unpublish, schedule | yes | yes | **no** | yes |
| Delete posts | yes | yes | no | yes |
| Manage authors, pillars, series, tags | yes | yes | no | yes |
| Send or schedule newsletter | yes | yes | no | yes |
| Read subscriber list | yes | count only | no | yes |
| Export or delete subscribers | yes | no | no | yes |
| Manage users and roles | yes | no | no | yes |
| Edit globals | yes | yes | no | yes |

Contributors are blocked from publishing at the API level, not by hidden buttons: their update access returns a constraint limiting them to their own drafts, and a `beforeChange` hook rejects any contributor write that sets `_status: published` or schedules a publish. Phase 2 tests call the Local API and REST API directly as a contributor.

### Collections

**users** (auth)
- email, name, role (select, required, default contributor; only admin or developer can change it), author (relationship to authors, optional)
- auth: HTTP-only cookies, `maxLoginAttempts: 5`, `lockTime` 10 minutes, `tokenExpiration` 8 hours, `verify: true` for new users, minimum password length of 12 enforced in a hook, TOTP 2FA (DECISIONS D-14)

**posts** (drafts, versions with `maxPerDoc: 50`, `schedulePublish: true`, live preview)
- title (text, required, 120 chars max, soft warning at 90)
- slug (text, unique, indexed, auto-generated from title on first save, editable, validated against `^[a-z0-9]+(?:-[a-z0-9]+)*$`)
- excerpt (textarea, required to publish, 160 to 220 characters guidance)
- summary (array of exactly 3 text items, the "In brief" box)
- coverImage (upload to media; alt text is required on the media document itself)
- body (Lexical rich text with blocks, section 4)
- author (relationship to authors, required to publish)
- reviewedBy (relationship to authors, optional, shown as "Medically reviewed by")
- pillar (relationship to pillars, required to publish)
- tags (relationship to tags, hasMany)
- series (relationship to series, optional), seriesOrder (number, required when series is set)
- publishedAt (date, set on first publish, editable)
- contentUpdatedAt (date, set only when the editor ticks "This is a substantive update". The site shows this as "Updated", not Payload's `updatedAt`. See D-12.)
- readingTime (number of minutes, computed, read-only)
- searchText (hidden, computed)
- references (array: title, url, year, publisher optional)
- seo (group from the SEO plugin: metaTitle, metaDescription, ogImage, with generate buttons and auto-fill on save when empty)
- status display: a read-only UI field showing Draft, Scheduled for a date, or Published, derived from Payload's `_status` and pending schedule jobs (D-10)

**authors**: name, slug, credentials (short text, for example "MBBS, MPH"), role title, bio (Lexical, minimal features), photo (upload), links (array of label and url), sameAs URLs for JSON-LD.

**pillars**: name, slug, description, intro (rich text for the hub page), startHere (up to 3 ordered posts), order. Validation caps the count at 5 (D-32).

**contactMessages** (admin and editor read only): name, email, topic (general, correction, tip, press), message, ipHash, createdAt, handled (checkbox). Deleted after 12 months by a nightly job (D-30).

**series**: title, slug, description, intro, optional cover image.

**tags**: name, slug. A collection rather than free text so "Malaria" and "malaria" cannot both exist. No public tag pages in v1.

**pages**: title, slug, body (Lexical), seo. These back /about, /privacy, /terms, /editorial-policy and /disclaimer, so legal and about copy are editable content, not code (OPEN_QUESTIONS B-5).

**media** (upload, storage adapter)
- alt (text, required, with helper text on what good alt text is), caption, credit
- mimeTypes: `image/jpeg`, `image/png`, `image/webp`, `image/avif`, `application/pdf`
- Size limits: images up to 15MB, PDFs up to 10MB. Oversized files get a plain-English message, for example: "This photo is 22 MB, which is too large. Please upload a photo under 15 MB. Sending the photo to yourself on WhatsApp makes a smaller copy."
- Processing: the original is resized to a 2400px long-edge master (`withoutEnlargement`) stored as WebP quality 80, plus `thumb` (400w), `card` (800w) and `og` (1200 by 630, cropped on the focal point). AVIF and WebP delivery to browsers is negotiated by next/image (D-07).
- Focal point enabled.

**subscribers** (no public access of any kind)
- email (unique, lowercased and trimmed), status (pending, confirmed, unsubscribed), topics (relationship to pillars, hasMany), source (relationship to posts, optional), sourcePath, consentText (snapshot), consentVersion, consentAt, confirmedAt, unsubscribedAt, ipHash (salted SHA-256, abuse handling only)
- Retention: a nightly job deletes pending rows older than 30 days.

**issueDeliveries**: issue, subscriber, sentAt, resendId, status. Makes sending idempotent. Admin only.

**corrections**: post (relationship), description, correctedAt. Shown on the post, newest first.

**redirects**: from the official `@payloadcms/plugin-redirects` (from, to, type 301 or 302), applied by Next middleware from a cached map. Auto-created when a published slug changes.

**issues** (newsletter, drafts): subject, preheader, mode (linked post or custom), post (relationship), body (Lexical), sendStatus (draft, scheduled, sending, sent, failed), scheduledAt, sentAt, recipientCount, testSentTo.

**rateLimits** (internal, hidden from admin navigation): key, windowStart, count.

**events** (internal): type (subscribe_view, subscribe_submit, subscribe_confirm), sourcePath, createdAt. First-party, no personal data.

### Globals
- **siteSettings**: siteName, tagline, logo, defaultSeo (title template, description, ogImage), socialLinks, organization details for JSON-LD, newsletter consent text with a version number.
- **homepage**: featuredPost, secondaryPosts (up to 2), sections (ordered array: recent, pillars, newsletter, series).
- **navigation**: header links, footer columns.
- **footer**: about blurb, legal links, copyright line.

## 4. Rich-text body

Lexical editor with a deliberately small feature set. Anything not enabled cannot survive a paste, which is the first layer of paste cleaning.

- Native nodes: paragraph, heading (H2 and H3 only, since the post title is the H1), bold, italic, link (internal or external, rel set automatically), ordered and unordered lists, horizontal rule (the "divider" block).
- Blocks: ImageWithCaption, PullQuote, Callout (note, warning, key fact), Table (a structured block, D-11), KeyTakeaways, Embed (allow-listed providers, click-to-load facade).
- No HTML block, no code block, no inline styles, no font colors.
- Paste cleaning: a custom Lexical paste handler strips classes, styles, spans, fonts and Word `mso-` markup, keeping only structure the editor supports. Phase 2 tests it against real clipboard HTML captured from Word and Google Docs.

## 5. Folder structure

```
.
+-- .github/workflows/ci.yml        typecheck, lint, em dash check, unit, build, audit, e2e
+-- .githooks/commit-msg            rejects em dashes in commit messages
+-- scripts/
|   +-- check-em-dash.mjs           CI and pre-commit check
|   +-- check-contrast.mjs          recomputes the DESIGN_NOTES contrast table from tokens.css
+-- src/
|   +-- app/
|   |   +-- (frontend)/             public site
|   |   |   +-- layout.tsx          fonts, header, footer
|   |   |   +-- page.tsx            home
|   |   |   +-- blog/page.tsx
|   |   |   +-- blog/[slug]/        post page, opengraph-image.tsx
|   |   |   +-- category/[slug]/
|   |   |   +-- tag/[slug]/             tag archive (D-28)
|   |   |   +-- contact/                contact page and form (D-30)
|   |   |   +-- series/[slug]/
|   |   |   +-- author/[slug]/
|   |   |   +-- newsletter/         page, confirm/, unsubscribe/
|   |   |   +-- search/
|   |   |   +-- [page]/             about and legal pages from the pages collection
|   |   |   +-- styleguide/page.dev.tsx   compiled outside production only (D-16)
|   |   |   +-- not-found.tsx, error.tsx
|   |   +-- (payload)/              generated by Payload: admin and REST routes
|   |   +-- api/
|   |   |   +-- subscribe/route.ts
|   |   |   +-- contact/route.ts
|   |   |   +-- events/route.ts
|   |   |   +-- revalidate/route.ts signed, manual or ops use only
|   |   +-- rss.xml/route.ts
|   |   +-- sitemap.ts, robots.ts
|   +-- collections/                Payload collection configs
|   +-- blocks/                     Lexical block configs
|   +-- globals/
|   +-- access/                     role predicates shared by collections
|   +-- hooks/                      publish checklist, reading time, search text, revalidate, redirects
|   +-- jobs/                       sendIssue, cleanupPending
|   +-- emails/                     confirm, issue and test templates
|   +-- lib/
|   |   +-- env.ts                  Zod env schema, imported first by next.config and payload.config
|   |   +-- data/                   typed, cache-tagged reads: getPost, listPosts, search
|   |   +-- tokens.ts               HMAC sign and verify for newsletter links
|   |   +-- rate-limit.ts
|   |   +-- schemas/                Zod schemas for input and CMS boundary parsing
|   +-- components/
|   |   +-- ui/                     primitives
|   |   +-- blog/                   domain components
|   |   +-- admin/                  admin branding: logo, icon, login view, dashboard widget
|   +-- styles/
|   |   +-- tokens.css              the single rebrand file
|   |   +-- globals.css
|   +-- payload.config.ts
|   +-- payload-types.ts            generated
+-- tests/
|   +-- unit/                       Vitest: hooks, tokens, slug, reading time, paste cleaning
|   +-- int/                        Vitest + Payload Local API on real Postgres: access, checklist, redirects
|   +-- e2e/                        Playwright: login, upload, publish, live, subscribe flow
+-- ARCHITECTURE.md, DECISIONS.md, DESIGN_NOTES.md, OPEN_QUESTIONS.md, BUILD_BRIEF.md, CLAUDE.md
+-- .env.example
+-- vercel.json                     cron schedule
```

## 6. Environment variables (validated by `src/lib/env.ts`)

| Key | Scope | Notes |
|---|---|---|
| `DATABASE_URL` | server | Supabase transaction pooler (port 6543), runtime |
| `DATABASE_URL_MIGRATE` | server, CI | Session pooler or direct connection, migrations only |
| `PAYLOAD_SECRET` | server | 32 bytes or more |
| `S3_ENDPOINT` | server | `https://<ref>.storage.supabase.co/storage/v1/s3` (format from Supabase docs) |
| `S3_REGION` | server | Supabase project region |
| `S3_BUCKET` | server | `media` |
| `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY` | server | Supabase S3 keys, never sent to the client |
| `MEDIA_PUBLIC_BASE_URL` | server | Public object URL base, also feeds next/image `remotePatterns` |
| `NEXT_PUBLIC_SITE_URL` | public | Canonical origin, for example `https://example.com` |
| `RESEND_API_KEY` | server | |
| `EMAIL_FROM` | server | for example `Briefing <briefing@mail.example.com>` |
| `CONTACT_INBOX` | server | Where contact form messages are forwarded |
| `NEWSLETTER_TOKEN_SECRET` | server | HMAC key for confirm and unsubscribe links |
| `REVALIDATE_SECRET` | server | Manual revalidate endpoint |
| `CRON_SECRET` | server | Vercel Cron bearer token |
| `IP_HASH_SALT` | server | |
| `SENTRY_DSN` | server | Optional in development, required in production |
| `NEXT_PUBLIC_PLAUSIBLE_DOMAIN` | public | Optional in development |
| `PLAUSIBLE_API_KEY` | server | Admin dashboard widget |

The schema makes production-only keys required when `VERCEL_ENV=production`, so a missing key fails the production build while local development stays light.
