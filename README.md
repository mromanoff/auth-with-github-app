# GitHub OAuth with Next.js and NextAuth.js v5

Sign in with GitHub, keep the session in a signed JWT cookie, and protect routes on the server. A small, focused reference for the auth setup most Next.js apps need.

**Live demo:** [auth-with-github-app.vercel.app](https://auth-with-github-app.vercel.app)

![Next.js](https://img.shields.io/badge/Next.js-16-black) ![React](https://img.shields.io/badge/React-19-61dafb) ![NextAuth.js](https://img.shields.io/badge/NextAuth.js-v5-purple) ![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-38bdf8)

![Sign-in page](docs/screenshot.png)

## What it shows

- **GitHub OAuth sign-in** through NextAuth.js (Auth.js) v5 with the GitHub provider
- **JWT session strategy**: no database; the session lives in an encrypted, HTTP-only cookie
- **Route protection in two layers**:
  - `middleware.ts` redirects signed-out visitors away from `/dashboard` before the page renders
  - the dashboard server component calls `auth()` again and redirects if there is no session
- **Server and client session access**: `auth()` in server components, `useSession()` in client components through a `SessionProvider`
- **Vercel-ready**: `trustHost: true` so callback URLs work on preview and production domains

## How it fits together

```
src/
├── auth.ts                          NextAuth config: GitHub provider, JWT sessions
├── app/
│   ├── api/auth/[...nextauth]/      Auth.js route handlers (GET/POST)
│   ├── page.tsx                     Public home: sign-in / signed-in state
│   └── dashboard/page.tsx           Protected page: profile + raw session JSON
└── components/                      LoginButton, LogoutButton, UserProfile, SessionProvider
middleware.ts                        Protects /dashboard at the edge
```

## Run it locally

1. Create a GitHub OAuth app (GitHub → Settings → Developer settings → OAuth Apps) with the callback URL `http://localhost:3000/api/auth/callback/github`.
2. Add a `.env.local` file:
   ```env
   AUTH_SECRET=        # generate with: npx auth secret
   AUTH_GITHUB_ID=     # OAuth app client ID
   AUTH_GITHUB_SECRET= # OAuth app client secret
   ```
3. Install and start:
   ```bash
   pnpm install
   pnpm dev
   ```
4. Open [http://localhost:3000](http://localhost:3000).

## Deploy

Import the repo in Vercel and add the same three variables in **Project → Settings → Environment Variables**. Then add your production callback URL (`https://<your-domain>/api/auth/callback/github`) to the GitHub OAuth app.

---

Built by [Michael Romanoff](https://github.com/mromanoff).
