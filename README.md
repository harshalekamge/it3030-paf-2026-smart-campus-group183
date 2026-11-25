# Smart Campus Operations Hub

A full-stack web application for managing a university campus's bookable resources — lecture halls, labs, equipment and more — with their amenities, availability, media and maintenance history, plus **Google sign-in** and role-based access for super admins, admins, staff, lecturers and students.

Built for the **IT3030 – Programming Applications and Frameworks (PAF) 2026** assignment at SLIIT, group 183 (Y3S2, weekend batch).

---

## Table of contents

1. [Features](#features)
2. [Tech stack](#tech-stack)
3. [Architecture](#architecture)
4. [Project structure](#project-structure)
5. [Database](#database)
6. [Roles and access](#roles-and-access)
7. [Prerequisites](#prerequisites)
8. [Google OAuth setup](#google-oauth-setup)
9. [Run locally](#run-locally)
10. [Configuration reference](#configuration-reference)
11. [API overview](#api-overview)
12. [Frontend routes](#frontend-routes)
13. [Testing](#testing)
14. [Contributing](#contributing)
15. [Troubleshooting](#troubleshooting)

---

## Features

**Module A — Assets (resources)**

- Resource types (e.g. lecture hall, lab, projector) — create, view, edit, delete
- Resources with full details: code, building, floor, room, capacity, status, tags, purchase and service dates, replacement cost, booking rules (max duration, advance-booking days, minimum notice, approval required), opening hours, accessibility notes, primary image
- Amenities and the amenities each resource offers
- Availability windows (when a resource can be booked)
- Resource media (images and files)
- Maintenance logs
- Resource summary view

**Module E — Authentication**

- Sign in with **Google** (OAuth 2.0 / OpenID Connect)
- JWT issued by the API and stored in an **HTTP-only cookie** (`SC_AUTH_TOKEN`)
- Role-based access on every endpoint (401 when not signed in, 403 without permission)
- User management for admins: list users, view, create, edit, change roles

**Frontend**

- Public marketing landing page
- Sign-in and sign-up pages
- CRUD dashboard (MUI) with sidebar, data grids, forms, dialogs and notifications
- Protected, public-only and admin-only routes

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Java 17, Spring Boot 3.5 (Web, Security, OAuth2 Client, Data JPA, Validation, Actuator) |
| Auth | Google OAuth2, JWT (jjwt), HTTP-only cookies |
| Database | PostgreSQL (schemas `assets`, `auth`, `public`) |
| Migrations | Flyway |
| API docs | springdoc-openapi (Swagger UI) |
| Frontend | React 19, Vite, React Router 7, MUI 9, MUI X Data Grid and Date Pickers, Day.js |
| Build | Maven wrapper (backend), npm (frontend) |

## Architecture

```
React (Vite, :5173)  ──fetch with credentials──►  Spring Boot API (:8080, context path /api)
                                                     ├── Spring Security + JWT cookie filter
                                                     ├── Google OAuth2 login  ──► accounts.google.com
                                                     └── JPA  ──►  PostgreSQL smart_campus_db
                                                                     ├── assets.*  (resources, amenities …)
                                                                     └── auth.app_users
```

After Google sign-in the API sets the JWT cookie and redirects to `APP_FRONTEND_URL` (`http://localhost:5173`).

## Project structure

```
it3030-paf-2026-smart-campus-group183/
├── smart-campus-api/                        # Spring Boot backend
│   ├── pom.xml, mvnw, mvnw.cmd
│   ├── ACCESS_MATRIX.md                     # Who can call which endpoint
│   └── src/
│       ├── main/java/lk/sliit/smartcampus/
│       │   ├── assets/   controller · dto · entity · repository · service
│       │   ├── auth/     controller · dto · entity · enums · exception · repository · service
│       │   ├── common/   exception · response · web
│       │   └── config/   SecurityConfig, JwtAuthFilter, CorsConfig, OAuth2 handlers, cookie service
│       ├── main/resources/
│       │   ├── application.properties
│       │   ├── db/migration/V3__create_auth_schema_and_app_users.sql
│       │   └── static/auth-demo.html        # Simple page to test Google login
│       └── test/                            # Unit and web-layer tests
├── frontend/                                # React app
│   ├── src/
│   │   ├── auth/AuthContext.jsx             # Current user, login/logout
│   │   ├── routes/                          # AppRouter, Protected/PublicOnly/AdminOnly routes
│   │   └── pages/
│   │       ├── marketing-page/              # Landing page
│   │       ├── sign-in-side/, sign-up/
│   │       ├── crud-dashboard/              # Dashboard, all CRUD screens, theme, hooks
│   │       └── shared-theme/
│   └── package.json, vite.config.js
├── .github/pull_request_template.md
└── .gitmessage                              # Commit message template
```

## Database

Database name: **`smart_campus_db`**

| Schema | Tables |
|---|---|
| `assets` | `resource_types`, `resources`, `amenities`, `resource_amenities`, `availability_windows`, `resource_media`, `maintenance_log` |
| `auth` | `app_users` (Google ID, email, names, picture, role, active flag, provider, timestamps) |

Flyway is configured to manage the `public`, `assets` and `auth` schemas and runs on start-up. The repository includes migration **V3** (auth schema). The `assets` schema migrations (V1–V2) are not committed, and Hibernate is set to `ddl-auto=validate`, so on a brand-new database create the asset tables once — see step 3 in [Run locally](#run-locally).

## Roles and access

Roles: `SUPER_ADMIN`, `ADMIN`, `STAFF`, `LECTURER`, `STUDENT`. New Google users start as **STUDENT**.

| Action | SUPER_ADMIN / ADMIN | STAFF / LECTURER | STUDENT |
|---|:-:|:-:|:-:|
| View own profile (`/users/me`) | ✓ | ✓ | ✓ |
| Manage users and roles | ✓ | — | — |
| View resource types and amenities | ✓ | ✓ | ✓ |
| Create / edit resource types and amenities | ✓ | ✓ | — |
| Delete resource types and amenities | ✓ | — | — |

The full endpoint-by-role table is in [`smart-campus-api/ACCESS_MATRIX.md`](smart-campus-api/ACCESS_MATRIX.md).

To make your own account an admin after your first sign-in:

```sql
UPDATE auth.app_users SET role = 'SUPER_ADMIN' WHERE email = 'you@example.com';
```

## Prerequisites

| Tool | Version | Check |
|---|---|---|
| Java JDK | 17 or newer | `java -version` |
| PostgreSQL | 14 or newer (tested on 18) | `psql --version` |
| Node.js | 20.19+ or 22.12+ | `node -v` |
| npm | comes with Node.js | `npm -v` |
| Git | any | `git --version` |
| Google Cloud project | for OAuth credentials | — |

## Google OAuth setup

1. Go to [Google Cloud Console → APIs & Services → Credentials](https://console.cloud.google.com/apis/credentials).
2. **Create credentials → OAuth client ID → Web application**.
3. **Authorised JavaScript origins:** `http://localhost:8080` and `http://localhost:5173`
4. **Authorised redirect URI:** `http://localhost:8080/api/login/oauth2/code/google`
5. Copy the **Client ID** and **Client secret** and set them as environment variables (next section). Don't commit them.

## Run locally

### 1. Clone

```bash
git clone https://github.com/harshalekamge/it3030-paf-2026-smart-campus-group183.git
cd it3030-paf-2026-smart-campus-group183
```

### 2. Create the database

```bash
psql -U postgres -c "CREATE DATABASE smart_campus_db;"
```

Set your PostgreSQL password in `smart-campus-api/src/main/resources/application.properties` (`spring.datasource.password`), or pass it at start-up as shown below.

### 3. First run on a new database only — create the asset tables

Because the asset migrations aren't in the repository, let Hibernate create those tables once:

```bash
cd smart-campus-api
./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.jpa.hibernate.ddl-auto=update"
```

Stop it with **Ctrl+C** once you see `Started SmartCampusApiApplication`. From then on, start normally (step 5).

### 4. Set environment variables

```bash
# Linux / macOS / Git Bash
export GOOGLE_CLIENT_ID="your-client-id.apps.googleusercontent.com"
export GOOGLE_CLIENT_SECRET="your-client-secret"
export APP_FRONTEND_URL="http://localhost:5173"
```

```powershell
# Windows PowerShell
$env:GOOGLE_CLIENT_ID = "your-client-id.apps.googleusercontent.com"
$env:GOOGLE_CLIENT_SECRET = "your-client-secret"
$env:APP_FRONTEND_URL = "http://localhost:5173"
```

### 5. Start the backend (terminal 1)

```bash
cd smart-campus-api
./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

Check it: http://localhost:8080/api/hello

### 6. Start the frontend (terminal 2)

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**, click **Sign in**, and continue with Google.

## Configuration reference

Key settings in `smart-campus-api/src/main/resources/application.properties`:

| Property | Value | Notes |
|---|---|---|
| `server.port` | `8080` | |
| `server.servlet.context-path` | `/api` | every backend URL starts with `/api` |
| `spring.datasource.url` | `jdbc:postgresql://localhost:5432/smart_campus_db` | |
| `spring.jpa.hibernate.ddl-auto` | `validate` | schema must match the entities |
| `spring.flyway.schemas` | `public,assets,auth` | |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | env variables | Google OAuth credentials |
| `APP_FRONTEND_URL` | `http://localhost:5173` | where the API redirects after login |
| `app.jwt.expiration` | `3600000` | token lifetime (1 hour) |
| `app.auth.cookie-name` | `SC_AUTH_TOKEN` | HTTP-only auth cookie |
| `app.upload.dir` | `./uploads/incidents` | attachment storage |
| CORS allowed origins | `http://localhost:5173`, `http://localhost:5175` | in `config/CorsConfig.java` |

> For anything beyond local development, move the database password, JWT secret and Google client secret out of `application.properties` into environment variables, and set `app.auth.cookie-secure=true` behind HTTPS.

## API overview

Base URL: `http://localhost:8080/api` — full interactive docs at **http://localhost:8080/api/swagger-ui.html**.

| Path | Purpose |
|---|---|
| `GET /hello` | Health check (public) |
| `/oauth2/authorization/google` | Starts Google sign-in |
| `GET /auth/login-success`, `GET /auth/login-failure`, `POST /auth/logout` | Auth flow |
| `GET /users/me` | Current user |
| `/users` | User management (admin) — list, get, create, update, `PATCH /users/{id}/role` |
| `/resource-types` | CRUD |
| `/resources` | CRUD |
| `/amenities` | CRUD |
| `/resource-amenities/{resourceId}/{amenityId}` | Link amenities to resources |
| `/availability-windows` | CRUD |
| `/resource-media` | CRUD |
| `/maintenance-logs` | CRUD |
| `/client-scripts/resource-summary.js` | Script used by the summary view |
| `/actuator/health` | Service health |

A quick way to test Google login without the React app: open http://localhost:8080/api/auth-demo.html.

## Frontend routes

| Route | Page | Access |
|---|---|---|
| `/` | Marketing landing page | public |
| `/signin`, `/signup` | Sign in / sign up | signed-out users only |
| `/dashboard` | Dashboard home | signed-in |
| `/dashboard/users`, `/users/new`, `/users/:userId`, `/users/:userId/edit` | User management | admins |
| `/dashboard/resource-types…` | Resource types CRUD | signed-in |
| `/dashboard/resources…` | Resources CRUD | signed-in |
| Amenities, availability windows, resource media, maintenance logs | CRUD screens in the dashboard | signed-in |

## Testing

```bash
cd smart-campus-api
./mvnw test
```

Tests cover the asset services and controllers, the auth module and common exception handling.

```bash
cd frontend
npm run lint
npm run build      # production build in frontend/dist
```

## Contributing

- Commit messages follow `.gitmessage` (`<type>(<scope>): <summary>` with Why / What changed / Impact / Tests). Enable it with:

  ```bash
  git config commit.template .gitmessage
  ```

- Open pull requests using `.github/pull_request_template.md`.

## Troubleshooting

| Problem | Fix |
|---|---|
| `Schema-validation: missing table [assets.resources]` | New database — run step 3 once with `ddl-auto=update` |
| `password authentication failed` | Set your PostgreSQL password in `application.properties` or pass `--spring.datasource.password=...` |
| Google shows `redirect_uri_mismatch` | Add `http://localhost:8080/api/login/oauth2/code/google` as an authorised redirect URI |
| Signed in but the dashboard says 401 | Use `http://localhost:5173` (not `127.0.0.1`) so the cookie is sent; check CORS origins |
| 403 on create / delete | Your role doesn't allow it — update `auth.app_users.role` |
| `Flyway upgrade recommended: PostgreSQL 18` warning | Harmless; it still runs |
| `Port 8080 was already in use` | Stop the other app or add `--server.port=8081` |

---

SLIIT · IT3030 PAF 2026 · Group 183
