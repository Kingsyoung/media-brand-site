# OPEN_QUESTIONS.md

Phase 0 output: where the brief is wrong or risky, what I assumed, and what I need from you. Each item has a recommendation, so a one-word answer ("agree") is enough.

## 1. Brief items I believe are wrong or risky

| # | Brief says | Problem | Fix (adopted unless you object) |
|---|---|---|---|
| F-1 | brand-600 for hover states | 3.77:1 on white. A link hovering from 700 to 600 fails AA, and white text on a 600 button fails too. | Hover goes darker to brand-900 (9.72:1). brand-600 for large headings only. DESIGN_NOTES 1.2 |
| F-2 | brand-100 for subtle borders | 1.13:1. Input borders need 3:1 (WCAG 1.4.11). brand-500 is 2.54:1, so it cannot be a focus ring or control border either. | New `--line-strong` #6B8A80 (3.77:1) for controls. Focus ring in brand-700. brand-100 for decorative dividers only. |
| F-3 | Row-level security on subscriber data | Payload connects as the owner role and bypasses RLS, so RLS alone protects nothing from the app. The real risk is Supabase's Data API exposing tables to the anon key. | Separate `payload` schema not exposed to the Data API, RLS on with no policies as a backstop, no anon key anywhere, and a test proving the Data API cannot read subscribers. D-04 |
| F-4 | Signed Payload hook for revalidation | Payload and the site are one Next.js app, so there is no network hop to sign. | In-process revalidation from hooks, plus a signed endpoint for manual use. D-08 |
| F-5 | Media "converted to WebP and AVIF" in the CMS | AVIF encoding in a serverless function is slow and memory-heavy, and two formats per size doubles storage. | WebP master and sizes in storage, AVIF and WebP negotiated by next/image. D-07 |
| F-6 | 8MB image upload acceptance test | Vercel rejects server request bodies over 4.5MB (Payload docs), so an 8MB upload through the admin fails before Payload sees it. | `clientUploads: true` on the S3 adapter (direct browser to Supabase upload). Must be proven with a real 8MB file in Phase 2. D-05 |
| F-7 | Table block in the rich text | Payload's table feature is `EXPERIMENTAL_` and may break in minor releases. | A structured Table block edited as a form. D-11 |
| F-8 | Post `status` field (draft, scheduled, published) | Duplicates Payload's own `_status` and schedule jobs, so the two would drift. | Native drafts plus a derived "Scheduled" label. D-10 |
| F-9 | Show `updatedAt` on posts | Changes on every save, so typo fixes show "Updated today", which misleads in health content. | Editor-controlled `contentUpdatedAt`. D-12 |
| F-10 | Scheduled publishing on Vercel | Vercel Hobby crons run once a day, give or take 59 minutes (verified). A post scheduled for 07:00 could go live near midnight. | Vercel Pro with a 5-minute cron, or an external cron on Hobby. See A-1. |
| F-11 | Hosting on Vercel (plan unspecified) | Vercel's Hobby plan is restricted to non-commercial personal use (verified, fair use guidelines). A client publication is commercial. | Vercel Pro in the client's name. See A-1. |
| F-12 | Newsletter via Resend (plan unspecified) | Resend Free has a 100 emails per day limit (verified on the pricing page). One issue to 101 subscribers fails. | Resend Pro before the list passes about 80 people. See A-2. |
| F-13 | Content never lives in code, but /about, /privacy, /terms, /editorial-policy, /disclaimer have no collection | Those pages would end up hard-coded. | A `pages` collection. D-13 |
| F-14 | Two weights per family | The `<em>` style in body copy needs a real italic, otherwise browsers fake one. | Inter 400, 600 and 400 italic. Merriweather 400 and 700, no italic. DESIGN_NOTES 2.2 |
| F-15 | "Tailwind config" | Tailwind 4 configures tokens in CSS (`@theme`), not a JS config file. | Tokens in `tokens.css`, mapped with `@theme`. Same one-file rebrand. D-23 |
| F-16 | Backups with a tested restore | Supabase's Free plan has no daily backups and pauses after a week of inactivity. | Supabase Pro, plus a nightly encrypted `pg_dump` to separate storage so the restore is ours to test. Phase 5. See A-3. |
| F-17 | Font support "for the characters the content needs" | Most editorial serifs lack the Hausa hooked letters (ɓ ɗ ƙ ƴ). Yoruba and Igbo under-dot vowels live in Google's vietnamese subset, which a standard `latin-ext` setup omits. | Merriweather and Inter, both tested, plus the vietnamese subset. DESIGN_NOTES 2 |
| F-18 | Sentry for error monitoring | Its browser SDK is a significant share of a 500KB page budget. | Server and edge capture only in v1. D-19 |

## 2. Decisions I need from you

Resolved 2026-11-11:
- A-1: Vercel Hobby during the build, Pro before launch.
- A-6: a second free Supabase project as the dev and test database.
- A-7: create a private GitHub repo (pending: needs your GitHub login, see the Phase 0 follow-up).
- A-8: no 2FA during the build. Added in Phase 5, before handover.

Changed by the blog creation workflow (2026-12-04):
- A-5 now comes first. The workflow's step 2 says to register the domain before configuring hosting, so the domain and brand name are needed before the Vercel project is set up in Phase 1, not at Phase 4.
- B-1 pillars: 3 to 5 now allowed.
- B-7 (new): who writes the 3 to 5 foundational posts required before launch (D-33)? Recommendation: the client's own authors, with me loading them into the CMS and checking formatting. If you want drafts from me, a qualified person must review every health claim before publishing.
- B-8 (new): which inbox receives contact form messages (`CONTACT_INBOX`)?

Answered 2026-12-05:
- A-5: domain given as "onehealh.blog". Spelling to be confirmed before it goes into CONFIG, env or DNS. Brand name not yet given.
- A-7: GitHub repo is `Kingsyoung/media-brand-site` (private), set as `origin`.
- A-6: one Supabase project shared (ref `nyzqwkadxzvjbyrzxvwn`). Whether it is production or dev, and the second project, are still to be confirmed.
- B-7: Claude drafts the 3 to 5 foundational posts. Every health claim is cited to a primary source (WHO, NCDC, NDHS, peer-reviewed papers), and each post is marked "needs expert review" in the CMS until a qualified reviewer signs off. Nothing is published unreviewed (D-33).
- B-8: contact inbox provided. It lives only in `.env.local` and Vercel env as `CONTACT_INBOX`, never in the repo.

**A-1. Vercel plan. Blocks Phase 2 (scheduling) and launch.**
Recommendation: Vercel Pro in the client's own account (about USD 20 per month per member). It allows commercial use and per-minute crons. Alternative: stay on Hobby during the build and move to Pro before launch, using an external cron for scheduling in the meantime.

**A-2. Email volume and Resend plan. Blocks Phase 4.**
How many subscribers at launch, and how often will issues go out? Recommendation: build on Free, then switch to Pro before the list reaches about 80 people. The sending domain must be on the final DOMAIN (see A-5), because SPF, DKIM and DMARC are tied to it.

**A-3. Supabase plan. Blocks Phase 5 backups.**
Recommendation: Free during the build (separate dev and prod projects), Pro for production (daily backups, no pausing).

**A-4. Analytics vendor. Blocks Phase 5 widget work only.**
Recommendation: Plausible (paid, mature, has a Stats API). Zero-cost alternative: Umami Cloud's free tier. Both are cookieless.

**A-5. BRAND_NAME and DOMAIN. Needed before Phase 3 copy and Phase 4 email.**
CONFIG still has "TBD" and "example.com". Nothing in Phases 1 and 2 depends on them: the domain is an environment variable and the name lives in the `siteSettings` global. They are hard requirements for Phase 4, since Resend verifies a real domain. Do you want a dedicated sending subdomain (for example `mail.<domain>`)? Recommended, because it isolates newsletter reputation from the main domain.

**A-6. Local test database. Blocks Phase 1 CI setup.**
Integration tests need a real Postgres. Docker is not installed on this machine (checked). Options: install Docker Desktop (closest to CI), or create a second free Supabase project as the dev and test database. Recommendation: a dedicated Supabase dev project, which needs nothing installed. Never test against production.

**A-7. GitHub repository. Blocks Phase 1 CI.**
CI and per-phase PRs need a GitHub remote. The GitHub CLI is not installed here (checked), so the simplest path is that you create an empty private repo and give me the URL, and I add it as the remote. Alternatively, install `gh` and authenticate, and I create it. It should eventually transfer to the client (CLIENT_SETUP.md, Phase 6).

**A-8. 2FA plugin. Decide by Phase 2.**
Payload has no built-in 2FA. Recommendation: adopt `payload-totp` after I review its source (D-14), mandatory for admin and developer roles. Alternative: no 2FA in v1, relying on lockout, strong passwords and short sessions.

## 3. Editorial questions (answers can come any time before Phase 3)

- **B-1. Pillars.** What are the 3 or 4 pillars? Placeholder proposal for seed content: Disease and Prevention, Maternal and Child Health, Health Systems and Policy, Data Explained.
- **B-2. Newsletter cadence and name.** Weekly is assumed ("The weekly briefing" is placeholder copy).
- **B-3. Embed providers.** Proposed allow-list: YouTube, Datawrapper, Flourish, Our World in Data. Add or remove?
- **B-4. Medical review.** Will posts have a named clinical reviewer? If yes, the "Medically reviewed by" line is shown. If not, the field stays unused.
- **B-5. Legal copy.** Who writes the privacy policy, terms and disclaimer? I will provide structured placeholders aligned with the Nigeria Data Protection Act 2023 (lawful basis, consent records, data subject rights, retention, contact). They need review by someone qualified in Nigerian law before launch. Also worth asking that adviser: whether the client must register with the Nigeria Data Protection Commission, which depends on how many data subjects they process.
- **B-6. Logo.** Is there one? If not, a typographic wordmark in Merriweather 700 is used everywhere, including the admin login, until one exists.

## 4. Assumptions (correct me if any are wrong)

1. One publication, one language (English) for v1. Yoruba, Igbo and Hausa appear as names and terms inside English text. A full multilingual site is out of scope.
2. Dates display in Africa/Lagos (WAT, UTC+1, no daylight saving), formatted en-NG ("3 Nov 2026"). Stored in UTC.
3. Readers are mostly on Android over 3G or 4G with intermittent connectivity, so text must render before any image.
4. The client publishes a few posts per week, not dozens per day. ISR with tag revalidation is sized for that.
5. The subscriber list stays under 50,000 in year one, which Postgres plus Resend handle without a dedicated email platform.
6. The client owns all accounts (domain, Vercel, Supabase, Resend, analytics). I work in them as a collaborator. You create the accounts and credentials yourself, as you said you would.
7. Only published media is public. There are no private or member-only files in v1.
8. No comments, no user accounts for readers, no paywall in v1.
9. "Health and data" means charts arrive as images or allow-listed embeds (Datawrapper or Flourish). No in-house charting library in v1.
10. Payload 3.93 and Next 16.4 stay pinned through the build. Upgrades happen deliberately between phases, not mid-phase.
