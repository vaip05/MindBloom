# MindBloom

A calm place to check in with yourself. MindBloom is a mental wellness app for logging mood and stress, practicing guided breathing, writing in a private journal, and getting a gentle reminder when you ask for one.

Each person’s notes, sessions, and reminders stay in their own account. The home screen greets you, shows a small garden that grows from recent care, and keeps the week’s mood and stress in view.

## Features

- **Home.** A greeting, a bloom garden built from recent check-ins, breathing, and journal pages, plus a short quote and this week’s charts.
- **Mood and stress.** Save how you feel and how stressed you are, with an optional note.
- **Breath.** Guided exercises (box breathing, 4-7-8, and more), with sound, a session timer, and a history of completed sessions.
- **Daily reminders.** Leave a note for a date and time. An open tab delivers it, and a scheduled check sends it through web push when the tab is closed.
- **Suggestions.** Short wellness ideas based on your recent mood and stress.
- **Journal.** Free pages, prompted pages, and pages saved from suggestions. Search them, and export the notebook as JSON.
- **Progress.** Weekly mood and stress charts, with empty states when there is nothing to plot yet.
- **Profile.** Display name, avatar, and a short bio, plus light and dark theme.

Routes behind the dashboard require a signed-in user.

## Stack

- React 19 and Vite
- Tailwind CSS
- Firebase Authentication and Cloud Firestore
- Firebase Cloud Messaging for background reminders
- React Router
- Recharts
- Vitest and Testing Library

## Getting started

You need Node.js 20 or newer.

```bash
npm install
cp .env.example .env
npm run dev
```

The app runs at `http://localhost:5173`. Sign-in and saved data need a Firebase project. Without the environment variables below, the app loads but authentication is unavailable.

### Environment

Copy `.env.example` and fill in the web app config from the Firebase console (Project settings → Your apps):

```bash
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

For reminders that arrive after the tab is closed, also set the Web Push certificate from Cloud Messaging:

```bash
VITE_FIREBASE_VAPID_KEY=
```

These values are client configuration. Do not put a service-account private key in `.env` or in any file the browser loads.

The background sender (`scripts/send-reminders.js`) reads `FIREBASE_SERVICE_ACCOUNT`, the full service-account JSON, from the environment. GitHub Actions runs that script every five minutes using the `FIREBASE_SERVICE_ACCOUNT` repository secret.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Build the static app into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Lint with oxlint |
| `npm test` | Run the Vitest suite once |
| `npm run test:watch` | Run tests in watch mode |
| `npm run test:security` | Check Firestore rules against the local emulator |

`npm run test:security` needs the Firebase CLI (installed as a dev dependency) and Java for the Firestore emulator.

## Project structure

```text
src/
  components/   Shared UI, charts, sidebar, garden, breathing
  context/      Auth and theme
  hooks/        Breathing timer, audio, and voice
  layouts/      Auth and dashboard shells
  lib/          Suggestions, reminders, journal, garden, Firebase
  pages/        Feature screens
  services/     Firestore reads and writes
public/         Icons, mood art, and the messaging service worker
scripts/        Scheduled reminder delivery
tests/          Firestore rules and reminder-check tests
firestore.rules
```

Wellness data lives under `users/{uid}`: mood entries, breathing sessions, reminders, journal entries, notification tokens, and suggestion snapshots. `firestore.rules` limits each user to their own documents and checks field types and sizes. See `docs/SPRINT3_PRIVACY_SECURITY.md` for what the rules tests cover and what still needs a production check.

## Deploying

`npm run build` writes a static site to `dist/`. Firebase Hosting (`firebase.json`) and Vercel (`vercel.json`) both rewrite unknown paths to `index.html` so client-side routes keep working.

The reminder workflow is in `.github/workflows/send-reminders.yml`. It only sends due reminders; it does not deploy the site.
