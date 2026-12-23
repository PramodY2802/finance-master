# Finance Master

Income and expense tracker with categories and a dashboard.

## Features

- Sign-in with refresh tokens and password reset
- Add, edit and delete income, expenses and categories
- Dashboard with totals and charts
- Audit log

## Tech

React 18, TypeScript, Vite, Tailwind CSS, Recharts, Express 5, PostgreSQL, Drizzle ORM, Vitest

## Run it

Set `DATABASE_URL` (PostgreSQL) and `SESSION_SECRET` in `.env`, then:

```bash
npm install
npm run db:push
npm run dev
```

Run the tests with `npm test`.
