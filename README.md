# HireOrFire

## Requirements
- Node.js 22 or newer
- Free Groq API key (console.groq.com/keys)
- Free Cloudflare account

## Run locally
1. `npm install`
2. Copy `.dev.vars.example` to `.dev.vars` and put your key in it
3. `npm run dev` then open http://localhost:8787

(Opening index.html directly will not work.)

## Deploy
1. `npx wrangler login`
2. `npm run deploy`
3. `npx wrangler secret put GROQ_API_KEY`

## Where to edit
- Colours: public/style.css (:root)
- Page text: public/index.html; messages: top of public/script.js
- Review style, scoring, rate limits: src/worker.js
  (if you change CATEGORIES, update CATEGORY_NAMES in script.js too)

## Security
- Never share or commit `.dev.vars`
- If the key leaks, delete it in the Groq console and create a new one
