# REQUIREMENTS.md

The project follows the 7-step blog creation workflow supplied on 2026-12-04, alongside BUILD_BRIEF.md. This file lists each requirement and step from that workflow and where it is met. Where the workflow and the brief differ, the stricter one wins and the choice is recorded in DECISIONS.md.

Status key: **Planned** (designed, built in the named phase), **Done** (verified), **Added** (new to the plan because of this workflow), **Deferred** (deliberately not in v1, with reason).

## 1. Requirements and analysis

### Functional: public reader experience
| Requirement | Where it is met | Status |
|---|---|---|
| Clean reading layout | Post template, 65ch measure, type scale (DESIGN_NOTES 2, 10.3, 10.4) | Planned, Phase 3 |
| Responsive mobile design | 360px-first design, breakpoints (DESIGN_NOTES 7) | Planned, Phases 1 and 3 |
| Category filtering | `/category/[slug]` pillar hubs | Planned, Phase 3 |
| Tag filtering | `/tag/[slug]` archive and tag chips on posts (D-28) | Added, Phase 3 |
| Search bar | `/search`, Postgres full-text search with typo and diacritic tolerance (D-15) | Planned, Phase 3 |
| Related posts | RelatedPosts component, same pillar and shared tags | Planned, Phase 3 |
| Social sharing links | ShareBar: copy link, WhatsApp, X, LinkedIn | Planned, Phase 3 |

### Functional: content management
| Requirement | Where it is met | Status |
|---|---|---|
| Rich-text editor | Payload Lexical editor with blocks (ARCHITECTURE 4) | Planned, Phase 2 |
| Draft, schedule, publish states | Payload drafts and `schedulePublish` (D-09, D-10) | Planned, Phase 2 |
| Image and media library | `media` upload collection on Supabase Storage (D-05, D-07) | Planned, Phases 1 and 2 |
| Author profiles | `authors` collection, `/author/[slug]` | Planned, Phases 2 and 3 |

### Functional: engagement and growth
| Requirement | Where it is met | Status |
|---|---|---|
| Newsletter signup form | Double opt-in subscribe flow (ARCHITECTURE 2.3) | Planned, Phase 4 |
| RSS feed | `/rss.xml` | Planned, Phase 3 |
| Moderated comments (optional) | Not built in v1 (D-29) | Deferred |
| Contact page | `/contact` with a rate-limited form that emails the client (D-30) | Added, Phase 3 |

### Non-functional
| Requirement | Target adopted | Where it is met | Status |
|---|---|---|---|
| Page load under 2 seconds | LCP under 2.0s on throttled 4G for home and post pages. Tightened from the brief's 2.5s (D-31) | ISR static pages, image and font budget, Lighthouse CI | Planned, Phase 5 |
| Static generation or edge caching | ISR with on-demand tag revalidation | D-08 | Planned, Phase 3 |
| Clean URL slugs | Validated slugs, redirects on change | ARCHITECTURE 3 | Planned, Phase 2 |
| Custom meta titles and descriptions | SEO plugin group with auto-fill and override | ARCHITECTURE 3 | Planned, Phase 2 |
| Automatic XML sitemap | `/sitemap.xml` | ARCHITECTURE 5 | Planned, Phase 3 |
| Semantic HTML | `article`, `header`, `nav`, `main`, correct heading order | axe checks | Planned, Phases 3 and 5 |
| SSL and HTTPS | Vercel-managed certificates, HSTS header | Phase 7 checklist | Planned, Phases 5 and 7 |
| Automated backups | Supabase Pro daily backups plus a nightly encrypted dump, with a tested restore | OPEN_QUESTIONS F-16 | Planned, Phase 5 |
| Spam protection on forms | Honeypot, minimum fill time, Postgres rate limits, Zod validation, double opt-in | D-17 | Planned, Phases 3 and 4 |

## 2. Resource and tech stack

| Component | Workflow options | Chosen | Reason |
|---|---|---|---|
| Domain and DNS | Namecheap, Cloudflare, Porkbun | Client's choice of registrar. Cloudflare Registrar recommended (at-cost renewals, good DNS), with DNS records pointed at Vercel | OPEN_QUESTIONS A-5 |
| Platform and CMS | Ghost, WordPress, Webflow, or Next.js / Astro plus a CMS | Next.js plus Payload (the custom path) | Full design control, the client edits through /admin, no separate CMS bill (D-01) |
| Hosting and CDN | Vercel, Netlify, Cloudflare Pages | Vercel | Brief requirement, first-party Next.js support |
| Analytics | Plausible or Google Analytics | Plausible recommended | Cookieless, so no consent banner (D-18) |
| Email | ConvertKit or Resend | Resend | Brief requirement. Subscriber data stays in our own database |

## 3. End-to-end workflow mapped to phases

| Step | Workflow says | Where it happens | Status |
|---|---|---|---|
| 1 | Define niche, audience, 3 to 5 categories, and essential pages (Home, Article, Category archive, About, Contact) | Niche and audience in BUILD_BRIEF CONFIG and OPEN_QUESTIONS assumptions. Categories are the pillars, now 3 to 5 (D-32). Essential pages in ARCHITECTURE 5, with Contact added | Phase 0. Pillar names still open (B-1) |
| 2 | Select the stack and register the domain **before configuring hosting** | Stack chosen (section 2). The domain is still "example.com" in CONFIG. Following this order means the domain is bought before the Vercel project is configured in Phase 1 | **Blocked on you** (OPEN_QUESTIONS A-5) |
| 3 | Wireframes and UI system: typography, contrast, spacing, 60 to 75 characters per line, 16 to 18px base, clear newsletter CTA blocks | WIREFRAMES.md (new) and DESIGN_NOTES.md. Body is 17px on mobile and 18px on desktop, measure 65ch, contrast table measured | Done, Phase 0 |
| 4 | CMS, database, schema (title, slug, excerpt, cover, body, author, tags, published date), feed, post and category templates | Schema in ARCHITECTURE 3 (a superset of the workflow's list). Templates in Phase 3 | Planned, Phases 1 to 3 |
| 5 | Technical SEO and integrations: meta tags, Open Graph cards, sitemap, robots.txt, RSS, newsletter provider, analytics | SEO layer in Phase 3, newsletter in Phase 4, analytics in Phase 5 | Planned |
| 6 | Seed 3 to 5 foundational posts before launch, test mobile and desktop, check link integrity, run Lighthouse | Demo content in Phases 3 and 6. **3 to 5 real posts are now a launch requirement** (D-33). Link checking added to CI (D-34). Lighthouse CI in Phase 5 | Added |
| 7 | Deploy, point DNS, verify HTTPS, submit the sitemap to Google Search Console | New Phase 7: Launch (section 4, and the BUILD_BRIEF addendum) | Added |

## 4. Phase 7: Launch (added)

Runs after the Phase 6 handover, with the client present, because it touches their accounts.

1. Confirm 3 to 5 real posts are published and reviewed.
2. Upgrade Vercel to Pro and set the 5-minute cron (D-09). Confirm Supabase Pro and Resend Pro.
3. Add the domain in Vercel, set the DNS records at the registrar, wait for propagation, and verify HTTPS and the HSTS header with `curl -I`.
4. Set `NEXT_PUBLIC_SITE_URL` to the real domain. Check that canonical URLs, sitemap URLs and the Preferred Sources link use it.
5. Verify the sending domain in Resend (SPF, DKIM, DMARC) and send a real test issue to Gmail, Yahoo and Outlook inboxes.
6. Verify the domain in Google Search Console (DNS TXT record), submit `/sitemap.xml`, and request indexing of the home page and the foundational posts. Also add the site to Bing Webmaster Tools, which can import from Search Console.
7. Run the full acceptance suite and Lighthouse against production.
8. Confirm uptime monitoring and Sentry alerts fire, using a deliberate test error.

Acceptance: the production URL serves over HTTPS, the sitemap shows "Success" in Search Console, a newsletter test lands in the inbox (not spam) on all three providers, and Lighthouse mobile scores 90 or higher on home and on a post.
