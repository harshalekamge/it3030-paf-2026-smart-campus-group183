# Smart Campus Operations Hub — Frontend

React + Vite frontend for the Smart Campus Operations Hub. Full documentation (backend, database, Google OAuth) is in the [main README](../README.md).

## Quick start

The backend must be running on http://localhost:8080 first.

```bash
npm install
npm run dev        # http://localhost:5173
```

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server with hot reload on port 5173 |
| `npm run build` | Production build in `dist/` |
| `npm run preview` | Serve the build locally |
| `npm run lint` | ESLint |

## Structure

| Folder | Purpose |
|---|---|
| `src/auth/AuthContext.jsx` | Loads the signed-in user from `/api/users/me` (cookie-based, `credentials: 'include'`) and handles logout |
| `src/routes/` | `AppRouter` plus `ProtectedRoute`, `PublicOnlyRoute`, `AdminOnlyRoute` |
| `src/pages/marketing-page/` | Public landing page |
| `src/pages/sign-in-side/`, `src/pages/sign-up/` | Google sign-in screens |
| `src/pages/crud-dashboard/` | Dashboard layout, sidebar and every CRUD screen (users, resource types, resources, amenities, availability windows, resource media, maintenance logs) |
| `src/pages/shared-theme/` | MUI theme shared by all pages |

## Notes

- Always open the app at `http://localhost:5173` (not `127.0.0.1`) so the auth cookie from the API is sent.
- The API base URL is `http://localhost:8080/api`.
