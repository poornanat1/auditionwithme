# Audition With Me

Rehearse scenes and record self-tapes on the web or iOS. Upload a PDF script, pick your character, and choose voices for the other roles. The app reads their lines aloud and listens for yours to keep the scene moving.

Built with React, Vite, Vercel functions, Supabase, Stripe, and Capacitor. Script parsing uses Claude; speech uses ElevenLabs.

## Run locally

Requires Node 22+ and npm.

```sh
npm install
cp .env.example .env.local
# Fill in .env.local, then:
npm run dev
```

Open http://localhost:5173. The dev server also serves the API.

See [.env.example](.env.example) for configuration and environment file rules. `VITE_BETA_TESTING=false` enables subscriptions; otherwise the app runs in free beta mode.

## Commands

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local app and API |
| `npm run typecheck` | Check TypeScript |
| `npm run lint` | Run ESLint |
| `npm test` | Run checks without paid API calls |
| `npm run build` | Build the website and prerender public pages |
| `npm run ios:local` | Build and sync iOS using the local API on port 3000 (`npm run dev:vercel`) |
| `npm run ios:staging` | Build and sync iOS for staging |
| `npm run ios:prod` | Build and sync iOS for production |

After an iOS sync, open `ios/App/App.xcodeproj` in Xcode to build and run. Deployed iOS builds use `VITE_WEB_ORIGIN` for API requests. Never set `VITE_VERCEL_BYPASS_SECRET` in production: it ships in the client bundle.

See [benchmarks/README.md](benchmarks/README.md) for benchmarks that call paid services, and [package.json](package.json) for all commands.

## Data handling

Scripts, casting, rehearsal state, generated audio, and self-tapes are stored on the device. Supabase stores accounts, consent, subscription status, and take feedback and metrics.

Script text or scanned page images are sent to Anthropic for processing. Dialogue and microphone audio are sent to ElevenLabs for speech generation and recognition; coaching recordings are sent for re-voicing. The app does not retain server copies of that material. Provider retention follows each provider's terms.

## Deployment

Vercel hosts the web app and `api/` functions. `main` is production; `staging` is the protected test deployment. The main repository is `upstream`; `origin` is a personal fork.

Changes to `supabase/migrations/` pushed to `main` trigger the production migration workflow. CI runs type checks, lint, tests, and a build. The pre-commit hook runs lint and type checks.

Account maintenance commands are listed under `ops:*` in `package.json`. They use `.env.development.local` and can affect production. Deletion and purge commands default to a dry run; `ops:set-admin` writes immediately.
