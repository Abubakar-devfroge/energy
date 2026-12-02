# Energy Auditing Prototype

A prototype **Energy Auditing System** built with [SvelteKit](https://svelte.dev/docs/kit).

Upload your energy data through a form, let the system analyze it, perform an audit, and get
actionable suggestions to optimize energy usage. In its final form the manual upload will be
replaced by data input from sensors.

> **Status:** prototype. Expect the data model and audit logic to change.

## Tech stack

- [SvelteKit](https://svelte.dev/docs/kit) 2 / [Svelte](https://svelte.dev) 5 with TypeScript
- [Vite](https://vite.dev) 7
- [Tailwind CSS](https://tailwindcss.com) 4
- [Supabase](https://supabase.com) for authentication and data
- [bits-ui](https://bits-ui.com) and Tailwind-based UI primitives
- Prettier and ESLint for formatting and linting

## Features

- Landing page introducing the energy auditing workflow
- Email/password sign-up and login backed by Supabase
- Dashboard for uploading energy data and reviewing audit results
- Session handling with automatic token refresh

## Prerequisites

- [Node.js](https://nodejs.org) 20 or newer
- [pnpm](https://pnpm.io) (`npm install -g pnpm`)

## Getting started

Clone the repository and install dependencies:

```sh
git clone https://github.com/Abubakar-devfroge/energy.git
cd energy
pnpm install
```

Create a local environment file from the example and fill in your Supabase credentials:

```sh
cp .env.example .env
```

| Variable                   | Description                              |
| -------------------------- | ---------------------------------------- |
| `VITE_SUPABASE_URL`        | URL of your Supabase project             |
| `VITE_SUPABASE_ANON_KEY`   | Public anon key for your Supabase project |

Start the development server:

```sh
pnpm dev
```

The app is served at <http://localhost:5173>.

## Available scripts

| Command         | Description                                    |
| --------------- | ---------------------------------------------- |
| `pnpm dev`      | Start the development server                   |
| `pnpm build`    | Create a production build                      |
| `pnpm preview`  | Preview the production build locally           |
| `pnpm check`    | Run `svelte-check` type checking               |
| `pnpm lint`     | Check formatting with Prettier and run ESLint  |
| `pnpm format`   | Format the codebase with Prettier              |

## Project structure

```text
src/
├── lib/
│   ├── components/        # Landing page and dashboard components
│   ├── hooks/             # Reusable Svelte hooks
│   ├── supabase/          # Supabase browser client
│   └── utils.ts           # Shared helpers
└── routes/
    ├── +page.svelte       # Landing page
    ├── dashboard/         # Authenticated dashboard
    ├── login/             # Login page
    ├── signup/            # Sign-up page
    └── logout/            # Logout endpoint
```

## Building for production

```sh
pnpm build
pnpm preview
```

The project includes `@sveltejs/adapter-auto`. To deploy to a specific platform, install and
configure the matching [SvelteKit adapter](https://svelte.dev/docs/kit/adapters); an adapter for
Vercel (`@sveltejs/adapter-vercel`) is already listed in `devDependencies`.
