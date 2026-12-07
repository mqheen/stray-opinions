# Stray Opinions

Stray Opinions is a site of AI-made cats, one per NYC neighborhood, each with a short bio and a one-line roast of its block. Signed-in users vote on the roasts.

![The Stray Opinions feed: a hero with the Cat of the Day card, neighborhood filter chips, New and Top sort, a search bar, and the first row of cat photos](docs/screenshots/feed.png)

| Neighborhoods ranked by roasts | A cat page |
| --- | --- |
| ![Neighborhoods leaderboard listing Harlem, Hell's Kitchen and The Bronx with cat counts, upvotes, net score and each neighborhood's top roast](docs/screenshots/neighborhoods.png) | ![Cat page for Ralph, an AI-made tabby in a black jacket from Williamsburg, with its roast, bio and vote buttons](docs/screenshots/cat.png) |

## Features

- **Make a cat.** Pick a neighborhood and a vibe. The app generates an image (fal.ai FLUX) and a bio and roast (Groq) by running a prompt chain stored in the database. Step progress streams to the page while it runs (`app/api/generate/route.ts`).
- **Roast a real cat.** Upload a photo. A vision step describes it, then the bio and roast steps run (`app/spot/page.tsx`, `app/lib/pipeline.ts`).
- **Nothing posts until you approve.** Generations are saved as drafts (`is_published = false`). You can Edit, Roast again, Discard or Post it. Drafts are visible only to their owner.
- **Feed.** New and Top sort, neighborhood chips, and search with a field selector (all, name, neighborhood, roast, bio).
- **Cat of the Day** with voting, and a **neighborhoods leaderboard** ranked by net votes.
- **Share page** at `/cat/[id]` with Open Graph and Twitter card metadata. After posting, an overlay offers the share link and a post to X.
- **Dashboard** with your profile, your drafts and your cats.
- **Daily streak** with titles from "New in town" up to "Mayor" (`app/lib/nyc.ts`).

## How the three apps fit together

Three apps share one Supabase database:

1. This consumer app, where people make cats, post and vote.
2. An [admin panel](https://github.com/mqheen/stray-opinions-admin) with CRUD on cats, users, votes, prompt chains, terms, examples, models, signup access, and request and response logs.
3. A [prompt lab](https://github.com/mqheen/stray-opinions-prompt-lab) to create, edit, reorder and run prompt chains.

This app reads its prompts, models, temperature and few-shot examples from the `prompt_chain_*` tables, `llm_models`, `terms` and `generation_examples` at request time. Edits made in the other two apps change generation without a deploy. If a chain cannot be loaded, the route falls back to prompts in the code. Every run is logged to `generation_requests` and `llm_responses`.

## Stack

Next.js 16 (App Router), TypeScript, plain CSS, Supabase (Postgres, Auth, Storage), Groq, fal.ai, Vercel.

## Auth and row level security

Sign-in is Google OAuth through Supabase Auth. `proxy.ts` refreshes the session on each request, and `app/auth/callback/route.ts` finishes the sign-in.

A database trigger on new users calls `signup_allowed()`, which checks `allowed_signup_domains` and `whitelisted_emails`. Signup is open when both are empty. A rejected signup is sent back to `/login?denied=1`.

Row level security is on for the public tables:

- **generations:** anyone can read published cats. Drafts are readable only by their owner. Users can insert, update and delete only their own rows.
- **votes:** anyone can read. Users can insert, update and delete only their own votes.
- **profiles:** anyone can read. Users can update only their own profile.
- **generation_requests and llm_responses:** users can insert and read their own rows.
- **Prompt chain, model, provider, terms and examples tables:** readable by the app, writable only by superadmins.
- **Admin tables** (`allowed_signup_domains`, `whitelisted_emails`): superadmins only.
- Superadmin is decided by an `is_superadmin()` function that reads a flag on `profiles`.
- Storage: the `spots` and `avatars` buckets are publicly readable, and signed-in users can upload.

## Running locally

1. Clone the repo and run `npm install`.
2. Copy `.env.example` to `.env.local` and fill in the values. The comments say where each one comes from.
3. In Supabase, go to Authentication, URL Configuration, and add `http://localhost:3000/auth/callback` to the redirect URLs. Enable the Google provider.
4. Run `npm run dev` and open http://localhost:3000.

The database schema is not in this repo. You need a Supabase project with the tables above and a populated prompt chain.

## Scripts

- `scripts/regenerate-text.ts`: re-runs the bio and roast steps for every published cat and overwrites `bio` and `tip`. Run with `node scripts/regenerate-text.ts --dry-run` to print before and after without writing. It needs `SUPABASE_SERVICE_ROLE_KEY`, the Supabase URL and the provider keys the chain steps name (such as `GROQ_API_KEY`), read from `.env.local`.

## Live

https://humor-project-ochre.vercel.app

Built for Columbia's Designing for GenAI course.
