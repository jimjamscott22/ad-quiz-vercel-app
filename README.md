# Domain//Quest

Domain//Quest is a browser-based IT practice quiz covering Active Directory, networking, PowerShell, security, Windows Server, Linux, and cloud fundamentals. Each submitted answer shows an explanation and, where available, an example command. The app displays commands for reference; it does not run them.

## Quiz modes

- **Standard** — Practice all topics or choose a specific topic.
- **AD Gauntlet** — Focus on intermediate and advanced Active Directory questions.
- **Command Line** — Practice questions that include an example command.
- **Hard Mode** — Practice intermediate and advanced questions across all topics.

No account, database, or environment variables are required to take the quiz. Scores and progress reset when you reload the page.

## Run locally

You’ll need Node.js 20.9 or later and pnpm 12.3.4 (the version pinned in [`package.json`](package.json)).

```bash
git clone https://github.com/jimjamscott22/ad-quiz-vercel-app.git
cd ad-quiz-vercel-app
pnpm install --frozen-lockfile
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. To run the production build locally, use `pnpm build` followed by `pnpm start`.

## Project structure

The app uses Next.js (App Router), React, TypeScript, Tailwind CSS, and shadcn/ui.

- [`app/page.tsx`](app/page.tsx) — Question bank, quiz modes, scoring, and the quiz interface.
- [`app/layout.tsx`](app/layout.tsx) — Site metadata, fonts, and production analytics.
- [`app/globals.css`](app/globals.css) — Global styles and theme tokens.

To add a question, edit the `questions` array in `app/page.tsx`. Use a unique ID, set `correct` to the zero-based index of the correct answer, and include an explanation. The `command` field is optional.
