# RepoReef

> Web frontend for RepoReef — discover open-source projects, request to join teams, and collaborate with developers.

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Language](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Status](https://img.shields.io/badge/status-in_development-yellow)

[![Stars](https://img.shields.io/github/stars/eraygdev/reporeef?style=flat)](https://github.com/eraygdev/reporeef/stargazers)
[![Forks](https://img.shields.io/github/forks/eraygdev/reporeef?style=flat)](https://github.com/eraygdev/reporeef/network/members)
[![Pull Requests](https://img.shields.io/github/issues-pr/eraygdev/reporeef?label=PRs%20open)](https://github.com/eraygdev/reporeef/pulls)
[![Closed PRs](https://img.shields.io/github/issues-pr-closed/eraygdev/reporeef?label=PRs%20closed)](https://github.com/eraygdev/reporeef/pulls?q=is%3Apr+is%3Aclosed)

---

## Overview

RepoReef is the React 19 single-page/SSG frontend for the RepoReef collaboration platform, paired with the Go backend ([reporeef-api](https://github.com/eraygdev/reporeef-api)). It provides project discovery with multi-category filtering and hot ranking, GitHub OAuth onboarding, team join/approval dashboards, and contributor coordination workspaces.

Validation limits are fetched dynamically from `/api/v1/config` (with synced fallback defaults), all forms enforce client-side character/format checks plus submit throttling (`useFormGuard`), and backend error codes are mapped cleanly to localized English and Turkish messages. This updated frontend is currently under active development and not yet deployed.

## Screenshots

### Home

![Home page](docs/screenshots/home.png)

### Project Detail

![Project detail page](docs/screenshots/project-detail.png)

### Dashboard

![User dashboard](docs/screenshots/dashboard.png)

### Mobile

<img src="docs/screenshots/mobile.png" alt="Mobile view" width="320" />

## Architecture

The application builds as a static-first React Router app (`ssr: false` with prerendered home and legal routes), manages global auth, config, language, and toast state via React contexts, and communicates with `reporeef-api` over `/api/v1`.

```text
Browser (React 19 + React Router + Tailwind v4)
  ├── Contexts: ConfigContext (/config) · AuthContext (/auth/me, JWT) · LanguageContext (EN/TR) · ToastProvider
  ├── Local Persistence: token · reporeef:lang · reporeef:scale · reporeef:sort · projectView · createProjectDraft · searchHistory:*
  └── API Client (VITE_API_URL/api/v1) ──▶ reporeef-api (Go + Gin + PostgreSQL)
```

## Features

- **Project Discovery & Command Search** — Supports `hot`, `trending`, `newest`, and `popular` sorting, `⌘K`/`Ctrl+K` command-bar search with 8-item `localStorage` history, `AND`/`OR` multi-category filtering, and normal/compact card layouts.
- **GitHub OAuth & Onboarding Gate** — Handles `/auth/callback` JWT login, 60-second token expiry monitoring, and automatic redirection of non-onboarded accounts to `/onboarding` for username selection.
- **Project Creation, Drafts & Media Preview** — Auto-saves drafts to `createProjectDraft`, normalizes GitHub repo and image URLs, previews GitHub-hosted cover images with a 2 MB `HEAD` size check, and locks contributor capacity (`5/10/20/50`) at creation.
- **Collaboration & Contributors Workspace** — Supports join requests (with optional 300-character premium messages), dashboard approve/reject queues, countdown-protected leave/delete/remove modals, `last_seen_at` activity indicators, and owner-managed WhatsApp group invite links.
- **Bilingual UI, Accessibility & Custom Design System** — Ships a dark-only Tailwind v4 `@theme` token system (`Carter One`, `Inter`, `JetBrains Mono`), `EN`/`TR` i18n (including conditional KVKK legal sections in Turkish), runtime text scaling (`sm`/`md`/`lg`), and focus-trapped modals (`useFocusTrap`).

## Tech Stack

| Layer               | Technology                                                                |
| ------------------- | ------------------------------------------------------------------------- |
| Language            | JavaScript (ES Modules) / TypeScript (`routes.ts`, `entry.client.tsx`)    |
| Framework           | React `^19.2.8`, React Router `^8.4.0` (SSG via `react-router.config.ts`) |
| Styling             | Tailwind CSS `^4.3.3` (`@tailwindcss/vite`, `@theme` tokens)              |
| Build Tool          | Vite `^8.3.0` (`manualChunks` splitting `react-vendor`)                   |
| State & Persistence | React Contexts, Custom Hooks, Browser `localStorage`                      |
| Linting & Release   | ESLint `^10.10.0`, `standard-version`                                     |

## Quick Start

### Prerequisites

- Node.js `18+` and `npm`
- A running instance of [reporeef-api](https://github.com/eraygdev/reporeef-api) (defaults to `http://localhost:8080`)

### Installation

```bash
# Clone
git clone https://github.com/eraygdev/reporeef.git
cd reporeef

# Install dependencies
npm install

# Configure backend API base URL
echo "VITE_API_URL=http://localhost:8080" > .env

# Start development server
npm run dev
```

The app is now running at:

- Web UI: <http://localhost:5173>
- Backend API target: `http://localhost:8080/api/v1`

## Configuration

Frontend environment configuration uses Vite environment variables (`app/utils/api.js`):

| Variable       | Description                                                | Default                 |
| -------------- | ---------------------------------------------------------- | ----------------------- |
| `VITE_API_URL` | Base URL of the `reporeef-api` backend (without `/api/v1`) | `http://localhost:8080` |

## Usage

### Key Application Routes

- `/` — Hero command search, category filters, sort selector, and project feed (`Home.jsx`)
- `/project/:id` & `/project/:id/contributors` — Project details, star/join/leave actions, contributor list, and WhatsApp group link (`Details.jsx`, `Contributors.jsx`)
- `/create-project` & `/project/:id/edit` — Draft-backed project creation and editing (`Create.jsx`, `Edit.jsx`)
- `/dashboard` & `/profile/:username` — Project management, incoming contributor requests, and public profiles (`Dashboard.jsx`, `Profile.jsx`)
- `/settings/*` — Account (`username` with 48h cooldown notice, `bio`), Appearance (`EN`/`TR` language, text scale), Notifications, and Danger Zone (`SettingsLayout.jsx`)
- `/login`, `/register`, `/auth/callback`, `/onboarding` — GitHub OAuth flow and initial username setup

## Project Structure

```text
reporeef/
├── app/
│   ├── components/
│   │   ├── layout/         # Navbar, Sidebar, Footer, CookieBanner, UserSearch, UserDropdown, LanguageSwitcher, Legal
│   │   ├── project/        # ProjectCard, CategoryChips, CategoryPick, ContributorCard, Join/Leave/Remove modals, ImagePreview
│   │   └── ui/             # Avatar, Chip, ConfirmModal, EmptyState, Toast, ViewToggle, SortDropdown, Icons, Skeletons
│   ├── context/            # AuthContext (JWT + /auth/me), ConfigContext (/config limits)
│   ├── hooks/              # useClickOutside, useDebounced, useFocusTrap, useFormGuard, useProjectView, useScale, useSearchHistory
│   ├── i18n/               # LanguageContext and EN/TR translation dictionaries
│   ├── pages/              # auth/, legal/, project/, settings/, user/, NotFound
│   ├── theme/              # Design token JS definitions (tokens.js)
│   ├── utils/              # api.js, color.js, errors.js, format.js, validators.js
│   ├── entry.client.tsx    # Client hydration entrypoint
│   ├── index.css           # Tailwind v4 @theme tokens, animations, custom scrollbar
│   ├── root.jsx            # Document shell, providers, onboarding gate, layout wrapper
│   └── routes.ts           # Route configuration
├── docs/
│   └── screenshots/        # Home, project detail, dashboard, and mobile previews
├── eslint.config.js        # ESLint flat config (React Hooks + React Refresh)
├── package.json            # Dependencies and npm scripts
├── react-router.config.ts  # SSG configuration (ssr: false) and prerender routes
├── vercel.json             # Production CSP/HSTS headers and API/sitemap rewrites
└── vite.config.js          # Vite 8 build configuration and react-vendor chunking
```

## Development

Common scripts from `package.json`:

```bash
npm run dev          # Start React Router development server
npm run build        # Build static/client bundle and prerendered routes
npm run preview      # Preview production Vite build locally
npm run lint         # Run ESLint across the project
npm run release      # Bump version and generate changelog via standard-version
```

## Testing

No automated unit/E2E test suite is configured in the frontend repository yet; code quality is verified via linting and production build checks (while API and validation logic are tested in `reporeef-api`):

```bash
npm run lint         # Check JS/JSX rules and React Hook dependencies
npm run build        # Verify bundling and static prerendering succeed
```

## Deployment

The repository includes a `vercel.json` configuration for static/SPA hosting on Vercel (`ssr: false` in `react-router.config.ts`, prerendering `/`, `/about`, `/privacy`, `/terms`, and `/cookies`):

- Rewrites `/api/*` and `/sitemap.xml` to `https://api.reporeef.com` and falls back SPA routes to `/__spa-fallback.html`.
- Enforces security headers including `Content-Security-Policy` (restricting `connect-src` to `'self'` and `https://api.reporeef.com`, and `img-src` to GitHub raw/avatars), `Strict-Transport-Security`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, and `Permissions-Policy`.
- **Current state:** Configured for deployment alongside `reporeef-api`, not yet deployed.

## Roadmap

- [x] React 19 + React Router + Tailwind v4 design token architecture and SSG prerendering
- [x] GitHub OAuth onboarding gate, project CRUD with draft persistence, and EN/TR i18n
- [x] Contributors workspace with `last_seen_at` activity tracking and WhatsApp invite links
- [ ] Deploy frontend together with `reporeef-api`
- [ ] Implement notification preferences (`/settings/notifications`) and account deletion (`/settings/danger`)
- [ ] Add automated frontend component and E2E tests

## License

MIT License — see [LICENSE](LICENSE) for details.

## Contact

**Eray G.** — [@eraygdev](https://github.com/eraygdev) · [hello@reporeef.com](mailto:hello@reporeef.com) · [GitHub Issues](https://github.com/eraygdev/reporeef/issues)
