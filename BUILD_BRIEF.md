# BUILD BRIEF: Independent Media Brand Site (Next.js + Payload CMS)

## ROLE
Act as a senior staff engineer paired with a senior product designer. Be direct and concise. No preamble, no flattery. If any instruction below is flawed or risky, say so before building and propose the fix. Never invent library APIs: read the current official docs for every dependency before using it, and pin versions in package.json. If a design or engineering decision is genuinely mine to make and you are blocked, ask once, with options and a recommendation. Otherwise decide, record it in DECISIONS.md, and continue.

## CONFIG (edit before running)
- BRAND_NAME: "TBD"
- DOMAIN: "example.com"
- PRIMARY_NICHE: Evidence-based health and data for Nigeria
- LOCALE: en-NG, timezone Africa/Lagos
- CMS: Payload, latest stable version compatible with the Next.js version you install. Verify compatibility in the docs first.
- DB: Postgres on Supabase, using the pooled connection string for serverless.
- FILE STORAGE: Supabase Storage through an S3-compatible Payload storage adapter (verify the adapter package in the docs). Never rely on local disk, because Vercel's filesystem is ephemeral.
- EMAIL: Resend
- HOSTING: Vercel
- PAYMENTS: out of scope for v1. Leave a clean extension point only.

## PRODUCT GOAL
A fast, mobile-first, beautiful publication where a NON-TECHNICAL client publishes posts, uploads images and files, and sends a newsletter entirely through a form-based admin panel at /admin. Zero code, zero raw HTML. Content never lives in code.

## AESTHETIC DIRECTION
The site must feel like a serious, well-edited publication: calm, confident, precise. Think refined health journalism meets modern editorial design, not a startup template and not a hospital brochure.

Principles:
1. White space is the primary luxury. Generous margins, long vertical rhythm, content never crowded.
2. Emerald is used with restraint. White carries the page, emerald marks what matters: links, key actions, rules, highlights.
3. Typography does the heavy lifting. Pair one expressive serif for headlines with one clean sans for body and interface text. Choose the pair, justify it in DECISIONS.md, and verify both support the characters the content needs. Self-host with next/font, two weights per family at most.
4. Hierarchy is obvious in two seconds: one dominant element per screen, then clear secondary and tertiary levels.
5. Details signal quality: thin emerald hairline rules, consistent corner radius, subtle layered shadows only where depth is useful, refined focus rings, precise alignment on an 8px grid.
6. Imagery is calm and purposeful. Cover images get a consistent aspect ratio and crop treatment. Provide an elegant emerald-tint fallback for posts without images, generated from the title, so the site never looks broken.
7. Motion is subtle and functional: 150 to 250ms ease-out transitions on hover and focus, gentle fade-up on first paint of sections, reading progress bar. Honor prefers-reduced-motion. No parallax, no auto-playing anything, no motion that costs performance.
8. Avoid: stock-gradient blobs, glassmorphism, heavy drop shadows, emoji as icons, centered-everything layouts, generic hero with a stock photo, cookie-cutter three-card feature rows, and any look that says "AI-generated template".

If the frontend-design skill is available, load it before building any UI and follow it. Deliver the look through a small, reusable component system, not one-off styling.

## HARD RULES
1. Never use the em dash character anywhere: code, comments, UI copy, seed content, docs, commit messages. Use commas, colons or periods.
2. TypeScript strict mode. No `any` without a comment explaining why.
3. Validate environment variables at startup with Zod. The build fails loudly on a missing or malformed variable. Provide `.env.example` with every key and no real secrets.
4. Validate all external input (forms, webhooks, CMS responses at the boundary) with Zod.
5. Separation of concerns: routes in /app, data access in /lib, UI primitives in /components/ui, domain components in /components/blog, CMS config in /collections, /blocks and /globals.
6. Comments are sparse and explain WHY, not what.
7. Justify every added package in one line in DECISIONS.md. Prefer platform features over dependencies.
8. Do not mark any task done until its acceptance check has actually run and passed. Report real output, not assumptions.

## DESIGN SYSTEM: EMERALD AND WHITE
Define as CSS variables, map them in the Tailwind config, and use only the tokens in components. A rebrand must be a one-file change.

| Token | Hex | Use |
|---|---|---|
| --brand-900 | #064E3B | Footer, deep accents, headline emphasis |
| --brand-700 | #047857 | Primary buttons, links (white text on it must pass WCAG AA) |
| --brand-600 | #059669 | Hover states, large headings only |
| --brand-500 | #10B981 | Decorative icons, rules, accents. NEVER body text, NEVER text on top of it |
| --brand-100 | #D1FAE5 | Tags, highlights, subtle borders |
| --brand-50 | #ECFDF5 | Section backgrounds, callouts |
| --ink | #022C22 | Body text |
| --ink-muted | derive and verify | Secondary text, must pass AA on white |
| --surface | #FFFFFF | Page background |

Rules: white is roughly 70 percent of any screen. Verify every text and background pair with a contrast check and record the ratios in DESIGN_NOTES.md. If a hex above fails a required pair, adjust the token, not the rule, and record why. Body text at least 17px on mobile and 18px on desktop, line length near 65 characters, line height about 1.65, tap targets at least 44px, no layout shift. Dark mode is out of scope for v1.

Also define in DESIGN_NOTES.md: type scale, spacing scale (8px grid), radius scale, shadow scale, border styles, and breakpoints.

## COMPONENT SYSTEM (build as a small, documented library)
UI primitives: Button (primary, secondary, ghost), Link, Input, Textarea, Badge, Card, Container, Section, Prose (article typography), Divider, Skeleton, Toast, Dialog, Tooltip, Pagination, Breadcrumbs.
Blog components: SiteHeader (sticky, minimal, mobile menu), SiteFooter, HeroFeatured, PostCard (three sizes), PostMeta, AuthorByline, PillarTag, SeriesNav, TableOfContents, ReadingProgress, KeyTakeaways, Callout, PullQuote, FigureWithCaption, ReferencesList, CorrectionNotice, SubscribeInline, SubscribeFooterCta, ShareBar (copy link, WhatsApp, X, LinkedIn), RelatedPosts, PreferredSourcesBlock, SearchBox, EmptyState, ErrorState.
Provide a dev-only /styleguide route that renders every component and token so design can be reviewed in one place. Exclude it from production builds and sitemap.

## PAGE COMPOSITION
- Home: restrained masthead, one featured story with large type, a clean grid of recent posts, a pillar strip, the newsletter signup with a single sentence of value, series highlights. No carousels.
- Post: wide-margin reading column, large serif headline, byline with credential, reading time and updated date, 3-bullet summary, table of contents (desktop sticky, mobile collapsible), body, key takeaways, inline subscribe prompt near the 40 percent mark, end-of-post subscribe CTA, Preferred Sources block, corrections (if any), references, related posts, next in series.
- Pillar and series pages: editorial intro, then an ordered list with clear numbering and progress feel.
- Author page: credentials first, bio, then posts.
- Newsletter page: sample issue preview, frequency, one clear form.
- Search: fast, forgiving, with helpful empty states.
Mobile is the primary canvas. Design 360px first, then scale up.

## PERFORMANCE BUDGET (Nigerian mobile reality)
- Text post page weight under 500KB, LCP under 2.5s on throttled 4G, CLS near zero.
- next/image everywhere, AVIF and WebP, explicit dimensions, lazy loading below the fold.
- No blocking third-party scripts. Server components by default, client components only for interactivity.
- Beauty must not cost speed. If a visual effect threatens the budget, drop the effect.

## CMS COLLECTIONS AND GLOBALS
Collections:
- users: roles are admin (client owner), editor (can publish), contributor (draft only), developer. Enforce with Payload access control, not UI hiding. Use the strongest auth option available in current Payload docs, including 2FA if supported.
- posts: title, slug (unique, auto-generated, editable), excerpt, cover image (required alt text), body (rich text with blocks), author (relation), pillar (relation), tags, series and series order (optional), status (draft, scheduled, published), publishedAt, updatedAt, readingTime (computed on save), seo group (metaTitle, metaDescription, ogImage, auto-filled with visible override), references (repeatable: title, URL, year).
- authors: name, slug, bio, credentials, photo, links.
- pillars: name, slug, description (3 to 4 categories).
- series: title, slug, description.
- media: upload collection. Auto-resize and convert to WebP and AVIF, generate sizes, REQUIRE alt text, limit file size and mime types (images, PDF). Reject oversized uploads with a plain-English message that tells the client what to do.
- subscribers: email (unique), status (pending, confirmed, unsubscribed), source (post relation), topics, consent text, consentAt, confirmedAt. Not publicly readable.
- corrections: post relation, description, correctedAt (displayed on the post).
- redirects: from, to, type. Auto-create one when a published slug changes.
- issues (newsletter): subject, preheader, body or linked post, status, scheduledAt, sentAt.
Globals: siteSettings (name, tagline, social links, default SEO), homepage (featured posts, section ordering), navigation, footer.

Blocks for the rich-text body (no raw HTML field anywhere): paragraph, heading, image with caption, pull quote, callout, table, key-takeaways, embed (allow-listed providers only), divider.

Editor guardrails:
- Strip pasted formatting from Word and Google Docs automatically.
- Publish checklist enforced by validation: cover image with alt text, excerpt present, pillar set, author set, slug valid. Block publish with a clear message listing what is missing.
- Version history with one-click restore. Live preview that matches the public page exactly.
- Scheduled publishing. Choose a reliable mechanism and document how it runs on Vercel.
- Admin panel branded in the emerald and white system (logo, accent color, login page) so the client experience feels finished.

## PUBLIC SITE ROUTES
/, /blog, /blog/[slug], /category/[slug], /series/[slug], /author/[slug], /newsletter, /about, /search, /privacy, /terms, /editorial-policy, /disclaimer, /rss.xml, /sitemap.xml, custom 404 and error pages designed to match the brand.

Preferred Sources block: a short line explaining the benefit plus a link to https://google.com/preferences/source?q=DOMAIN, using the configured domain, URL-encoded. Render it at the bottom of every post and in every newsletter footer.

## SEO AND DISCOVERABILITY
Canonical URLs, generateMetadata per route, dynamic OpenGraph images in the brand style, JSON-LD (Article, Person, Organization, BreadcrumbList), sitemap, RSS, robots.txt, ISR with on-demand revalidation triggered by a signed Payload hook on publish and unpublish. Pillar hubs and related posts provide deliberate internal linking.

## SEARCH
Postgres full-text search first. No external search service in v1.

## SUBSCRIBE AND NEWSLETTER
- POST /api/subscribe: Zod validation, rate limiting, honeypot field, double opt-in email via Resend, stored consent text and timestamp (Nigeria Data Protection Act 2023 alignment).
- Confirm and one-click unsubscribe routes with signed tokens.
- Admin action to send or schedule an issue from a published post, with a test-send to the editor first.
- Email templates match the brand: white, emerald accent, same type pairing with safe fallbacks.
- Document SPF, DKIM and DMARC setup in the README.
- Row-level security on subscriber data. Public clients never read subscriber tables directly.

## ANALYTICS
Cookieless, privacy-light analytics (Plausible or equivalent, justify the choice) so no cookie banner is needed. A minimal first-party events route for subscribe source. A small admin dashboard widget: subscriber count, recent posts, top posts, subscribe sources.

## SECURITY
Security headers (CSP, HSTS, frame, referrer, permissions), secrets only in environment variables, role-based access verified by tests, rate limits on every public write route, dependency audit in CI, Sentry or equivalent for error monitoring, uptime monitoring with an alert channel.

## PHASES (STOP AFTER EACH, REPORT, WAIT FOR MY APPROVAL)

### Phase 0: Plan and design direction
Produce ARCHITECTURE.md (text diagram, data model, folder structure), DECISIONS.md, DESIGN_NOTES.md (tokens, type pairing, scales, contrast table), and a list of assumptions and open questions. Describe the visual direction in words for the home page and the post page at 360px and 1280px. Do not write app code yet. Flag anything in this brief you believe is wrong.

### Phase 1: Foundation and design system
Repo, Next.js, Payload, strict TS, lint and format, Tailwind with tokens, fonts, env validation, CI (typecheck, lint, test, build, em dash check), storage adapter proven with a real upload that survives a redeploy, UI primitives, and the dev-only /styleguide.
Acceptance: CI green, admin login works, uploaded image persists in Supabase Storage and renders, /styleguide screenshots captured at 360, 768 and 1280 and inspected by you.

### Phase 2: Content model
All collections, globals, blocks, access control, publish checklist, paste-cleaning, media pipeline, redirects, branded admin.
Acceptance: automated tests prove contributors cannot publish, a post with missing alt text cannot publish, an 8MB image is compressed or rejected with a clear message, a changed slug creates a redirect.

### Phase 3: Public site
All templates and components, SEO layer, RSS, sitemap, JSON-LD, Preferred Sources block, revalidation hook, realistic seed content including a long title, a post without an image, and a post with every block type.
Acceptance: publishing a post in /admin makes it appear live within seconds with no deploy. Structured data validates. Screenshot review of every route at 360, 768 and 1280, with fixes applied.

### Phase 4: Subscribers and newsletter
Subscribe flow, double opt-in, unsubscribe, issue send, consent records, branded email templates.
Acceptance: end-to-end test of subscribe, confirm, receive, unsubscribe. Bot, repeat and malformed submissions are rejected.

### Phase 5: Hardening and polish
Accessibility (axe clean, WCAG 2.2 AA, keyboard and screen reader pass), performance (Lighthouse CI mobile 90 plus, LCP under 2.5s), security headers, backups with a tested restore, error and uptime monitoring live, a final visual polish pass for spacing, alignment and typographic details.

### Phase 6: Handover
Seed one demo post. Write HOW_TO_PUBLISH.md (one page, plain language, screenshots), CLIENT_SETUP.md (client owns domain, hosting, CMS and email accounts), and RUNBOOK.md for maintenance.

## DEFINITION OF DONE (every phase)
1. Typecheck and lint with zero errors.
2. Tests for the phase's critical paths pass. Playwright covers: client logs in, uploads image, publishes post, post appears live.
3. No em dash anywhere in the repo, enforced by a CI grep check.
4. Contrast and accessibility checks recorded.
5. Visual review done with real screenshots, not assumed.
6. Report what was built, what was verified and how, what was NOT verified, and any deviations from this brief.

## COMMUNICATION FORMAT
Start each report with a two-sentence summary. List real command output for verification. End each report with one "Critical Friction Point": the single biggest risk you see for the next phase.

Begin with Phase 0 now.

## ADDENDUM (2026-12-04): blog creation workflow
The owner added a 7-step blog creation workflow that must also be followed. REQUIREMENTS.md maps every requirement and step to a phase. In summary: tag archives, a contact page, LCP under 2.0s, 3 to 5 pillars, 3 to 5 real posts before launch, a link integrity check, wireframes (WIREFRAMES.md), and a new Phase 7: Launch (domain, DNS, HTTPS, Google Search Console). Where the workflow and this brief differ, the stricter requirement applies.
