# React Login Flow Demo

A front-end practice project for registration, sign-in, and dashboard navigation built with React and Vite. This is a UI demo, not real authentication: it has no backend and stores demo accounts in the browser.

> Use fake details and a throwaway password only. The demo stores passwords as plain text in browser local storage. Do not reuse or enter a real password.

## Run locally

Use Node.js 24 and npm. From the project folder:

```sh
npm ci
npm run dev
```

Open the localhost URL printed by Vite. Register a fake account, sign in with it, and try returning to the landing view. Clear the site data to remove demo accounts and start over.

- `npm run build` bundles the front end.
- `npm run lint` checks the project with ESLint.
- [App.jsx](src/App.jsx) is the main view switcher; [pages](src/assets/pages/) contains the screens.

There is no server-side verification or access control. For a separate backend example, see the [JWT authentication API](https://github.com/timshatel-byte/auth-system-jwt); this demo does not call that API.
