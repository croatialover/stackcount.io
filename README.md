# stackCount

Finance tracker for small companies: income, expenses and profit per company, plus an Analyze button that sends the last 90 days of transactions to GPT and returns insights.

Live: https://stackcount-io.vercel.app

Next.js 15 · Prisma + Postgres (Neon) · NextAuth (Google + email) · OpenAI · Stripe · Resend · Vercel

## Run locally

```bash
pnpm install
pnpm dev
```

Env vars: `DATABASE_URL`, `NEXTAUTH_URL`, `NEXTAUTH_SECRET`, `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET`, `OPENAI_API_KEY`, `RESEND_API_KEY`, `CONTACT_EMAIL`.
