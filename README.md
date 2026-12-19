# NEURIX

An e-ink styled AI chat that routes each message to the right model automatically. Research questions go to one model, reasoning/thinking questions to another, code questions to another — decided by keywords in what you type. Add your own free-tier API keys (or any OpenAI-compatible endpoint) in **Settings**, and NEURIX does the rest.

## Quick start

NEURIX is a single static HTML file — no build step, no server, no install.

```bash
# just open it
open eink-chatbot.html      # macOS
# or double-click it, or drag it into any browser
```

To host it with a shareable link, drag-and-drop the same file onto [Vercel](https://vercel.com), [Netlify](https://netlify.com), or push it to a repo and enable [GitHub Pages](https://pages.github.com).

## Setting up your models

Open **⚙ Settings** and paste in API keys for the built-in providers:

| Slot | Used for | Get a key |
|---|---|---|
| Gemini | Research / "what is" / "look up" | [Google AI Studio](https://aistudio.google.com) |
| Claude | Thinking / reasoning / planning | [Anthropic Console](https://console.anthropic.com) *(see note below)* |
| OpenAI | Code / general | [OpenAI Platform](https://platform.openai.com) |
| Groq | Fast / fallback | [Groq Console](https://console.groq.com) |

You can also add **any OpenAI-compatible endpoint** (OpenRouter, Together, Mistral, Fireworks, a self-hosted model, etc.) under **Custom APIs** — just paste its name, endpoint URL, model name, key, and the keywords that should trigger it.

> **Claude note:** Anthropic's API blocks direct calls from a browser (no CORS), so the Claude route won't work standalone here. It needs a small backend proxy to relay requests — not included in this version.

## How routing works

Every message is checked against a keyword list (custom APIs are checked first, then the built-in routes, falling back to Groq if nothing matches). You can see and edit the active routing table live in Settings → **Routing**.

## Features

- **Auto-routing** between multiple AI providers based on task type
- **Custom API support** for any OpenAI-compatible provider
- **Image & file paste** directly into the message box (vision support via Gemini/OpenAI)
- **In-session chat history** — the ☰ menu archives your current chat and starts a new one; past chats are listed and reopenable until you refresh
- **One-time terms dialog** shown once per device (via local storage), never again after agreeing
- **Light/dark theme** follows your system setting automatically

## Security & privacy, honestly

- No backend, no database — nothing about your chats is sent anywhere except directly to the AI provider you're using
- API keys you paste live only in that browser tab's memory — **not saved**, and cleared on every refresh
- The one-time terms acknowledgment is the only thing stored locally (just a flag, via `localStorage`), so it won't reappear on the same device
- Because this is a static, client-side file, there's no login, no server-side session, and no encryption layer — it's a personal tool, not something to deploy publicly with other people typing their keys into it

## Layout

Single file: `eink-chatbot.html` — all markup, styling, and logic in one place, no dependencies to install.

## Roadmap ideas (not yet built)

- Backend proxy so Claude's route works directly
- Persisted, encrypted key storage (would need a real backend + database, like the fuller architecture sketched in earlier drafts of this README)
- Shareable/exportable chat history

---

Made with ❤️ by **Apoorv** · [github.com/apoorvarshneya](https://github.com/apoorvarshneya)
