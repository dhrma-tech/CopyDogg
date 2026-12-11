<p align="center">
  <a href="https://copy-dogg.vercel.app">
    <img src="docs/readme/hero.webp" alt="CopyDogg: the word CopyDogg and the line Posts that sound like you, not like a press release, next to a screenshot of the landing page with a live writing demo." width="100%">
  </a>
</p>

<h1 align="center">CopyDogg</h1>

<p align="center">
  <b>Posts that sound like you, not like a press release.</b><br>
  <a href="https://copy-dogg.vercel.app"><b>Open CopyDogg →</b></a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a>
</p>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-0b6b4f?style=flat-square&labelColor=1f1d17">
  <img alt="Claude or Gemini" src="https://img.shields.io/badge/AI-Claude_or_Gemini-0b6b4f?style=flat-square&labelColor=1f1d17">
  <img alt="Self-hosted, single user" src="https://img.shields.io/badge/self--hosted-single_user-0b6b4f?style=flat-square&labelColor=1f1d17">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-8a8f98?style=flat-square"></a>
</p>

<!-- product-summary:start -->
CopyDogg is an open-source writing tool that learns how you write. You show it your voice once (the platforms you post on, a few old posts, and one boring post rewritten your way), then type an idea in a few words and get **2 to 3** posts, replies or emails that already sound like you. It runs on your own machine with your own Claude or Gemini key, and works in a demo mode with no key and no account.
<!-- product-summary:end -->

![CopyDogg: the landing page with the headline Posts that sound like you. Not like a press release., buttons to get it on GitHub, and a writing demo below.](docs/readme/screenshot-main.webp)

## What it does

| Feature | What you get |
| --- | --- |
| **Voice profile** | Built from your own posts in about five minutes, with tone dials, hard rules and per-platform notes. |
| **Five modes** | Write, Reply, Rewrite, Notes (meeting notes into a recap) and Check (how a message will come across). |
| **Formats** | X, LinkedIn, Instagram, Threads, Reddit, newsletters, email, text messages and work chat, plus threads and Instagram carousels. |
| **Quick tweaks** | Shorter, warmer, more direct, funnier, regenerate, or remix for another platform. |
| **Several voices** | "Work me", "Friends me", each with its own tone and platforms, plus contacts ("write to my boss"), templates, snippets and a words list. |
| **Library** | Saved posts with search, daily backups, data export and reset. |
| **Extras** | Optional voice input (off by default), light and dark mode, installable as its own app window, and an optional browser side-panel extension. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-onboarding.webp" alt="Voice setup: the first-run screen where you pick platforms and paste a few of your posts."></td>
    <td width="50%"><img src="docs/readme/screenshot-writing.webp" alt="Writing screen: an idea typed in a few words with three generated posts beside it."></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-library.webp" alt="Library: saved posts in a searchable list."></td>
    <td width="50%"><img src="docs/readme/screenshot-profile.webp" alt="Voice profile: tone dials, hard rules and per-platform notes."></td>
  </tr>
</table>

## Run locally

Needs Node.js 20.9 or newer. No key or account is needed for the demo.

```bash
git clone https://github.com/dhrma-tech/CopyDogg.git
cd CopyDogg
npm install
npm run dev
```

Then open http://localhost:3000.

With no API key set, CopyDogg runs in **demo mode**: every screen works and saves normally (voice setup `/onboarding`, writing `/app`, library `/app/library`, profile `/app/profile`, settings `/app/settings`), and only the AI is replaced with placeholder text. Demo data is saved to `data/copydogg.json` on your computer.

For real posts, get a [Claude](https://platform.claude.com/settings/keys) key (paid API credit) or a [Gemini](https://aistudio.google.com/apikey) key (has a free tier), then:

```bash
cp .env.example .env.local      # Windows cmd: copy .env.example .env.local
# paste your key into ANTHROPIC_API_KEY or GEMINI_API_KEY, save, restart npm run dev
```

Settings shows which provider is writing your posts. Slower step-by-step instructions and troubleshooting are in [docs/SETUP.md](docs/SETUP.md).

| Variable | Required | What it does |
| --- | --- | --- |
| `ANTHROPIC_API_KEY` | One key for real posts | Your Claude API key. Usage is billed to your Anthropic account. |
| `GEMINI_API_KEY` | One key for real posts | Your Gemini API key from Google AI Studio. Leave both keys empty for demo mode. |
| `AI_PROVIDER` | No | `claude` or `gemini`. Only needed when both keys are set; Claude wins otherwise. |
| `GEMINI_MODEL` | No | Gemini model name. Defaults to `gemini-flash-latest`. |
| `COPYDOGG_PASSWORD` | No | Asks for this password once per device. Set it if anyone else can reach your copy. |
| `COPYDOGG_TRUST_PROXY` | No | Set to `1` only behind a reverse proxy you control, so rate limits use the real client IP. |
| `COPYDOGG_DATA_DIR` | No | Where the data file lives. Defaults to `./data`. |
| `COPYDOGG_SITE_ONLY` | No | Public intro website only: serves the landing page alone. **Never set it on a copy you use.** |

<details>
<summary>All commands</summary>

```bash
npm install
npm run dev
npm run lint
npx tsc --noEmit
npm run build
npm start
```

</details>

## How it works

1. You pick the platforms you post on and paste a few of your posts.
2. You rewrite one deliberately bland post your way.
3. The AI reads those samples and drafts your voice profile: tone dials, hard rules and per-platform notes.
4. You tweak the profile until it feels right.
5. On the writing screen, you pick a platform and type an idea in a few words.
6. CopyDogg builds a prompt from your voice profile plus your idea ([`lib/claude.ts`](lib/claude.ts)), sends it to Claude or Gemini ([`lib/llm.ts`](lib/llm.ts)) and streams 2 to 3 versions back.
7. Posts you like, edit or save teach it more about your voice over time.

| Layer | Tech |
| --- | --- |
| App | Next.js 16 (App Router), React, TypeScript, Tailwind CSS v4 |
| AI | Claude via the official `@anthropic-ai/sdk`, or Gemini via its REST API |
| Data | No database: one JSON file, read and written through [`lib/store.ts`](lib/store.ts) |
| Request checks | [`proxy.ts`](proxy.ts): localhost, password gate, website mode |

<details>
<summary>Folder structure</summary>

```text
CopyDogg/
├── app/                     Next.js pages and API routes
│   ├── api/                 server routes (generate, voice setup, tone check, export)
│   ├── app/                 the main app: writing screen, library, profile, settings
│   ├── onboarding/          first-run voice setup
│   ├── unlock/              password gate screen
│   └── page.tsx             landing page
├── components/              UI components and the landing page (ui/ holds design-system primitives)
├── lib/                     claude.ts (prompts), llm.ts (provider calls), store.ts (JSON data file)
├── docs/                    setup guide, roadmap, privacy, checklists, design system, screenshots
├── extension/               optional browser side-panel extension
├── public/                  static files (signature, intro video)
├── .github/                 contributing, security, code of conduct, CI, templates
└── proxy.ts                 request checks
```

Files to know: `docs/design-system.md` (colors, type and components), `docs/product-plan.md` (the full feature spec), `.env.example` (environment template), `.github/SECURITY.md`, `.github/CONTRIBUTING.md`.

</details>

## Privacy and security

CopyDogg stores everything in one file on your computer: your voice profile, tone dials and rules, every post you generate, edit or save, and your contacts, templates, snippets and ideas.

What leaves your machine:

- The prompt sent to your AI provider (Claude or Gemini): your voice profile, your idea or pasted text, and a few posts you liked.
- Your voice, only if you turn on voice input: your browser's speech service hears what you dictate.
- Nothing else: no analytics, telemetry or crash reporting. Details in [docs/PRIVACY.md](docs/PRIVACY.md).

Security model, suited to a single-user tool:

- **Localhost only by default:** the app refuses requests from other host names unless a password is set.
- **Cross-site write protection:** writes from other websites are rejected.
- **Optional password gate:** signed, expiring cookie with a scrypt-stretched key.
- **Rate limiting:** on unlocking and on every route that calls the AI.
- **Server-side API keys:** keys are read only on the server, never sent to the browser.

Never commit `.env.local` or the `data/` folder, and never prefix an API key with `NEXT_PUBLIC_`. Before your copy is reachable from anywhere other than `localhost`: set a strong `COPYDOGG_PASSWORD`, serve it over HTTPS, use an API key with a spending limit, point `COPYDOGG_DATA_DIR` at a disk you back up, and do not use a serverless host. Anyone who can reach an unprotected copy can generate posts on your API key and read your saved posts. Read [SECURITY.md](.github/SECURITY.md) and [PRODUCTION_CHECKLIST.md](docs/PRODUCTION_CHECKLIST.md) first.

## Limits

- **Single user:** one data file per install, no accounts or user separation. Do not host it for other people or on your API key for others.
- **Hosting:** needs a persistent disk. Serverless hosts (Vercel, Netlify Functions) reset their filesystem, so they can only run the landing page; the live link above is that landing page.
- **Testing:** no automated test suite yet. Type-checking, linting and a production build run in CI on every pull request; the rest is checked by hand.
- **Rate limiting:** in-memory and per process; resets on restart.
- **Prompt injection:** pasted text is fenced as content, but that is not a hard guarantee.
- **Voice input:** depends on the browser's speech recognition; Firefox does not support it.
- **Offline:** no offline functionality; it needs the local server running.

Status: a personal tool, stable for single-user use on your laptop or a home server or VPS you control (with a password). What is planned next is in [docs/ROADMAP.md](docs/ROADMAP.md). Contributions are welcome; read [CONTRIBUTING.md](.github/CONTRIBUTING.md).

## Credits

Built by **Dharmaraj Aparadh** ([@dhrma-tech](https://github.com/dhrma-tech)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/signature-cream.svg">
  <img src="docs/assets/signature-ink.svg" alt="Signature of Dharmaraj Aparadh" width="260">
</picture>

## License

MIT. See [LICENSE](LICENSE).
