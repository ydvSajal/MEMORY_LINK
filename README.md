# Recall

**Save anything, remember everything.** Cross-platform link memory — Chrome extension, installable PWA, and Telegram bot, all feeding one library. AI summarizes and auto-tags every save, with Firecrawl web scraping pulling real page content for smarter results. Search it later, or just ask the bot.

![Next.js](https://img.shields.io/badge/Next.js%2015-black?logo=next.js) ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?logo=supabase&logoColor=white) ![WXT](https://img.shields.io/badge/WXT%20MV3-67d55e) ![PWA](https://img.shields.io/badge/PWA-installable-5A0FC8) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow)

## How it works

```
┌─────────────┐   ┌─────────────┐   ┌──────────────┐
│  Chrome ext │   │   Web app   │   │ Telegram bot │
│ popup+panel │   │  PWA, cards │   │  send a link │
└──────┬──────┘   └──────┬──────┘   └──────┬───────┘
       │                 │                 │
       └────────┬────────┴─────────────────┘
                ▼
        /api/v1 (Next.js on Vercel)
                │
   ┌────────────┼──────────────────┐
   ▼            ▼                  ▼
Supabase     AI enrichment      Firecrawl
auth + DB    OpenRouter →       (optional)
with RLS     Gemini fallback    page scraping
```

Every save goes through the same pipeline: store instantly → enrich in the background (scrape page text if thin → summarize → auto-tag) → card appears in the library with a 2-sentence summary and 3–5 tags that converge instead of fragmenting.

## Features

- **Chrome extension** (WXT, Manifest V3) — one-click save with optional note; side panel shows your whole library with search and filters without leaving the page
- **Web app** (Next.js 15, App Router) — card grid, keyword search, tag/type/source filter chips; installable as a **PWA** with offline shell and custom install prompt
- **Telegram bot** — send any link to save it; ask natural-language questions about your saves; `/recent`, `/search <words>`, `/link <code>` to connect your account
- **AI enrichment** — tight summary + tags per save, with a resilient fallback chain: your OpenRouter key → your Gemini key → server default free models
- **Firecrawl scraping** (optional) — when a page has thin or no text (Telegram saves, JS-heavy or blocked pages), Firecrawl fetches real content so summaries stay sharp
- **Bring your own keys** — OpenRouter, Gemini, Firecrawl, and the Telegram bot token are entered on the in-app Settings page, per user. No redeploys, no dashboard env editing, each key has a **Test** button
- **Private by design** — Supabase row-level security scopes every row to its owner; API keys are never sent back to the client (only "a key is saved" flags)

## Repo layout

```
apps/web           Next.js 15 site + all API routes (/api/v1, /api/telegram)
apps/extension     WXT + React Chrome extension (popup, side panel, background)
packages/types     shared zod schemas (Save, EnrichResult, ...)
packages/api-client shared API client used by the extension
supabase/          SQL migrations — Postgres schema + RLS policies
```

pnpm workspaces monorepo. AI calls go through the Vercel AI SDK so providers are swappable.

## Prerequisites

- [Node.js](https://nodejs.org) 20+ and [pnpm](https://pnpm.io) (`npm i -g pnpm`)
- A free [Supabase](https://supabase.com) account (database + auth)
- A free [Vercel](https://vercel.com) account (hosting the web app + API)
- Optional: [OpenRouter](https://openrouter.ai/keys), [Google Gemini](https://aistudio.google.com/apikey), [Firecrawl](https://firecrawl.dev), and a [Telegram bot token](https://t.me/BotFather) — all of these can instead be added later by any user from the in-app Settings page

Everything runs on free tiers.

## 1. Fork/clone and install

```bash
git clone https://github.com/<your-fork>/recall.git
cd recall
pnpm install
```

## 2. Set up Supabase

1. Create a new project at [supabase.com](https://supabase.com).
2. Go to **SQL editor** and run every file in `supabase/migrations/` **in order** (`0001_init.sql` through the highest-numbered file) — or run `supabase db push` if you have the [Supabase CLI](https://supabase.com/docs/guides/cli) linked to the project.
3. Go to **Authentication → Providers** and enable **Email** (works out of the box). Enable **Google** too if you want OAuth login — set its redirect URL to `https://<your-app>.vercel.app/auth/callback` (and `http://localhost:3000/auth/callback` for local dev).
4. Go to **Settings → API** and copy the **Project URL**, **anon/publishable key**, and **service_role key** — you'll need all three next.

## 3. Configure environment variables

Copy `.env.example` → `apps/web/.env.local` and fill in:

| Variable | Where to get it | Required |
|---|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase → Settings → API | yes |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | same page (safe for clients, RLS enforces access) | yes |
| `SUPABASE_SERVICE_ROLE_KEY` | same page — **server-only, never expose to the client** | yes |
| `OPENROUTER_API_KEY` | [openrouter.ai/keys](https://openrouter.ai/keys) | no — users can add their own in Settings |
| `FIRECRAWL_API_KEY` | [firecrawl.dev](https://firecrawl.dev) | no — same |

## 4. Run the web app locally

```bash
pnpm dev:web        # http://localhost:3000
```

Sign up with email (or Google, if enabled), confirm the dashboard loads with an empty library.

## 5. Deploy to Vercel

1. Push your fork to GitHub, then import the repo in [Vercel](https://vercel.com/new).
2. Set the project's **Root Directory** to `apps/web`.
3. Add the same environment variables from step 3 in the Vercel project's **Settings → Environment Variables**.
4. Deploy. That's your production URL — the Telegram webhook derives itself from the incoming request, so no separate app-URL env var is needed.

## 6. Load the Chrome extension

```bash
# apps/extension/.env
WXT_API_BASE_URL=https://<your-app>.vercel.app/api/v1
WXT_SUPABASE_URL=<same as NEXT_PUBLIC_SUPABASE_URL>
WXT_SUPABASE_ANON_KEY=<same as anon key>
```

```bash
pnpm --filter extension build
```

Go to `chrome://extensions` → enable **Developer mode** → **Load unpacked** → select `apps/extension/.output/chrome-mv3`. Log in from the popup using the same Supabase account you signed up with.

## 7. Connect the Telegram bot (optional)

1. Message [@BotFather](https://t.me/BotFather) on Telegram, run `/newbot`, copy the token it gives you.
2. In your deployed app, open **Settings → Telegram**, paste the token, and hit **Register** — this registers the webhook against your Vercel URL automatically.
3. Still in Settings, generate a link code, then send `/link <code>` to your bot. Done — send it any link and it'll save, summarize, and tag it.

## Configuration in the app

Everything below lives on the Settings page — no redeploys, no dashboard env editing, per-user:

- **OpenRouter** (primary) — key + model, free-model hints included
- **Google Gemini** (fallback) — key + model
- **Firecrawl** — key for page scraping
- **Telegram** — bot token registration + account linking

Every provider card has a **Test** button that fires a real call and reports latency.

## Contributing

Issues and PRs welcome. Before opening a PR:

```bash
pnpm -r typecheck            # typecheck all workspaces
pnpm --filter @recall/web build
```

Keep changes scoped — this is a small monorepo (`apps/web`, `apps/extension`, `packages/types`, `packages/api-client`), no need to touch what a change doesn't require.

## License

[MIT](LICENSE)
