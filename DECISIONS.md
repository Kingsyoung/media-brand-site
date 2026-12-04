# DECISIONS.md

Each decision states what was chosen, why, and what would change it. "Verified" means checked against the package registry or official docs on 2026-11-11. "Verify in Phase N" means the docs were read but the behavior must be proven with a running system.

## Platform

**D-01. Next.js 16.4.6 with Payload 3.93.0.**
Verified: `npm view @payloadcms/next peerDependencies` gives `next: >=15.2.9 <15.3.0 || >=15.3.9 <15.4.0 || >=15.4.11 <15.5.0 || >=16.3.3 <17.0.0`. Next 16.4.6 is the current latest and is inside the supported range. All `@payloadcms/*` packages are pinned to exactly 3.93.0, since Payload requires matching versions across its packages. Next 16 changed caching and revalidation APIs compared with 15, so Phase 3 reads the Next 16 caching docs before writing any data-fetching code.

**D-02. pnpm as package manager.**
Payload's docs and templates use pnpm, and its strict node_modules layout catches undeclared dependencies. It is installed through Corepack in Phase 1. pnpm is not installed on this machine yet.

**D-03. Postgres connection strategy.**
`@payloadcms/db-postgres` (node-postgres via Drizzle). Runtime uses Supabase's shared pooler in **transaction mode** (port 6543), which Supabase recommends for serverless (verified). Transaction mode does not support prepared statements. node-postgres only prepares statements when a query is given a `name`, so Phase 1 must confirm Drizzle does not send named queries, with a test against the real pooler. Migrations run over the session pooler or a direct connection (`DATABASE_URL_MIGRATE`). Drizzle `push` stays on for local development only. Production schema changes go through committed migrations run in the Vercel build step.

**D-04. Subscriber data protection: isolate from Supabase's Data API instead of relying on RLS.**
The brief asks for row-level security on subscriber data. Payload connects as the database owner role, which bypasses RLS, so RLS cannot protect anything from Payload itself. The real exposure is Supabase's auto-generated Data API (PostgREST), which serves the `public` schema to anyone holding the anon key. The fix:
1. Payload tables live in a dedicated `payload` schema (adapter `schemaName` option), which is not in the Data API's exposed schemas.
2. RLS is enabled on every Payload table with no policies, so access through the `anon` and `authenticated` roles is denied even if the schema is exposed by mistake later.
3. The anon key is never used or shipped. The site has no supabase-js dependency.
4. A Phase 2 test hits the project's Data API with the anon key and asserts a 4xx or empty result for subscribers.

**D-05. Storage: `@payloadcms/storage-s3` pointed at Supabase Storage.**
Verified in Supabase docs: endpoint `https://<project_ref>.storage.supabase.co/storage/v1/s3`, `forcePathStyle: true`, project region, S3 access keys. Verified in Payload docs: Vercel limits server uploads to 4.5MB, and the S3 adapter's `clientUploads` uploads from the browser to the bucket directly. The bucket is public-read, because published media is public anyway. File URLs point at Supabase's public object URL so reads skip Vercel functions. Verify in Phase 1: the exact option names for overriding file URLs (`generateFileURL`, `disablePayloadAccessControl`) and the CORS setup for client uploads. Verify in Phase 2: whether image sizes are still generated when `clientUploads` is on, using a real 8MB file.

**D-06. Fonts: Merriweather (headlines) and Inter (body).** Full reasoning and glyph-coverage test results are in DESIGN_NOTES 2. They are self-hosted through `next/font/google`, which downloads at build time and serves from our own origin, with subsets `latin`, `latin-ext` and `vietnamese`. The vietnamese subset is required for ẹ ọ ị ụ.

**D-07. Image pipeline: one WebP master plus a few sizes in storage, AVIF and WebP negotiation by next/image.**
The brief asks for conversion to both WebP and AVIF in the CMS. Encoding AVIF in sharp is slow and memory-heavy inside a serverless function, and storing every size in two formats doubles storage. Instead, Payload stores a 2400px WebP master plus thumb, card and og sizes, and next/image serves AVIF or WebP per browser (`images.formats: ['image/avif', 'image/webp']`) with a long `minimumCacheTTL`. Risk: Vercel's image optimization is metered per transformation. If usage approaches the plan quota, switch to a custom next/image loader that maps requested widths onto the pre-generated WebP sizes, which costs nothing per request. The loader is a single file, so this is a cheap change later.

**D-08. Revalidation runs in-process, not through a signed webhook.**
The brief asks for a signed Payload hook. Payload and the site are the same Next.js app, so the `afterChange` hook calls the revalidation functions directly and nothing crosses the network that needs signing. A signed `/api/revalidate` endpoint (HMAC with `REVALIDATE_SECRET`) still exists for manual or emergency use.

**D-09. Scheduled publishing: Payload `schedulePublish`, jobs queue, Vercel Cron every 5 minutes.**
Verified in Payload docs: `versions.drafts.schedulePublish: true` creates jobs, and those jobs never run unless something runs the queue. `autoRun` is documented as unsuitable for serverless. Vercel Cron calls `/api/payload-jobs/run` with a `CRON_SECRET` bearer token checked in `jobs.access.run`, which is the documented pattern. Verified in Vercel docs: Hobby crons run at most once a day (give or take 59 minutes), and Pro allows once a minute. Five-minute scheduling therefore needs Vercel Pro. Fallback on Hobby: an external cron service (for example cron-job.org) calling the same endpoint with the same secret.
Resolved 2026-11-11: Hobby during the build. `vercel.json` carries a once-daily cron so the config stays Hobby-valid, and scheduling is tested by calling the runner endpoint directly. Moving to Pro (5-minute cron, commercial use) is a launch prerequisite tracked in RUNBOOK.md.

## Content model

**D-10. Post status uses Payload's native drafts, not a custom status field.**
Payload already stores `_status` (draft or published), versions and schedule jobs. A separate `status` select with draft, scheduled and published would drift out of sync with `_status`. "Scheduled" is shown in the admin as a read-only derived label ("Scheduled for 14 Nov, 07:00 WAT"). The brief's requirement is met with one source of truth.

**D-11. Table is a structured block, not Lexical's table feature.**
Verified in Payload docs: the table feature is `EXPERIMENTAL_TableFeature` and "may be removed or receive breaking changes in the future, even within a stable lexical release". Health data tables are central to this publication, so they get a Table block: caption, source note, a header row, and rows of cells, edited as a form. It renders an accessible `<table>` with `<caption>` and `scope` attributes and tabular figures. This is also easier for a non-technical client than an in-editor grid.

**D-12. "Updated" date is editor-controlled (`contentUpdatedAt`), not Payload's `updatedAt`.**
`updatedAt` changes on every save, including typo fixes and SEO tweaks. In health journalism, an "Updated" date signals that the substance changed, so showing "Updated today" after a comma fix is misleading. Editors tick "This is a substantive update" to set it. JSON-LD `dateModified` uses the same field.

**D-13. Content model additions to the brief.**
- `pages` collection for /about and the legal pages, so the copy is not hard-coded (the brief's "content never lives in code").
- `tags` as a collection so tag spellings stay consistent.
- `reviewedBy` on posts, shown as "Medically reviewed by", because reviewer credentials are a strong trust signal for health content (Google's YMYL quality guidance) and cost one field.
- `summary` (3 items) as its own field, since the post layout requires a 3-bullet summary and it must not be extracted from the body.
- `issueDeliveries`, `rateLimits` and `events` as internal collections supporting idempotent sending, rate limits and first-party subscribe-source analytics.

**D-14. Authentication: Payload local auth, hardened, plus TOTP 2FA via `payload-totp` after a code review.**
Verified in Payload docs: built-in options include HTTP-only cookies, `maxLoginAttempts`, `lockTime`, `tokenExpiration` and `verify`. There is no built-in 2FA. `payload-totp` (3.0.7, published 2026-10-30) is the active community plugin. It sits on the login path, so before adopting it in Phase 2 I will read its source, pin the exact version, and test enrollment, login, lockout and recovery codes. If it fails review, the fallback is the hardened local auth alone, with 2FA left as a documented gap. Proposed policy: mandatory for admin and developer, optional for editor and contributor.
Resolved 2026-11-11: v1 ships without 2FA during the build. 2FA is added in Phase 5 (hardening), before handover, following the review steps above. Until then: lockout, 12-character minimum passwords and 8-hour sessions.

## Features

**D-15. Search: Postgres full-text search, pg_trgm fallback, diacritics folded in the app.**
See ARCHITECTURE 2.5. Diacritics are folded in JavaScript (NFD normalization, then strip combining marks) rather than with Postgres `unaccent`, because Yoruba tone marks are often combining characters and app-side folding is deterministic and testable. `pg_trgm` is a standard Supabase extension.

**D-16. /styleguide is excluded from production builds through `pageExtensions`.**
The page file is `page.dev.tsx`, and `next.config` adds `dev.tsx` to `pageExtensions` only when not building for production, so production builds never compile the route. It is not just hidden at runtime. It is also absent from the sitemap and blocked by robots. Verify in Phase 1 that Next 16 still honors `pageExtensions` this way, with a production build test asserting a 404.

**D-17. Rate limiting: fixed-window counters in Postgres.**
In-memory limits do not work across serverless instances. A Postgres upsert counter keyed by route plus IP hash (and plus email for subscribe) needs no new service and is testable. Vercel WAF rate-limit rules can be added in front later as an outer layer.

**D-18. Analytics: Plausible (recommended, needs client sign-off on cost).**
Plausible is cookieless, so it needs no cookie banner. Its script is under 1KB and async, it does not process personal data, and it has a Stats API that feeds the admin "top posts" widget. Alternatives: Umami Cloud (free tier, also cookieless, has an API) and Vercel Web Analytics (cookieless, but less suited to feeding a custom dashboard). Subscribe-source events are first-party (the `events` collection), so they do not depend on the analytics vendor. See OPEN_QUESTIONS A-4.

**D-19. Error monitoring: Sentry on server and edge runtimes only in v1.**
Sentry's browser SDK adds tens of KB to every page, which works against the 500KB budget on Nigerian mobile connections. Server-side capture covers data fetching, Payload hooks, jobs and API routes. Client errors land in the root error boundary, which reports to a tiny first-party endpoint. Revisit if client-side errors become hard to diagnose.

**D-20. Embeds: allow-listed providers behind click-to-load facades.**
Third-party iframes (YouTube in particular) cost hundreds of KB. Each embed renders a static preview with a play or "Load chart" button, and the iframe only loads on click. The allow-list is validated with Zod by URL host. Proposed list: YouTube (youtube-nocookie.com), Datawrapper, Flourish and Our World in Data. See OPEN_QUESTIONS B-3.

**D-21. GraphQL disabled.** The site uses the Local API, and the admin uses REST. Turning GraphQL off removes an unused public attack surface.

**D-22. Payments extension point.** No payment code in v1. All content reads go through `src/lib/data/`, so a future entitlement check (paywall or membership) can be inserted in one place, and posts can later gain an `access` field without touching templates.

## Tooling

**D-23. Tailwind CSS 4 with tokens declared in CSS.**
Tailwind 4 (4.3.5 current) configures the theme in CSS with `@theme` rather than a `tailwind.config.js`. Tokens live as CSS variables in `src/styles/tokens.css` and are mapped into the theme with `@theme inline`. That meets the brief's intent (tokens mapped into Tailwind, one-file rebrand), but there is no JS "Tailwind config" file. Verify the v4 syntax in the docs in Phase 1.

**D-24. ESLint 9 (flat config) and Prettier.** These match Payload's template. Verify in Phase 1 whether Next 16 still ships a `next lint` command or expects ESLint to be invoked directly.

**D-25. Testing: Vitest (unit and integration) and Playwright (end-to-end).** Integration tests run the Payload Local API against a real Postgres: a service container in GitHub Actions, and a second free Supabase project (dev and test) locally, since Docker is not installed (resolved 2026-11-11). Production is never used for tests. Access control is never tested against mocks.

**D-26. Em dash enforcement without extra packages.** `scripts/check-em-dash.mjs` scans tracked files (excluding the lockfile) for U+2014 and fails with file and line numbers. It runs in CI and in a `pre-commit` hook. A `commit-msg` hook rejects em dashes in commit messages. Hooks live in `.githooks/`, enabled with `git config core.hooksPath .githooks`, so no husky dependency is needed.

**D-27. Zod 4** (4.6.7 current) for env, input and CMS boundary validation.

## Additions from the blog creation workflow (2026-12-04, see REQUIREMENTS.md)

**D-28. Public tag archives at `/tag/[slug]`.** The workflow requires tag filtering, and the brief had no public tag pages. Tags already exist as a collection (D-13), so this adds one route and a chip list on posts. Tag pages with fewer than 3 posts get `noindex` so thin archives do not dilute search quality.

**D-29. Comments deferred from v1.** The workflow lists moderated comments as optional. On a health site, comments need daily moderation for medical misinformation and spam, which a small team rarely sustains, and an unmoderated thread under a health article damages trust. Reader responses go through the contact form (D-30) and are surfaced as corrections when warranted. Revisit after launch if the client commits to a moderator. A `comments` collection with pre-moderation (hidden until approved) would slot in without template changes.

**D-30. Contact page with a form.** The workflow lists Contact as an essential page. `/contact` has a form (name, email, topic: general, correction, tip, press; message). Each submission is stored in a `contactMessages` collection (admin and editor read only, deleted after 12 months) and forwarded by Resend to the client's inbox with `Reply-To` set to the sender. It gets the same protection as subscribe: Zod, honeypot, minimum fill time, Postgres rate limit. Storing a copy means a message is never lost if the email bounces.

**D-31. LCP target tightened to 2.0 seconds.** The workflow says "under 2 seconds" and the brief says LCP under 2.5s. The stricter target wins: LCP under 2.0s on throttled 4G for home and post pages, enforced as a Lighthouse CI assertion in Phase 5. The plan already supports it: static HTML from the CDN, at most five font files, and no blocking scripts.

**D-32. Pillars: 3 to 5.** The workflow says 3 to 5 primary categories, and the brief says 3 to 4. Validation allows up to 5. The layouts in WIREFRAMES.md work with 3, 4 or 5 pillars.

**D-33. 3 to 5 real foundational posts are a launch gate.** The workflow requires them before launch. The brief's single demo post remains for handover training. Real posts are written or approved by the client (health content needs a named, qualified author or reviewer). The Phase 7 launch checklist blocks on them.

**D-34. Link integrity check.** Added to CI from Phase 3: a crawl of the built site that fails on any broken internal link or missing anchor. External reference links are checked weekly by a scheduled job that lists dead links in the admin dashboard instead of failing builds, since third-party sites go down for reasons we do not control. Implementation is chosen in Phase 3, a small script before any new dependency.

## Dependency ledger

Each package that will be added, with its one-line justification. Versions are pinned at install time in Phase 1.

| Package | Justification |
|---|---|
| next | Framework required by the brief |
| react, react-dom | Required by Next |
| payload | CMS required by the brief |
| @payloadcms/next | Mounts Payload's admin and API inside Next |
| @payloadcms/db-postgres | Postgres adapter for Supabase |
| @payloadcms/richtext-lexical | The supported rich-text editor with blocks |
| @payloadcms/storage-s3 | S3-compatible adapter for Supabase Storage |
| @payloadcms/plugin-seo | Meta fields with auto-generate, avoids hand-building the SEO group |
| @payloadcms/plugin-redirects | Official redirects collection |
| sharp | Required by Payload for image resizing |
| graphql | Peer dependency of @payloadcms/next, even with GraphQL disabled |
| zod | Validation required by the brief |
| resend | Official Resend client |
| @react-email/components | Builds email-client-safe table HTML from components, so template markup is not hand-written (Phase 4, re-evaluated then) |
| @sentry/nextjs | Error monitoring required by the brief (server and edge only, D-19) |
| payload-totp | 2FA, adopted only after source review (D-14) |
| tailwindcss, @tailwindcss/postcss | Styling with tokens |
| typescript, @types/* | Strict TypeScript |
| eslint, eslint-config-next, prettier | Lint and format |
| vitest | Unit and integration tests |
| @playwright/test | End-to-end and screenshot capture |
| @axe-core/playwright | Automated accessibility checks in Phase 5 |
| @lhci/cli | Lighthouse CI budget in Phase 5 |
