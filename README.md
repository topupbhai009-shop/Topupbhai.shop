# Aluu77bot — AI Social Media Automation

Telegram bot: https://t.me/Aluu77bot

Telegram-first control center for AI-assisted social media content planning and publishing.

## Current status
- Supabase database schema provisioned for bot users, settings, conversations, automation profiles, connected social accounts, content, jobs and publishing logs.
- Starter Supabase Edge Function deployed for Telegram webhook handling.
- This repository contains the Netlify-hosted control panel scaffold.
- Meta OAuth, media generation, scheduling and production publishing are not yet implemented.

## Architecture
- Telegram Bot API for commands, settings and notifications.
- Supabase for database, Edge Functions and private secrets.
- Netlify for the web control panel and future server-side functions.
- OpenAI / Gemini selected through server-side configuration.
- Meta Graph API with explicit Facebook Page authorization.

## Build
- Node.js 20+
- `npm install`
- `npm run build`
- Netlify publish directory: `dist`

## Environment
Browser-safe only: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`.
Server secrets must be stored in Supabase Edge Function Secrets or Netlify secret environment variables.
Never commit secrets or service-role keys.

The existing Netlify project must be linked to this GitHub repository in Netlify project settings before Git-based deployment or Agent Runner can work.
