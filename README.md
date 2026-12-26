# CS110 Project

A Vue 3 social app built with Vite and Firebase. Users can create accounts, follow other users, publish posts, and save posts in folders.

## Requirements

- Node.js and npm
- Firebase CLI and access to the Firebase project configured in `.firebaserc` for deployment

## Setup

Install dependencies:

```sh
npm install
```

Start the local development server:

```sh
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

The app connects to the Firebase project configured in `src/firebaseResources.js`. Local development uses that Firebase project; it does not automatically connect to the Firebase emulators. Sign in or create an account from the `/login` page to test account-specific profiles, posts, and folders.

## Tests and builds

Run unit tests:

```sh
npm run test:unit -- --run
```

Open Cypress against the development server:

```sh
npm run test:e2e:dev
```

Build the production site:

```sh
npm run build
```

To run Cypress against the production build, build first and then run:

```sh
npm run test:e2e
```

## Firebase deployment

Authenticate with the Firebase CLI using an account that has access to the project:

```sh
firebase login
firebase projects:list
```

Deploy only the Firestore rules:

```sh
firebase deploy --only firestore:rules
```

Deploy the production build and the Firebase resources configured in `firebase.json`:

```sh
npm run deploy
```

On Windows PowerShell, if script execution policy blocks `npm` or `firebase`, use `npm.cmd` or `firebase.cmd` respectively (for example, `npm.cmd run dev`).
