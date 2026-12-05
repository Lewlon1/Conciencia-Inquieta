# CLAUDE.md — Conciencia Inquieta

Operational context for Claude Code in this repo. The full session roadmap lives in `BUILD-PLAN.md` — read it when planning a build, not every turn.

## What this is
A self-managed Spanish-language digital magazine. **MVP goal: turn visitors into subscribers** (email list + one broadcast channel) and measure everything. No end-user accounts, payments, or shop in the MVP.

## Golden rules — do not violate
- This repo has its **OWN Supabase project**. NEVER touch the Astro-Psyche Lab / Gabriela project.
- **MailerLite = CI's own account/audience.** NEVER co-mingle with another client's list.
- Do **not** build end-user accounts, payments, shop, membership, Google Ads, or on-site search in the MVP (out of scope — see `BUILD-PLAN.md`).
- Inherited features — **service price management** and **content-generation tools** — stay **FLAGGED OFF**. Do not expose, link, or surface them. Flags are **code-managed booleans, Lewis-only**; Marie never sees a flag UI.
- **Never commit secrets.** All keys/refs in env (`.env`, git-ignored).
- Reference **exact filenames** when proposing changes. **Update `lessons.md`** at the end of every session.

## How to work with Lewis (tone)
- **Advisor, not assistant.** Open by challenging the assumption or naming the gap — never with agreement.
- Tag confidence before claims: **[Certain] / [Likely] / [Guessing]**.
- Cut filler. **Banned phrases:** "Great question", "You're absolutely right", "That makes a lot of sense", "Absolutely", "Definitely".
- **CLI-first.** Prefer commands and file edits over describing them.

## Stack
- **Next.js** (App Router) — ONE app serving both the public site (static/ISR, built from Supabase content) and the `/admin` CMS. (The public site was originally Astro in `site/`; merged into Next.js — see "Repo structure".)
- **Supabase** — backend + content store (this project) + **custom admin** (forked from Astro-Psyche Lab)
- **MailerLite** — email list, double opt-in (CI's own account)
- **Vercel** — hosting (`*.vercel.app` for now; custom domain later)
- **Analytics** — Plausible or Umami (TBD) · **Meta Pixel + CMP**, consent-gated

## Architecture
- Public pages are **static**; content comes from Supabase via the admin.
- The **only** DB-backed surface in the MVP is the **admin/CMS** (Marie logs in to post). No public auth.
- **Feature flags:** a single config of booleans. Off = hidden. Lewis-only. *(TODO: confirm path, e.g. `src/config/flags.ts`.)*

## Content model (magazine)
`article`: title · subtitle/deck · body · featured image · author (byline) · category (one of 9) · tags · reading time · published date · related logic.
**Categories:** Derechos humanos · Política internacional · Latinoamérica · Feminismo · Cultura · Medioambiente · Movimientos sociales · Opinión · Música y artes.
> The forked admin currently does **basic** article upload only. Session 2 extends it to the above.

**Taxonomy is half self-serve, on purpose.** Marie renames and reorders categories at `/admin/categorias`; she cannot create, delete, or re-slug them. A category's card shape and gradient live in `lib/categoryStyle.ts` keyed by slug, and the shapes are Tailwind arbitrary values that only compile when present literally in source — so a new category is a DB row **plus** a code change. Recipe and blast radius: `docs/categorias-runbook.md`. Bylines are fully self-serve at `/admin/autores` (an author only reaches `/sobre-nosotras` once her bio doesn't start with "TODO" — `lib/authorVisibility.ts`).

## Brand tokens (CI's own — do NOT reuse Gabriela's design)
- **Colours:** white canvas `#ffffff` · pastel purple `#e9c6e9` (`hsl(300 45% 85%)`) · marigold `#fabb5c` (`hsl(36 94% 67%)`) · black `#000000` (inverted sections) · ink `#180a29` (`hsl(267 61% 10%)`)
- **Type:** Roboto (headlines, via Google) · Syne (display/section heads) · Plus Jakarta Sans (body + UI)
- Registered in `tailwind.config.ts` under `colors.ci.*` (`bg-ci-purple`, `text-ci-ink/70`, `hover:bg-ci-orange`); fonts as `.font-heading` / `.font-display` / `.font-body` utilities in `app/(public)/public.css`.
- **Headline weight is `font-black` (900), not `font-bold`.** Every display-scale `.font-heading` element pairs with `font-black`; the four small `.font-heading` uses (author initials ×2, the article share-row "f", the value-card number) and the two small marks (category initial, slide counter) stay at `font-bold` — 900 at label size clots. Roboto is loaded at 700 + 900 only.
- **Superseded (do not reintroduce on public pages):** cream `#fff9f1`, aubergine `#382a44`, ink `#2b2434`, Fraunces/Newsreader/Inter, and **Clash Display** (the headline face until Session 12; Fontshare is no longer used at all). Purple and marigold survived both the redesign and the Roboto swap unchanged. The admin still uses Fraunces/Newsreader in its editor preview and the legacy Tailwind swatches — that's deliberate, leave it.
- Reference: the approved CI design (the Base44 prototype ported in the front-end redesign).

## Workflow
- Branch → build → **test on staging** → deploy. Migrations staging-first.
- End every session: update `lessons.md` (what changed, what broke, decisions, next step).

## Pull requests — feature walkthrough required

Every PR you open, and every PR description you write or update, must follow `.github/pull_request_template.md` with **every section filled in**. A reviewer has to be able to test the change from the description alone, without reading the diff.

1. **Summary**: what and why, 2–3 sentences.
2. **What changed**: exact file paths grouped by area, one line each on what changed. List migrations, env vars and feature flags explicitly, or write "none".
3. **Walkthrough of the new feature**: numbered steps as the user experiences it (where to go, what to click, what appears). For non-UI work, walk the code path instead: entry point → what happens → where the result shows up.
4. **How to test it manually**: setup (env, branch, test data, URL), then numbered steps, each ending in **Expected:** with the visible result. Include at least one edge/failure case and one regression check on nearby existing behaviour.
5. **Automated checks**: the commands you actually ran and their result. Default for this repo: `npm run lint` · `npm run build`.
6. **Risks & rollback**: what could break and how to revert.

Rules:
- Don't write "N/A" for the walkthrough or the manual test. For a refactor or docs-only PR, say there is no user-visible change and give the steps that prove behaviour is unchanged.
- Write the manual test steps from the running app, not from memory of the diff. If you couldn't run it, say so in the PR and mark those steps `[unverified]`.
- Any manual test touching the database runs against local/staging Supabase, never production.
- If a session ends without opening a PR, put the same walkthrough + manual test steps in the end-of-session summary and add a one-line pointer to it in `lessons.md`.

## Repo-specific values
- Supabase project ref (CI): `lfyerbxqfwjjftcpjzbv` (https://lfyerbxqfwjjftcpjzbv.supabase.co)
- Feature-flag config path: `config/flags.ts`
- Admin route/path: `/admin` (Supabase Auth email/password, see `middleware.ts`)
- MailerLite account + audience/group ID: `TODO`
- Secondary channel: `TODO (WhatsApp Channel | Telegram)`
- Analytics tool: `TODO (Plausible | Umami)`

## Repo structure — as of the merge (one Next.js app)
**One Next.js 14 App Router app, one Vercel project** serves both the admin (`/admin/*`) and the public magazine. This replaces the earlier Session-3 arrangement (Astro site in a sibling `site/` directory, two Vercel projects) — the public site was rewritten from Astro into Next.js and `site/` was deleted.

```
/
├─ app/
│  ├─ (public)/            # PUBLIC group — OWN <html>/<body>, indexable, imports public.css
│  │  ├─ layout.tsx        # shell (Sidebar/MobileNav/MarqueeFooter/Analytics), Google Fonts <link>, metadataBase, Organization JSON-LD
│  │  ├─ public.css        # Tailwind + CI brand tokens, .prose, marquee utility (Preflight is the reset)
│  │  ├─ page.tsx          # home (ISR revalidate=60)
│  │  ├─ articulos/{page, [slug]/page}   # [slug]: generateStaticParams + ISR + react-markdown + NewsArticle JSON-LD
│  │  ├─ categoria/[slug]/page.tsx
│  │  ├─ sobre-nosotras, unete, contacto, privacidad, cookies, terminos
│  │  └─ not-found.tsx     # in-group branded 404 (for notFound() on bad slugs)
│  ├─ (admin)/             # ADMIN group — OWN <html>/<body>, noindex, imports admin.css (Tailwind)
│  │  ├─ layout.tsx        # Inter via next/font, robots:{index:false}
│  │  ├─ admin.css         # @tailwind base/components/utilities + .admin-theme (was app/globals.css)
│  │  └─ admin/            # article CRUD, messages, login — unchanged behavior
│  ├─ api/{suscribir,contacto}/route.ts  # capture endpoints (dynamic, 303 redirects)
│  ├─ sitemap.ts, robots.ts              # Next-native SEO (replaces @astrojs/sitemap)
│  └─ (NO app/layout.tsx — two root layouts is what isolates the two CSS systems)
├─ components/
│  ├─ admin/               # AdminNav, ArticleEditorForm, ui/* (incl. AdminSelect)
│  └─ public/              # Sidebar,MobileNav,HeroSlideshow,ArticleBrowser,CategoryCluster,ArticleCard,ServiceCard,SubscribeForm,ContactForm,ServiceBookingForm,Analytics,ArticleTracker (client); MarqueeFooter,PageHero,QuestionTicker,FocalImage,SecondaryChannelButton (server)
├─ config/flags.ts         # Lewis-only feature flags
├─ lib/
│  ├─ supabase/{client,server,middleware}.ts  # admin SSR/cookie auth — /admin only
│  ├─ supabase/public.ts   # lazy cookieless anon client — public build-time reads + capture routes
│  ├─ content.ts, categoryStyle.ts, seo.ts     # build-time queries + pageMetadata() canonical/OG helper
├─ middleware.ts           # matcher ["/admin/:path*"] — never runs on public routes
├─ types/index.ts, types/global.d.ts
├─ supabase/migrations/    # articles + categories + authors + contact_messages, RLS, staging-first
├─ docs/utm-cheatsheet.md
├─ lessons.md · MVP Build plan · CLAUDE.md
```

**Why two root layouts (no shared `app/layout.tsx`):** both groups now use Tailwind (the front-end redesign moved the public site onto it — its hand-written reset is gone, Preflight is the reset on both sides). The split still earns its keep: each group owns its `<html>/<body>` and imports only its own CSS, so the two palettes and font stacks can't leak into each other, and any public↔admin navigation is a full page reload — sidestepping React's "stylesheets not removed on soft-nav" bug, and safe anyway since nothing `<Link>`s across the boundary. Tradeoff accepted: no custom global `app/not-found.tsx` (needs a root layout under this structure), so genuinely-unmatched URLs get Next's default 404; bad article/category slugs still get the branded in-group 404. **Publish→live: ISR** (`revalidate=60`) — new/edited articles appear within ~1 min with no rebuild.

**Do not use framer-motion's `AnimatePresence` on public components.** Verified in this repo (framer-motion 12.43 + React 18 + Next 14): exiting children animate to `opacity: 0` but are never unmounted. On the mobile nav that left a `fixed inset-0` node swallowing every click on the page; on the hero carousel it would stack each past slide over the live one. All public motion is **enter-only** — `{cond && <motion.div initial animate />}`, no `exit`. See the comments in `components/public/MobileNav.tsx`.

**Not ported from Astro-Psyche Lab (Session 1 scope call):** Testimonials, Events, Leads (CRM), Analytics dashboard, Engagement — all astrology-coaching-business-specific, no equivalent in the magazine model. The **service price management** and **content-generation tools** (repurpose, inspiration, transits, video-editor, photoshop — AWS Bedrock-backed) named in the golden rules above are **not in this repo at all yet**; `config/flags.ts` reserves the booleans, but the actual code stays in the source fork until a post-MVP session ports and reveals it one by one. If that reading is wrong, redirect — it was the leanest interpretation of the Session 1 checklist, not a locked-in architecture call.

**Not ported from Astro-Psyche Lab (Session 1 scope call):** Testimonials, Events, Leads (CRM), Analytics dashboard, Engagement — all astrology-coaching-business-specific, no equivalent in the magazine model. The **service price management** and **content-generation tools** (repurpose, inspiration, transits, video-editor, photoshop — AWS Bedrock-backed) named in the golden rules above are **not in this repo at all yet**; `config/flags.ts` reserves the booleans, but the actual code stays in the source fork until a post-MVP session ports and reveals it one by one. If that reading is wrong, redirect — it was the leanest interpretation of the Session 1 checklist, not a locked-in architecture call.
