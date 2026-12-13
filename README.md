# AVideo React Sample

[![CI](https://github.com/WWBN/AVideo-React-Sample/actions/workflows/ci.yml/badge.svg)](https://github.com/WWBN/AVideo-React-Sample/actions/workflows/ci.yml)
[![CodeQL](https://github.com/WWBN/AVideo-React-Sample/actions/workflows/codeql.yml/badge.svg)](https://github.com/WWBN/AVideo-React-Sample/actions/workflows/codeql.yml)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025E8C?logo=dependabot)](.github/dependabot.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite 6](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

A **React reference frontend** for [AVideo](https://github.com/WWBN/AVideo), the open-source video platform. It shows how to build a fully custom UI on top of AVideo's REST API, covering video browsing and playback, authentication, favorites and playlists, using a current frontend stack (React 19, Vite, Tailwind CSS 4).

**Live demo:** [react.tutorials.avideo.com](https://react.tutorials.avideo.com/)

<img width="850" height="421" alt="AVideo React Sample home screen" src="https://github.com/user-attachments/assets/b15bc86a-61e3-4eb5-882d-56c02e82c03d" />

## Features

### Browsing and playback
- Category-based browsing with an animated, scrollable pill filter bar
- Full-text video search in the top bar, mutually exclusive with category filtering, with its own empty and error states
- Hero banner spotlighting a featured video
- "Continue Watching" shelf derived from each video's real watch-progress data (logged-in users only)
- Trending, Popular, Live and Suggested sections as horizontal carousels; other sections as a responsive grid
- Live badge and watch-progress bar overlaid on video cards
- Skeleton loading states, scroll-reveal animations and `prefers-reduced-motion` support
- Custom player overlay (fullscreen, mini/PiP mode) built around AVideo's embeddable player, with embed parameters tuned so it behaves like a native player inside the app
- Video details: views, duration, tags and category

### User interaction
- Email/password authentication (login, sign-up with CAPTCHA) against the AVideo API
- Like/dislike voting
- Favorites, persisted per user
- Playlists: create and delete playlists, add or remove videos, browse a playlist and play it back-to-back with next/previous queue navigation
- Threaded comments per video
- Dark mode with persisted preference

### Engineering
- Toast notifications for every async action instead of `alert()`
- Accessible, tooltip-driven icon buttons (Radix UI)
- Dev-server proxy to the AVideo backend to avoid CORS issues locally (see [`vite.config.js`](vite.config.js))
- Sanitized rendering of backend-provided HTML with DOMPurify to prevent XSS
- Automated CI/CD: linting, builds, security audits, CodeQL analysis and Dependabot updates (see [Quality and security](#quality-and-security))

## Getting started

### Prerequisites
- Node.js 22 or newer
- npm

### Installation

```sh
git clone https://github.com/WWBN/AVideo-React-Sample.git
cd AVideo-React-Sample
npm install
```

### Configuration

Create a `.env` file from the example and point it at your AVideo instance (`.env` is git-ignored, so each deployment keeps its own):

```sh
cp .env.example .env
```

```ini
VITE_BASE_URL=https://your-avideo-instance.com/
```

If `VITE_BASE_URL` is not set, the app falls back to the public demo backend `https://tutorials.avideo.com/`.

> In development, API calls go through the Vite dev-server proxy, so the browser only talks to `localhost` and avoids CORS issues with the AVideo backend. Production builds call `VITE_BASE_URL` directly.

### Scripts

| Command           | Description                                   |
| ----------------- | --------------------------------------------- |
| `npm run dev`     | Start the dev server at http://localhost:5173 |
| `npm run build`   | Create a production build in `dist/`          |
| `npm run preview` | Serve the production build locally            |
| `npm run lint`    | Run ESLint                                    |

### Validation

From the project root, run:

```sh
npm ci
npm run lint
npm run build
```

These checks validate linting and the production build, and are the same ones CI runs on every change. The repository does not currently include an automated end-to-end test suite; verify authentication, playback and playlists against your AVideo instance.

## Project structure

```
src/
├── components/
│   ├── Auth/        # Login and sign-up pages
│   ├── Playlist/    # Playlist management and playback queue
│   ├── UI/          # Reusable UI: top bar, search, tooltips, buttons, badges
│   ├── User/        # User info
│   └── Video/       # Player, gallery, cards, hero banner, comments, stats
├── config/
│   ├── api.jsx      # All AVideo REST API calls
│   └── config.jsx   # Base URL and shared constants
├── styles/          # Tailwind entry point
├── utils/           # Helpers (e.g. relative time formatting)
├── App.jsx
└── main.jsx
```

## Tech stack

| Area          | Choice                                                                     |
| ------------- | -------------------------------------------------------------------------- |
| UI framework  | React 19                                                                   |
| Build tool    | Vite 6 with `@vitejs/plugin-react-swc`                                     |
| Styling       | Tailwind CSS 4, including dark mode                                        |
| Animation     | Framer Motion (category pills, scroll reveal, hero transitions)           |
| UI primitives | Radix UI (`react-tooltip`, `react-popover`, `react-aspect-ratio`)          |
| Notifications | react-hot-toast                                                            |
| Icons         | react-icons (Font Awesome)                                                 |
| Security      | DOMPurify for sanitizing HTML returned by the API                          |
| Linting       | ESLint 10 (flat config) with `eslint-plugin-react-hooks`                   |
| Data          | Fetch API against the AVideo REST API; session token stored in LocalStorage |

## API integration

The app talks directly to the **AVideo REST API**. See [`src/config/api.jsx`](src/config/api.jsx) for every call: video listing and search, categories, authentication, favorites, likes/dislikes, comments, and the Playlist ("Programs") endpoints.

```js
const response = await fetch(`${BASE_URL}get.json.php?APIName=signIn`, {
  method: "POST",
  body: JSON.stringify({ user: "admin", pass: "1234" }),
  headers: { "Content-Type": "application/json" },
});
const data = await response.json();
```

`BASE_URL` (from [`src/config/config.jsx`](src/config/config.jsx)) resolves to the dev-server proxy path when running locally and to `VITE_BASE_URL` in production builds.

AVideo exposes many more endpoints (user management, live streaming, monetization, analytics) that can be added on top of this sample:

- [AVideo API reference](https://github.com/WWBN/AVideo/wiki/AVideo-Platform-API)
- [Video embed URL parameters](https://github.com/WWBN/AVideo/wiki/Video-Embed-URL-for-AVideo)

## Quality and security

Every push and pull request runs through GitHub Actions:

| Workflow | What it does |
| -------- | ------------ |
| [CI](.github/workflows/ci.yml) | Installs with `npm ci`, lints and builds on Node 22 and 24, runs `npm audit` (fails on high/critical issues) and, on pull requests, a dependency review that blocks newly introduced vulnerable packages |
| [CodeQL](.github/workflows/codeql.yml) | Static security analysis of the JavaScript code on every change and weekly |
| [Dependabot](.github/dependabot.yml) | Weekly grouped updates for npm packages and GitHub Actions, plus immediate security-fix PRs |
| [Dependabot auto-merge](.github/workflows/dependabot-auto-merge.yml) | Merges patch, minor and security updates automatically once CI passes; major upgrades wait for manual review |

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Contributing

Contributions are welcome. Open an issue to discuss larger changes, or submit a pull request. CI must pass before merging.

## License

Released under the [MIT License](LICENSE).

---

Developed by [Daniel Neto](https://github.com/DanielnetoDotCom).
