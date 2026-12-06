<p align="center">
  <img src="public/logo192.png" width="72" height="72" alt="" />
</p>

<h1 align="center">Project Zap</h1>

<p align="center">
  <strong>A full-stack React starter that works on the first run.</strong>
</p>

<p align="center">
  <a href="https://github.com/Stoffbergie/project-zap/actions/workflows/ci.yml"><img src="https://github.com/Stoffbergie/project-zap/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-171717" alt="MIT license" /></a>
</p>

<p align="center">
  <a href="#start-building">Get started</a> ·
  <a href="#everyday-commands">Commands</a> ·
  <a href="#deploy">Deploy</a> ·
  <a href="https://zap.stoff.dev">Website</a> ·
  <a href="CLAUDE.md">For agents</a>
</p>

---

## Start building

You need [Bun](https://bun.sh), a [Convex](https://convex.dev) account and a [WorkOS](https://workos.com) account. Both have free tiers.

```sh
git clone https://github.com/Stoffbergie/project-zap.git my-app
cd my-app
bun install
bunx convex dev
```

`bunx convex dev` logs you in, creates a Convex project, writes `CONVEX_DEPLOYMENT` and `VITE_CONVEX_URL` into `.env.local` and keeps your functions in sync. Leave it running.

Copy the WorkOS block from `.env.example` into `.env.local` and fill it in (see [Connect WorkOS](#connect-workos)), then start the app in a second terminal:

```sh
bun dev
```

Open [localhost:3000](http://localhost:3000). The landing page and its live demo work straight away; signing in needs the WorkOS setup below.

**What you get.** [TanStack Start](https://tanstack.com/start) with React 19 and the React Compiler, [Convex](https://convex.dev) for a real-time database, [WorkOS AuthKit](https://workos.com/authkit) for sign-in, and [shadcn/ui](https://ui.shadcn.com) on Tailwind 4. The signed-in app has a dashboard, todos and settings, built twice: a desktop product with a sidebar and a mobile product with bottom navigation, sharing the same data hooks.

## Connect WorkOS

| Variable | Where it goes | Value |
| --- | --- | --- |
| `WORKOS_CLIENT_ID` | `.env.local` and the Convex dashboard | WorkOS → API Keys → Client ID |
| `WORKOS_API_KEY` | `.env.local` | WorkOS → API Keys → Secret key |
| `WORKOS_REDIRECT_URI` | `.env.local` | `http://localhost:3000/api/auth/callback` |
| `WORKOS_COOKIE_PASSWORD` | `.env.local` | At least 32 characters: `openssl rand -base64 24` |

In the WorkOS dashboard, set up AuthKit and add `http://localhost:3000/api/auth/callback` as a redirect URI. In the [Convex dashboard](https://dashboard.convex.dev), add `WORKOS_CLIENT_ID` under Settings → Environment Variables; Convex uses it to check the tokens WorkOS issues (see `convex/auth.config.ts`).

**Signed in but every query says unauthenticated?** `WORKOS_CLIENT_ID` is missing from the Convex deployment, or it doesn't match the one in `.env.local`.

## Everyday commands

| What you want | Command |
| --- | --- |
| Run the app | `bun dev` |
| Sync Convex functions and types | `bunx convex dev` |
| Build for production | `bun run build` |
| Type check | `bun run typecheck` |
| Lint and format, fixing what it can | `bun run check` |
| React Doctor (bugs, security, accessibility) | `bun run doctor` |
| Run tests | `bun run test` |
| Add a shadcn/ui component | `bunx shadcn@latest add dialog` |

`bun build` is Bun's own bundler, not this project's build; use `bun run build`. A pre-commit hook runs Biome on staged files and the type check. CI runs lint, React Doctor, the type check and a production build on every pull request.

## Deploy

The app deploys to Vercel; Nitro detects Vercel and builds for it.

1. In Convex, open the production deployment and create a deploy key under Settings → Deploy Keys. Add `WORKOS_CLIENT_ID` to that deployment's environment variables too.
2. Import the repository in Vercel and set the build command to `bunx convex deploy --cmd 'bun run build'`. This pushes your Convex functions and builds the app against the production deployment.
3. Add these environment variables in Vercel: `CONVEX_DEPLOY_KEY`, `WORKOS_CLIENT_ID`, `WORKOS_API_KEY`, `WORKOS_COOKIE_PASSWORD`, and `WORKOS_REDIRECT_URI` set to `https://<your-domain>/api/auth/callback`.
4. Add the same callback URL as a redirect URI in WorkOS.

## Find your way around

<details>
<summary><strong>Project layout</strong></summary>

```
src/
├── routes/            File-based routes
│   ├── index.tsx      Landing page, server-rendered
│   ├── _app.tsx       Signed-in layout: auth guard, desktop or mobile shell
│   ├── _app/          Dashboard, todos, components, settings
│   └── api/auth/      WorkOS callback
├── desktop/           Desktop product: layouts, pages, components
├── mobile/            Mobile product: layouts, pages, components
├── shared/            Data hooks and helpers both products use
├── components/        shadcn/ui primitives, landing page, shared features
└── integrations/      Convex client wired to WorkOS

convex/
├── schema.ts          Tables and indexes
├── auth.config.ts     WorkOS token validation
├── todos.ts           Todos and attachments
├── users.ts           User sync from WorkOS
├── preferences.ts     User preferences
├── demoGrid.ts        The landing page's live demo
├── crons.ts           Resets the demo and clears old demo todos
└── lib/               Auth helpers, validators, errors
```

Platform detection happens once, in the route files under `src/routes/_app/`: each route picks the desktop or mobile page, and both read their data from the same hook in `src/shared/`. [CLAUDE.md](CLAUDE.md) has the conventions in full.

</details>

<details>
<summary><strong>How sign-in works</strong></summary>

Sign In sends the browser to WorkOS's hosted page. WorkOS redirects back to `/api/auth/callback`, which sets an encrypted session cookie. The Convex client asks the app for the WorkOS access token and sends it with every request; Convex checks it against `WORKOS_CLIENT_ID`. Check sign-in state with `useConvexAuth()` from `convex/react`, so the UI only treats someone as signed in once Convex has accepted the token.

</details>

---

<p align="center">
  <a href="https://zap.stoff.dev">zap.stoff.dev</a> ·
  <a href="https://github.com/Stoffbergie/project-zap/issues">Issues</a> ·
  <a href="LICENSE">MIT licensed</a>
</p>
