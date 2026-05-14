# Campus Emprende Frontend

Frontend SPA for Campus Emprende, built with React and Vite.

## Stack

- React 19
- Vite 8
- Redux Toolkit
- React Router DOM
- Axios
- Tailwind CSS
- shadcn/ui
- Radix UI
- Vitest + Testing Library

## Local setup

Create a local `.env` file from `.env.example`:

```env
VITE_API_BASE_URL=http://localhost:8080
```

Install dependencies and start the development server:

```bash
pnpm install
pnpm dev
```

## Available scripts

- `pnpm dev`
- `pnpm build`
- `pnpm lint`
- `pnpm preview`
- `pnpm test`
- `pnpm test:watch`
- `pnpm test:coverage`

## Notes

- The API base URL is centralized in `src/api/client.js`.
- Protected routes and auth-dependent flows are covered by a small Vitest baseline.
- The current repository still carries inherited lint warnings from the original project base. They do not block CI, but they remain part of the known cleanup backlog.
