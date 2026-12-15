# Inkwell

An e-ink styled AI chat. Add several free model APIs in **Account · Models**, paste only the model, URL, key and limits, and Inkwell switches to the next model when one hits its usage limit.

## Quick start
```bash
bash scripts/setup.sh      # creates .env with a random ENCRYPTION_KEY and installs everything
npm run dev                # backend :3000, frontend :5173  -> open http://localhost:5173
```
The first account you create becomes the owner (registration then closes unless `ALLOW_REGISTRATION=true`).

Add a model by pasting:
```
name: Groq Llama
model: llama-3.3-70b-versatile
url: https://api.groq.com/openai/v1
key: your-key
limit: 30/min, 1000/day, 100000 tokens/day
```

## Production
```bash
npm run build && NODE_ENV=production npm start     # backend serves frontend/dist
# or: bash scripts/deploy.sh                       # Docker + nginx (TLS)
```

## Layout
`frontend/` React UI · `backend/` Express API · `database/` SQL migrations + schema · `security/` policies · `docs/` guides · `infrastructure/` Docker, nginx, Terraform, monitoring · `scripts/` setup, deploy, backup, healthcheck · `tests/` cross-cutting tests.

## Scripts
`npm run dev` · `npm run build` · `npm start` · `npm test` · `npm run audit` · `npm run backup`

## Security in one paragraph
Passwords use scrypt; sessions are random tokens (stored hashed) in HttpOnly, SameSite=Strict cookies; state-changing calls need a CSRF token and an allowed Origin; API keys are AES-256-GCM encrypted and never sent back to the browser; provider URLs are checked against SSRF; all input is validated; rate limits and login lockout slow brute force; CSP forbids inline scripts. Details in `security/`.
