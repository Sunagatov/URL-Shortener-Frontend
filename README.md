<div align="center">
  <h1>URL Shortener Frontend</h1>
  <p><strong>🔗 Explore the standalone React client for creating short links and managing an account.</strong></p>
  <p>
    <a href="https://zuf.uk/">🌐 Open zuf.uk</a> ·
    <a href="#main-routes">🗺️ Routes</a> ·
    <a href="#local-development">🚀 Local setup</a> ·
    <a href="#testing">🧪 Testing</a> ·
    <a href="https://t.me/zufarexplained">💬 Community</a>
  </p>
  <p>
    <a href="package.json"><img alt="React" src="https://img.shields.io/badge/React-106C70?style=flat-square"></a>
    <a href="tsconfig.json"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-245CA6?style=flat-square"></a>
  </p>
  <p>
    <a href="https://buymeacoffee.com/lucky_1uck">
      <img src="https://img.shields.io/badge/Support_the_project-FFDD00?style=for-the-badge&amp;logo=buymeacoffee&amp;logoColor=black" alt="Support the project" width="260" height="40">
    </a>
  </p>
</div>

> 📌 **Legacy client.** Active frontend development has moved to the [URL Shortener monorepo](https://github.com/Sunagatov/URL-Shortener/tree/development/frontend). Use its [issue tracker](https://github.com/Sunagatov/URL-Shortener/issues) for current behaviour.

## 🧭 Follow a saved link

Start at `/` to see the public form. After signing in, open `/account/url-mappings` and choose a link. The details route uses `:urlHash` to identify the saved mapping.

Compare the [browser tests](e2e) with the [client source](src). For the maintained version, see the [current frontend guide](https://github.com/Sunagatov/URL-Shortener/blob/development/frontend/README.md).

## What this project is

URL Shortener Frontend is a React + TypeScript single-page application for the URL Shortener platform.

It allows users to:

- create shortened URLs
- sign up and sign in with email/password
- browse and manage their own URL mappings
- view URL details
- use authenticated account pages protected by route guards
- run unit, component, and Playwright E2E tests in a modern Vite-based setup

This project communicates with the URL Shortener backend via REST API.

---

## Tech stack

| Category               | Technology                |
| ---------------------- | ------------------------- |
| Language               | TypeScript 5              |
| Framework              | React 19                  |
| Routing                | React Router 7            |
| Forms and Validation   | React Hook Form 7 + Zod 4 |
| HTTP                   | Axios                     |
| Styling                | Tailwind CSS 3            |
| Icons                  | React Icons               |
| Build Tool             | Vite 8                    |
| Unit / Component Tests | Vitest + Testing Library  |
| E2E Tests              | Playwright                |

---

## Main routes

| Route                            | Purpose                           | Auth Required |
| -------------------------------- | --------------------------------- | ------------- |
| `/`                              | Public URL shortener landing page | No            |
| `/signin`                        | Sign-in page                      | No            |
| `/signup`                        | Sign-up page                      | No            |
| `/account/dashboard`             | Dashboard                         | Yes           |
| `/account/profile`               | User profile                      | Yes           |
| `/account/security`              | Security settings                 | Yes           |
| `/account/url-mappings`          | User URL list                     | Yes           |
| `/account/url-mappings/:urlHash` | URL details page                  | Yes           |

---

## Features

| Feature                  | Status          | Notes                                                     |
| ------------------------ | --------------- | --------------------------------------------------------- |
| Email/password sign up   | Implemented     | Client-side validation via Zod                            |
| Email/password sign in   | Implemented     | Token-based authentication flow                           |
| Protected account routes | Implemented     | `/account/*` routes are guarded                           |
| URL shortening           | Implemented     | Public home page supports shortening                      |
| User URL list            | Implemented     | Pagination and deletion flow                              |
| URL details page         | Implemented     | Uses canonical `expiresAt` field                          |
| Token refresh flow       | Implemented     | Axios-based refresh handling                              |
| Docker production image  | Implemented     | Nginx serves built assets                                 |
| Google/GitHub auth       | Not implemented | Buttons are intentionally disabled and marked coming soon |

---

## Project structure

```text
src/
├── components/      # Reusable UI and page-level components
├── constants/       # Routes, API paths, validation constants
├── context/         # Auth context
├── hooks/           # Custom hooks
├── layouts/         # App layout
├── services/        # API service layer and auth service
├── test/            # Vitest setup
├── types/           # Shared TypeScript models
└── utils/           # Validation and storage helpers

e2e/                 # Playwright tests
```

---

## Requirements

- Node.js 22.12+ in the 22.x line to match the Docker builder
- npm
- URL Shortener backend running and reachable

---

## Environment variables

Create a `.env` file in the project root:

```bash
REACT_APP_BACKEND_REST_API_URL=http://localhost:8080
```

### Required variables

| Variable                         | Required | Description                      |
| -------------------------------- | -------- | -------------------------------- |
| `REACT_APP_BACKEND_REST_API_URL` | Yes      | Base URL of the backend REST API |

Never commit real environment values.

---

## Local development

```bash
git clone https://github.com/Sunagatov/URL-Shortener-Frontend.git
cd URL-Shortener-Frontend
npm ci
npm run dev
```

The Vite dev server runs on:

```text
http://localhost:3000
```

---

## Available scripts

| Command                   | Description                            |
| ------------------------- | -------------------------------------- |
| `npm run dev`             | Start Vite dev server                  |
| `npm start`               | Alias for Vite dev server              |
| `npm run build`           | Type-check and build production assets |
| `npm run preview`         | Preview production build locally       |
| `npm run type-check`      | Run TypeScript type checks             |
| `npm run test`            | Run Vitest test suite                  |
| `npm run test:watch`      | Run Vitest in watch mode               |
| `npm run test:e2e`        | Run Playwright E2E tests               |
| `npm run test:e2e:ui`     | Run Playwright in UI mode              |
| `npm run test:e2e:headed` | Run Playwright in headed mode          |
| `npm run test:e2e:report` | Open Playwright HTML report            |
| `npm run format`          | Format source files with Prettier      |
| `npm run format:check`    | Check formatting                       |

---

## Testing

### Unit / component tests

```bash
npm run test
```

### E2E tests

Install the Chromium browser once for the current Playwright version.

```bash
npx playwright install chromium
npm run test:e2e
```

### Important E2E note

The E2E suite expects a working backend with the expected authentication and URL APIs.

By default:

- frontend runs on `http://localhost:3000`
- backend should be reachable through `REACT_APP_BACKEND_REST_API_URL`

You can override the frontend port for Playwright if needed:

```bash
PLAYWRIGHT_FRONTEND_PORT=3001 npm run test:e2e
```

---

## Production build

```bash
npm run build
```

The production bundle is generated in:

```text
build/
```

---

## Docker

Build from the directory containing this README. The browser uses the API
address embedded at build time. Start the backend on port 8080 and stop any
Vite server on port 3000 before starting Nginx.

```bash
docker build --build-arg REACT_APP_BACKEND_REST_API_URL=http://localhost:8080 -t url-shortener-frontend .
docker run --rm -p 3000:80 url-shortener-frontend
```

Open `http://localhost:3000`. Rebuild the image if the API address changes.

---

## Authentication notes

- account pages are protected behind route guards
- sign-up requires `firstName`, `lastName`, `country`, `age`, `email`, and `password`
- sign-in uses email/password
- social auth buttons are currently placeholders and intentionally disabled

---

## Known limitations

- Google OAuth and GitHub OAuth are not wired yet
- profile editing is not fully implemented
- full E2E success depends on a compatible running backend

---

## Contributing

Send fixes and feature requests to [URL Shortener](https://github.com/Sunagatov/URL-Shortener).

---

## License

[CC BY-NC 4.0](LICENSE)

Free for educational and personal use with attribution. Commercial use requires explicit written permission from the author.

---

## Contact

- Telegram community: [Zufar Explained IT](https://t.me/zufarexplained)
- Email: [zufar.sunagatov@gmail.com](mailto:zufar.sunagatov@gmail.com)
- Issues: [GitHub Issues](https://github.com/Sunagatov/URL-Shortener/issues)
