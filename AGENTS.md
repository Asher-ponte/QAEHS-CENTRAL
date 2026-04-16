# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

QAEHS Central is a Next.js 15 (App Router) web application serving as a centralized hub for safety and quality management apps. It uses TypeScript, Tailwind CSS, shadcn/ui components, and stores announcements in browser `localStorage` (no backend database).

### Development commands

See `package.json` scripts:
- `npm run dev` — starts the Next.js dev server (default port 3000)
- `npm run build` — production build (static export for GitHub Pages)

### Important caveats

- **Dual Next.js configs:** Both `next.config.js` (GitHub Pages static export with `output: 'export'` and `basePath: '/QAEHS-CENTRAL'`) and `next.config.ts` (App Hosting, no basePath) exist. In dev mode, `next.config.js` takes precedence — so the app is served at `http://localhost:3000/QAEHS-CENTRAL`, not at the root.
- **No ESLint config:** ESLint is not configured in the project. `eslint: { ignoreDuringBuilds: true }` is set in `next.config.ts`. Running `npx next lint` will prompt for interactive setup (avoid in CI/automation).
- **No test framework:** There are no test scripts or test files in the project.
- **AI feature requires API key:** The Smart Safety Tips feature uses Genkit with Google Gemini. Set `GOOGLE_GENAI_API_KEY` in a `.env` file to use this feature. The rest of the app works without it.
- **Firebase SDK unused:** `firebase` is listed as a dependency but not imported in source code.
- **Port conflicts:** When restarting the dev server, ensure the previous process on port 3000 is fully terminated before restarting, or Next.js will auto-select a different port.
