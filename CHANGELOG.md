# Changelog

## 1.0.0
- Project restructured into frontend (React + Vite), backend (Express), database, docs, security, infrastructure.
- Accounts with scrypt password hashing, server-side sessions in HttpOnly cookies, CSRF protection, login lockout.
- API keys encrypted at rest (AES-256-GCM); never returned to the browser.
- SSRF protection on provider URLs, request validation (zod), rate limiting, strict CSP and security headers.
- Auto-switching between models by per-minute, per-day and token limits.
