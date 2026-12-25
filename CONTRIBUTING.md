# Contributing to NEXUS

Thanks for your interest in contributing! This guide covers local setup, checks, and the pull request workflow.

## Prerequisites

- **Node.js** 22 LTS (or compatible modern version supporting ES modules)
- **npm** (included with Node.js)

## Local Setup

1. Fork the repository and clone your fork:

   ```bash
   git clone https://github.com/<your-username>/ecommerce-store.git
   cd ecommerce-store
   ```

2. Install dependencies:

   ```bash
   npm ci
   ```

3. Start the frontend (Vite) and backend (Express + SQLite) together:

   ```bash
   npm run dev
   ```

   - The backend API listens on `http://localhost:3001` and initializes `backend/database.sqlite` automatically (ignored by Git).
   - Vite serves the React frontend with hot reload.

## Project Structure

- `src/` — React 19 + TypeScript frontend (`App.tsx`, `index.css`, `main.tsx`)
- `public/` — Static product images and icons
- `backend/server.js` — Express 5 + SQLite API server (`/api/products`, `/api/signup`, `/api/login`)
- `vercel.json` — SPA rewrite and HTTP security headers for Vercel deployments

## Checks Before Opening a Pull Request

Run these commands locally to match CI:

```bash
npm run lint
npm run build
node --check backend/server.js
```

## Making Changes

1. Create a descriptive branch from `master`:

   ```bash
   git checkout -b feat/short-description
   ```

2. Keep changes focused and preserve existing code style.
3. Verify `npm run lint`, `npm run build`, and `node --check backend/server.js` pass.
4. Commit with a clear message (e.g., `feat: ...`, `fix: ...`, `docs: ...`).
5. Push your branch and open a pull request against `master`, filling out the PR template.

## Reporting Bugs and Requesting Features

Please use the GitHub issue templates for bug reports and feature requests. Include reproduction steps, expected vs. actual behavior, and relevant error logs when reporting bugs.

## License

By contributing to this repository, you agree that your contributions will be licensed under the [MIT License](LICENSE).
