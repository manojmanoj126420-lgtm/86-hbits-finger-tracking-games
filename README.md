# 86-BIT ARCADE & AIR STUDIO

A single-file HTML/CSS/JavaScript web application featuring real-time 21-landmark hand and finger tracking via MediaPipe Hands (with automatic Mouse/Touch/Spacebar fallback), 6 playable arcade mini-games, and an **Air Canvas 86** gesture drawing studio.

## Project Structure

- `index.html` — Complete application (UI, CRT & 86-bit styles, Web Audio synth, MediaPipe hand tracker, 6 mini-games, and Air Canvas 86).
- `vercel.json` — Static hosting configuration with clean URLs, camera permissions policy, and SPA fallback rewrite.
- `package.json` — Local preview and deployment helper scripts.

## Deploy to Vercel

### Option 1: Vercel CLI
```bash
cd arcade-86
npx vercel --prod
```

### Option 2: GitHub + Vercel Dashboard
1. Push the contents of `arcade-86/` to a GitHub repository.
2. Import the repository into Vercel with **Framework Preset** set to **Other**.
3. Deploy and open your live `https://*.vercel.app` URL.
