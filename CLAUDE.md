# Ari's Closet Website (ariscloset.app) — Claude Code Context

Static site for the Ari's Closet iOS app. The app's code lives in
`~/Developer/closetpal-mobile` (its `CLAUDE.md` is the source of truth for how the app works).
**This file and the app's `CLAUDE.md` must stay aligned:** when an app change affects what data
is collected, where it goes, or how long it's kept, update `privacy.html` (and `terms.html` /
`faq.html` if relevant) AND the "App data practices" list below, AND the app's
`CLAUDE.md` → "Website sync" section.

## Pages

- `index.html` — home / marketing
- `privacy.html` — Privacy Policy (Termly-based; "Last updated" date at the top — change it on every edit)
- `terms.html` — Terms & Conditions
- `es/privacidad.html`, `es/terminos.html` — Spanish Privacy Policy and Terms (KAN-238). The app opens these when its language is Español (Help & Support, AI consent popup). Pages in `es/` link to site pages with `../`.
- `faq.html`, `press.html`, `contact.html`
- `reset.html`, `verify.html` — Supabase auth email landing pages (password reset, email verification)

## Design

- Primary purple `#7B4F9E`, lavender backgrounds/cards `#F3F0F9`, white body.
- Headings: Playfair Display. Body: DM Sans (Google Fonts).

## Rules

- **No free trial.** Never mention a free trial anywhere (Premium is $4.99/mo or $39.99/yr).
- Company: Rose V LLC, doing business as Ari's Closet · support@ariscloset.app · P.O. Box 421, Antioch, TN 37011.
- Work on a git branch; the owner reviews, merges and publishes.
- **Privacy / Terms in BOTH languages (KAN-238, 2026-12-26):** every change to `privacy.html` or `terms.html` is made in `es/privacidad.html` / `es/terminos.html` in the same piece of work (same structure, same legal meaning, same "Last updated" / "Última actualización" date). The English page is the reference version (the Spanish pages say so). Legal wording in Spanish gets a native-speaker review before publishing. Each of the four pages has the English ⇄ Español switch at the top and `hreflang` alternates (en, es, x-default = English) — keep them when editing.

## App data practices (keep in sync with the app — last checked 2026-12-27, app 1.4.3)

Each line says what the app actually does; `privacy.html` must match.

- **Account:** email, password (hashed by Supabase Auth), username, first name, profile photo, style preferences (favorite colors / patterns / lifestyle, plus optional never-suggest list, color boldness, accessory amount and how closely to follow them — KAN-232, app 1.4.2; changeable / clearable in Edit Profile), birth-year age confirmation (13+), optional temperature preferences (the °F at which the person wears spring / summer / fall clothes and needs a winter coat — KAN-231, app 1.4.2; changeable / clearable in Edit Profile), optional workplace dress code (no dress code / business casual with jeans / business casual / business professional — KAN-253, app 1.4.2; changeable / clearable in Edit Profile).
- **Wardrobe photos** are stored in Supabase Storage (full photo + a small thumbnail). Photos are shown through signed links once the buckets are private (KAN-141 Phase 2).
- **Background removal:** on the phone (Apple Vision, iOS 17+) first. Only if that fails, isn't available, or the user taps "Try again", the photo goes to our own server on Railway (through a Supabase function), and only with AI consent. Processed in memory, not stored.
- **Anthropic (Claude AI)** receives, only with AI consent: a resized item photo (~1,024 px) for tagging; wardrobe details (names, categories, colors, formality, seasons) plus a rough last-worn note per item ("never worn" / "not worn since <month>", from the calendar — KAN-94, app 1.4.2); weather, occasion and trip details; the temperature preferences (KAN-231); the dress-code rules that follow from the workplace dress code answer (KAN-253); the style preferences (KAN-232); **what the user types** (Premium: "describe what you need", "tweak it", packing notes); saved styling/trip notes and clothing item names to translate when the app is used in a language other than English (item names: KAN-283, app 1.4.3 — stored translations, the English name is kept). Anthropic doesn't train on API data.
- **Quick Outfit mode** creates outfits on the phone without Anthropic.
- **AI diagnostic records (KAN-249, server live with the anthropic-proxy deploy; app part in 1.4.2):** a row per AI request in `ai_call_log` — feature, worked or not, duration, tokens, app version, account. For failures (cut off, no text, Anthropic error, or the app couldn't use / rejected the answer) it also stores the AI's raw ANSWER (styling notes, outfit choices, packing notes, item names / codes) — never the prompt the user sent. Admin-only (RLS, no policies). Deleted automatically 30 days after creation (hourly job) and with the account (FK cascade). Not shared with anyone.
- **Open-Meteo** (weather): the phone's location for Home outfits and Calendar outfit ideas; the typed trip destination + dates for trip weather. Called straight from the phone (it sees the IP). Not stored in the account; the destination's coordinates are saved on the trip. Planned: a paid plan behind our own server (KAN-196).
- **ipgeolocation.io:** IP at sign-up only, to block unavailable US states. Not stored; a blocked sign-up logs only the state code.
- **RevenueCat / Apple:** subscriptions; we never see card details. Our server keeps a copy of whether Premium is active + when it ends (`entitlements`, KAN-179, app 1.4.0), to apply the free-plan limits.
- **Time zone + free-plan usage counts (KAN-179, app 1.4.0):** the phone's IANA time zone (e.g. `America/Chicago`) is saved on the profile so daily/monthly free limits reset at the user's midnight — a zone name, not a location. The server counts uses of limited features (outfit suggestions, AI swaps, AI photo tagging, trips); only the current day's/month's count is kept (replaced each period). Deleted with the account.
- **Notifications:** reminders (trip departure, packing reminder, lent items) are scheduled ON the phone — no push token is collected.
- **"Should I Buy It?" (KAN-201, app 1.4.3, Premium):** a ~1,024 px photo of a store item or whole outfit + the user's question (typed or a chip) + wardrobe details go to Anthropic (with AI consent). The photo (Supabase Storage `<uid>/shouldbuy/`), question and AI answer are saved in `should_buy_entries` and deleted after 7 days (app on Profile open + the daily purge job); a local reminder fires the day before. "I bought it" turns the photo into a normal wardrobe item; a whole-outfit photo saved to Favorites is kept until removed. The prompt tells the AI to ignore people in the photo.
- **Typed requests are stored:** a trip day's request + the AI's reason + tweaks are saved with that day's outfit; Home's request stays on the phone for that day only.
- **Retention:**
  - Deleted items → Recently Deleted for 7 days, then permanently deleted (row + photos) by a daily server job (KAN-198).
  - Deleted trips → restorable for 30 days, then permanently deleted by the same job.
  - AI Stylist: current suggestions kept until regenerated (which replaces them); checked-off suggestions permanently deleted 30 days after being checked off (KAN-215, 2026-12-12; was 90 under KAN-198). Same 30 days as the app's Recently Dismissed screen.
  - Account deletion removes everything immediately (rows + all photos).
  - Supabase Pro keeps daily database backups for ~7 days.
- **In-app consent popup** (app `components/AiConsentModal.js`, strings `common.aiConsent.*`) summarizes the AI + background-removal lines above — keep its wording consistent with `privacy.html` (updated for app 1.3.9, KAN-200).
- **Not collected:** advertising IDs, analytics/tracking SDKs, contacts, health data.
