# Paymint Beta

Premium UPI rewards app built with React + Vite + Supabase + Framer Motion.

## Stack
- **React 18** — UI
- **Framer Motion 11** — Animations
- **Vite 5** — Build tool
- **Supabase** — Database + Storage
- **Claude API** — OCR for UPI screenshots

## Local Development
```bash
npm install
npm run dev
# Open http://localhost:3000
```

## Deploy to Vercel
1. Push this repo to GitHub
2. Import at vercel.com
3. Framework auto-detected as Vite
4. Click Deploy

No environment variables required.

## Supabase Setup
Run `paymint_schema.sql` in Supabase SQL Editor.
Create a Storage bucket named `screenshots` (private).

## Founder Dashboard
Tap **PAYMINT BETA** wordmark 5 times → Password: **BK11**

## Update App (from phone)
1. Edit `src/App.jsx` directly on GitHub
2. Commit → Vercel auto-redeploys in ~60 seconds
