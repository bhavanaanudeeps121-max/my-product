# Quick Summary

## The Problem
I regularly get long messages, notes, or class group chats that pile up — sometimes hundreds of lines — and I waste 15-20 minutes reading through all of it just to find what actually matters. This happens to anyone in a WhatsApp class group, long email thread, or Slack channel with heavy discussion. 

## What It Does
The user pastes any long block of text into a textbox. The backend sends it to an AI model with a prompt asking for a short, clear bullet-point summary of the key points, skipping filler and repeated context. The user sees 3-5 bullet points capturing what actually matters, instead of having to read the whole thing.

## AI Integration
**API:** OpenRouter
**Model:** openai/gpt-4o-mini
**Location:** `backend/server.js` → inside the `/api/generate` route handler
**What the AI does:** Takes a long block of raw text and condenses it into 3-5 short bullet points containing only the key information, decisions, or action items.

## What I Intentionally Excluded
- **No user accounts/login** — the tool is session-based; you paste text and get a summary immediately. Adding auth would take significantly longer to build and the core value (quick summarization) doesn't require saving history.
- **No file upload support** — only plain text paste is supported. Supporting PDFs/docs would require additional parsing libraries and wasn't necessary to solve the core problem.
- **No summary history/saving** — summaries aren't stored anywhere. This keeps the app simple and avoids needing a database for an assignment-scoped tool.
- **No rate limiting** — not implemented since this is a low-traffic personal tool for an assignment; would add this before any real-world/public launch to control API costs.

## Monthly Cost Calculation
Model: openai/gpt-4o-mini
Input: $0.15 per 1M tokens
Output: $0.60 per 1M tokens
Avg tokens per call: ~600 input + ~400 output
Cost per call: (600/1,000,000 × $0.15) + (400/1,000,000 × $0.60) = $0.000090 + $0.000240 = $0.000330
Expected calls/month: 300
**Monthly total: 300 × $0.000330 = $0.099 (~$0.10/month)**

## Live Deployment
**Frontend:** https://chimerical-biscuit-574234.netlify.app
**Backend:** https://your-render-url.onrender.com