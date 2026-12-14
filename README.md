# ATDP Workforce Flow

ATDP Workforce Flow is a workforce-management web app for organizing tasks, employees, departments, meetings, announcements, and notifications. It is built with React, TypeScript, and Vite, with Firebase Authentication and Cloud Firestore support.

## Getting started

Requirements: [Bun](https://bun.sh/).

```bash
bun install
bun run dev
```

Open the local URL printed by Vite (by default, `http://localhost:3000`).

## Available commands

```bash
bun run dev      # Start the development server
bun run lint     # Type-check the project
bun run build    # Create a production build
bun run preview  # Preview the production build
```

## Project layout

- `src/main.tsx` — React application entry point
- `src/App.tsx` — Main UI, navigation, application state, and data operations
- `src/types.ts` — Shared data models and status definitions
- `src/components/` — Reusable UI, forms, and onboarding flows
- `src/firebase.ts` — Firebase initialization and Firestore helpers
- `src/data/seedData.ts` — Default department data
- `firestore.rules` — Cloud Firestore access and data validation rules
- `firebase-applet-config.json` — Firebase app configuration

Most application behavior currently lives in `src/App.tsx`; start there, then follow a feature into its types, components, and Firestore rules.
