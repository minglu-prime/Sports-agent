# U12 备课助手

A chat-style planner for U12 basketball sessions, live at https://sports-agent-seven.vercel.app. Read `docs/HANDOVER.md` first: it has the current state, the open items and the traps.

## Layers

- `public/index.html`: the whole page (UI, prompts, validator, court drawing). Plain JS, no build step.
- `public/i18n.js`: the English interface. The page text is Chinese; this layer translates it in the DOM. A new Chinese text in the page needs an entry here, and `tests/i18n.test.ts` fails until it has one.
- `public/runtime.js`: gives the page `window.claude.use("sample" | "db" | "user")` on top of Supabase and `/api/sample`.
- `api/`, `lib/`: the Vercel Functions. Logic sits in `lib/` with injected dependencies; `api/` only wires real clients.
- `supabase/migrations/`: SQL. Append new files; never edit an applied one.

## Rules

Testing and Git workflow follow the global rules. Project-specific:

1. Before every push: `npm test && npm run lint`, read the result.
2. Merge a PR only after CI is green.
3. The repo is public: nothing from `exports/`.
4. Don't ask the coach for keys. They paste keys into Vercel themselves.
5. The page text is Chinese and plain, like WeChat. No flashy "AI" look.
