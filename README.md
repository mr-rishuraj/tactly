# Tactly

> *Write with tact. Everywhere. Because "per my last email" has caused enough diplomatic incidents already.*

**Live:** [tactly-ai.vercel.app](https://tactly-ai.vercel.app)

Tactly is an **AI Communication Intelligence Copilot** that rewrites rough, overly blunt, or rambling drafts into clear, high-tact messages across LinkedIn, Gmail, WhatsApp Web, X, Slack, and Discord — complete with Hinglish support and streaming tone control.

*(Full disclosure: Tactly started as an early-stage startup experiment. I built the full product, learned a ton about shipping fast and validating early, and kept the engineering alive here.)*

---

## Highlights

- **Streaming Tone Engine (`/api/rewrite`)** — Real-time Server-Sent Events (SSE) rewrites powered by Gemini 2.5 Flash & OpenAI so you don't stare at a spinner while regretting what you almost sent.
- **Chrome Manifest V3 Extension** — Drops directly into the platforms where awkward messages actually happen (LinkedIn, Gmail, WhatsApp Web, Slack, Discord, X).
- **Hinglish-Aware Rewriting** — Understands natural Hinglish phrasing and adapts tone without turning you into a corporate robot.
- **Full-Stack Marketing & Waitlist Flow** — 10-section animated landing page (`framer-motion` + `shadcn/ui`), Supabase-backed waitlist (`/api/waitlist`) with automated Resend confirmation emails, and contact pipeline (`/api/contact`).

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **UI & Motion:** Tailwind CSS v4, shadcn/ui, Base UI, Framer Motion, Lucide
- **AI Layer:** Google Gemini 2.5 Flash (`@google/genai`), OpenAI SDK, SSE streaming
- **Backend & Ops:** Supabase, Resend, Vercel

## Getting Started

```bash
npm install
cp .env.example .env.local # configure Gemini/OpenAI, Supabase & Resend keys
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and let the AI save your professional reputation.
