# Collab Docs

Google Docs–style collaborative editor I built as a take-home. Create rich documents, upload Markdown, share by email with viewer/editor roles, and autosave to Postgres.

**Live:** https://collab-docs-rosy.vercel.app

![Demo preview](docs/demo/collab-docs-preview.gif)

## How to run

```bash
npm install
cp .env.example .env
# Set DATABASE_URL and AUTH_SECRET

npm run db:setup   # migrate + seed sample data (see prisma/seed.ts)
npm run dev
```

Open http://localhost:3000 and create an account. Locally, `npm run db:setup` also seeds a sample document for exploring share and viewer roles.

| Script | Purpose |
| --- | --- |
| `npm run dev` | Dev server |
| `npm run build` | Production build |
| `npm run db:setup` | Migrate + seed |
| `npm test` | Vitest unit tests |
| `npm run lint` / `npm run typecheck` | Quality checks |

## Stack

Next.js 15 · TypeScript · Tailwind CSS 4 · TipTap · Prisma · PostgreSQL · bcrypt + jose sessions · Vitest · GitHub Actions

## Tests

```bash
npm test
```

Covers document permission resolution and markdown / upload validation.

## License

MIT
