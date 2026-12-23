# Tactly

**Live:** [tactly-ai.vercel.app](https://tactly-ai.vercel.app)

Tactly is an AI writing copilot that cleans up rough or awkward drafts across LinkedIn, Gmail, WhatsApp Web, X, Slack, and Discord, with Hinglish support and streaming rewrites.

I originally built and tested this as an early-stage startup idea before stepping away after validation wasn't strong enough. Keeping the repo public as a reference for the full-stack and extension work.

## What's Inside

- **Streaming Rewrites (`/api/rewrite`)**: Real-time SSE streaming powered by Gemini 2.5 Flash and OpenAI.
- **Chrome Manifest V3 Extension**: Works inline inside LinkedIn, Gmail, WhatsApp Web, Slack, Discord, and X.
- **Hinglish Support**: Handles casual Hinglish phrasing and rewrites it naturally without making it sound overly stiff.
- **Landing Page & Waitlist**: Animated landing page built with Framer Motion and shadcn/ui, Supabase waitlist (`/api/waitlist`) with Resend confirmation emails, and a contact route (`/api/contact`).

## Tech Stack

- **Frontend:** Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, shadcn/ui, Framer Motion
- **AI:** Google Gemini 2.5 Flash (`@google/genai`), OpenAI SDK, SSE streaming
- **Backend:** Supabase, Resend, Vercel

## Running Locally

```bash
npm install
cp .env.example .env.local # add Gemini/OpenAI, Supabase, and Resend keys
npm run dev
```
