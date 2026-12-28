# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Portfolio site for Rikesh Niroula (UI/UX designer). It is a single static page built with Next.js 14 (App Router), React 18, TypeScript and Tailwind CSS 3, adapted from another developer's portfolio, which was itself based on shadcn's Taxonomy template. A lot of unused code from both remains.

## Commands

Use Yarn 1 (`yarn.lock`).

```bash
yarn install     # needs Node 18.x; on other versions add --ignore-engines
yarn dev         # contentlayer dev + next dev, http://localhost:3000
yarn build       # contentlayer build && next build
yarn start       # serve the production build
yarn lint        # next lint
npx tsc --noEmit # type check (no script for it)
```

- There is no test suite. Validate with `yarn lint` and `npx tsc --noEmit`; lint currently reports only `<img>` warnings.
- `.nvmrc` says Node 16, but `package.json` `engines` requires 18.x. Follow `engines`.
- `postinstall` runs `prisma generate`. There is no Prisma schema, so its "could not find your Prisma schema" warning is expected.

## Environment

`lib/utils.ts` (home of `cn()`) imports `env.mjs`, which validates variables on load. The app therefore fails without these in `.env.local`, even though Stripe is not used; placeholder values work:

```
NEXT_PUBLIC_APP_URL=http://localhost:3000
STRIPE_API_KEY=x
STRIPE_WEBHOOK_SECRET=x
```

The other variables in `.env.example` belong to unused template features.

## Architecture

- `app/(home)/page.tsx` is the whole site. It composes the sections from `components/Home/` and also contains the stats, bio (`#info`), tools (`#tools`), contact and copyright sections inline. The tools list is the `favTools` array at the bottom of the file.
- `app/layout.tsx` holds fonts, metadata, JSON-LD and the theme provider (dark by default, system theme disabled).
- `components/Home/SectionBento.tsx` has the social and resume links; `SectionListOfProjects.tsx` has the project cards, hardcoded in JSX.
- `components/ui/` contains shadcn/ui primitives (Radix + `cva`). Brand icons are in `components/Icons/`.
- `config/site.ts` holds the site name, description, URL and links used by the metadata.
- Theme colors are HSL CSS variables in `styles/globals.css`, mapped in `tailwind.config.js`. Home sections often use literal hex colors instead.

`page.tsx` embeds a very long base64 image in `FlagNp`. Search it or read line ranges rather than the whole file.

### Not wired up

Check that something is actually used before editing it or building on it:

- **MDX content**: Contentlayer compiles `content/`, but no route imports `contentlayer/generated`. Editing `content/projects/*.mdx` does not change the site; edit `SectionListOfProjects.tsx`.
- **Auth**: `middleware.ts` guards `/dashboard`, `/editor`, `/login` and `/register`, none of which exist.
- **Directus**: `services/posts.ts` and `lib/api.ts` (`API_URL`, `API_TOKEN`) are not called.
- **Stripe** (`lib/stripe.ts`), `components/site-footer.tsx` and `components/Home/SectionOpenSource.tsx` are unused.

### Previous owner's details

Metadata, JSON-LD, icons and the keywords in `app/layout.tsx`, plus `config/site.ts`, `public/site.webmanifest`, `README.md` and `content/`, still contain the previous owner's (Richard Vinueza / darkpixl.com) name, domain or links. Do not copy these into new code, and ask for the correct values instead of guessing them.

## Conventions

- Prettier: no semicolons, double quotes, 2 spaces, LF, sorted imports. The pre-commit hook runs `pretty-quick --staged`.
- ESLint treats out-of-order Tailwind classes as an error (`tailwindcss/classnames-order`), including inside `cn()`.
- Import with the `@/` alias, which maps to the repo root.
- Commitlint enforces Conventional Commits (`feat: ...`, `fix: ...`) through a commit-msg hook. Older commits do not follow it. There is no `prepare` script, so the hooks run only after `npx husky install`.
- Images live in `public/images/`. Remote image hosts must be added to `next.config.js`.
