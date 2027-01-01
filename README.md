# ShresthAI — Launch Starter

A deployable Next.js AI chat application with Supabase email/password authentication, per-user conversation history, OpenAI Responses API integration, optional Ollama integration, and optional Upstash rate limiting.

## Before public launch

You must create and configure your own Supabase and AI provider accounts. This repository does not include API keys, paid credits, or a deployed domain.

## Requirements

- Node.js 20.9+
- npm
- Supabase project
- OpenAI API key for hosted AI (or an independently hosted Ollama endpoint)

## Local setup

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env.local`, then fill in Supabase URL, Supabase anon key, and OpenAI API key.

3. In Supabase Dashboard > SQL Editor, run `supabase/schema.sql`.

4. In Supabase Authentication > URL Configuration, set:
   - Site URL: `http://localhost:3000`
   - Add `http://localhost:3000/**` to Redirect URLs if required by your auth settings.

5. Start the app:

   ```bash
   npm run dev
   ```

6. Open `http://localhost:3000`, create an account, and test a chat.

## Deploy to Vercel

1. Push this project to a private GitHub repository.
2. Import the repository in Vercel.
3. Add all required environment variables from `.env.example` in Vercel Project Settings > Environment Variables.
4. Set `NEXT_PUBLIC_SITE_URL` to your deployed HTTPS domain.
5. In Supabase Authentication > URL Configuration, change Site URL to your deployed domain and add the production auth redirect URL.
6. Deploy, then test signup, sign-in, chat, history, and delete.

## Required environment variables

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`
- `OPENAI_API_KEY`
- `OPENAI_MODEL` (defaults to `gpt-4.1-mini`)
- `NEXT_PUBLIC_SITE_URL`

Keep `OPENAI_API_KEY` server-only. Never put it in a `NEXT_PUBLIC_` variable or commit `.env.local`.

## Optional rate limiting

For shared rate limiting across serverless instances, create an Upstash Redis database and set:
- `UPSTASH_REDIS_REST_URL`
- `UPSTASH_REDIS_REST_TOKEN`

The API allows up to 20 chat requests per minute per authenticated user/IP combination when configured. Configure a provider-side spending limit as an additional safeguard. Without Upstash configured, the app does not enforce a shared request limit.

## Ollama

Ollama is useful for local development. It is not automatically reachable from Vercel or the public internet. For a public deployment, only select Ollama if you have deployed a secured inference server and configured `OLLAMA_BASE_URL` to reach it. Do not expose an unauthenticated Ollama port publicly.

## Implemented

- Premium responsive dark chat interface
- Supabase email/password sign-up and sign-in
- Authenticated server-side AI endpoint
- OpenAI Responses API integration
- Optional Ollama chat integration
- Per-user saved conversations, loading and deletion
- Supabase Row Level Security policies
- Optional Upstash REST rate limiting
- Environment-variable separation and server-side API key handling

## Not yet implemented

- Streaming token-by-token output
- File/PDF uploads and retrieval
- Image generation and image understanding UI
- Voice input/output
- Web search tool integration
- Admin dashboard, billing and subscriptions
- Abuse monitoring and user support tooling

This is a launch-oriented starter, not a guarantee of production security or a full clone of ChatGPT. Review, test, monitor, and configure service limits before opening it to the public.
