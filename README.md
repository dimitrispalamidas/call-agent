# CallAgent: Multi-Org AI Call Center

Inbound AI phone agents per organization built end-to-end with **Twilio Media Streams**, **OpenAI Realtime API**, **Next.js**, and **Supabase (pgvector RAG)**.

- **Live demo:** [call-agent-livid.vercel.app](https://call-agent-livid.vercel.app)
- **Case study:** [dimitrispalamidas.com/work/callagent](https://www.dimitrispalamidas.com/work/callagent) ([Ελληνικά](https://www.dimitrispalamidas.com/el/work/callagent))
- **Author:** [Dimitris Palamidas](https://www.dimitrispalamidas.com)

## How It Works

1. Caller dials the organization's Twilio phone number.
2. `apps/voice` bridges Twilio Media Streams to OpenAI Realtime over WebSockets.
3. The voice agent retrieves grounded answers from the organization's uploaded knowledge base (Supabase `pgvector` RAG).
4. When escalation is needed, the call is transferred live to a configured human employee.

## Monorepo Architecture

- `apps/web`: Next.js dashboard, auth, organization settings, knowledge base ingestion (PDF/TXT/MD), and Twilio HTTP webhooks.
- `apps/voice`: Node.js WebSocket bridge (Twilio Media Streams <-> OpenAI Realtime) designed for long-lived hosts (Fly.io / Railway / VM).
- `packages/db`: Shared TypeScript database types and helpers.
- `supabase/migrations`: Multi-tenant schema, Row Level Security (RLS), and RAG RPC functions.

## Local Setup

```bash
pnpm install
cp .env.example .env.local
cp .env.local .env
```

Apply the SQL migration in `supabase/migrations/20260731120000_initial.sql` in Supabase and fill the required environment variables (Supabase, OpenAI API, Twilio, `VOICE_SERVER_WS_URL`, `NEXT_PUBLIC_APP_URL`, `INTERNAL_API_SECRET`).

Point your Twilio number voice webhook to:

```text
POST https://YOUR_PUBLIC_WEB_URL/api/twilio/voice
```

Run both services locally:

```bash
pnpm dev:web
pnpm dev:voice
```

## Scripts

```bash
pnpm dev        # Run web + voice in parallel
pnpm dev:web    # Run Next.js dashboard only
pnpm dev:voice  # Run WebSocket voice bridge only
pnpm build      # Build shared db package, web, and voice
```
