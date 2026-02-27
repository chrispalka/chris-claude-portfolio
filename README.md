# Chris Claude Portfolio

Personal portfolio showcasing my developer skills — a curated space to explore projects, experience, and the craft behind the code.

## Tech Stack

- [Vite](https://vitejs.dev/) — lightning-fast build tooling
- [React 19](https://react.dev/) + TypeScript — component-driven UI with full type safety
- [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/) — consistent code quality and formatting
- [pnpm](https://pnpm.io/) — fast, disk-efficient package management

## SEO & Metadata

This project uses **React 19's native document metadata support** — no `react-helmet` needed.
Render `<title>`, `<meta>`, and `<link>` tags directly inside any component and React hoists
them to `<head>` automatically, compatible with both CSR and SSR:

```tsx
export default function HomePage() {
  return (
    <>
      <title>Chris Claude – Portfolio</title>
      <meta name="description" content="Personal portfolio showcasing my developer skills" />
      <main>...</main>
    </>
  )
}
```

## Getting Started

```bash
pnpm install
pnpm dev
```

## Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start dev server |
| `pnpm build` | Production build |
| `pnpm preview` | Preview production build |
| `pnpm lint` | Run ESLint |
| `pnpm format` | Format with Prettier |
| `pnpm format:check` | Check formatting |

## Project Structure

```
src/
├── components/   # Reusable UI components
├── pages/        # Route-level page components
└── hooks/        # Custom React hooks
```
