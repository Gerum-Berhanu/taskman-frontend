# Client

How Taskman Frontend talks to the Taskman API.

The backend is the source of truth for paths, fields, status codes, and response bodies. Taskman lives in its own repository: [https://github.com/Gerum-Berhanu/taskman](https://github.com/Gerum-Berhanu/taskman). Read [auth.md](https://github.com/Gerum-Berhanu/taskman/blob/main/docs/auth.md) and [api-responses.md](https://github.com/Gerum-Berhanu/taskman/blob/main/docs/api-responses.md). When the API is running in development, OpenAPI is at `/openapi.json` on the Taskman server. This file freezes the SPA rules only.

HTTP calls live in each feature’s `api.ts`. The shared client lives under `shared/`, as described in [architecture.md](architecture.md). Screens and query hooks do not call `fetch` themselves.

## Browser origin and `/api`

The SPA session depends on HttpOnly cookies. The browser sends those cookies on API calls only when the call is same-origin, or when a different API origin is configured for credentialed CORS.

Taskman currently has no CORS middleware. The browser must therefore talk to one origin for both the UI and the API.

Public API calls use an `/api` prefix: `/api/auth/login`, `/api/workspaces`, `/api/workspaces/{id}/tasks`. UI routes keep human paths such as `/workspaces`. The prefix keeps a page (frontend) URL from colliding with an API (backend) path of the same name.

The proxy receives `/api/...`, strips `/api`, and forwards the rest to Taskman. Taskman still serves `/auth/login` and `/workspaces`. Feature `api.ts` files call the `/api` paths.

Send cookies on every API request (`credentials: "include"`).

## Local development

Vite is the local proxy. The browser talks only to the Vite origin. Vite serves the SPA and forwards `/api` to the Taskman API (default `http://127.0.0.1:8000`).

Do not point the browser at the API host and port.

## Deployment

Vite’s proxy is for local development only. In deployment a reverse proxy such as nginx or Caddy serves the built UI files and forwards `/api` to Taskman, using the same public-origin and `/api` rules.

A separate frontend origin is possible later only if Taskman enables credentialed CORS for that exact origin.

## Credentials

Where each credential lives on the wire is defined in Taskman’s [auth.md](https://github.com/Gerum-Berhanu/taskman/blob/main/docs/auth.md).

The SPA keeps the access token in `localStorage`. After login or refresh, store the new token. On logout or a failed refresh, remove it. Send it as `Authorization: Bearer <access_token>`.

## Session flow

On app start, read the access token from `localStorage`. If it is missing, call `POST /api/auth/refresh`. A successful refresh restores the session and stores the new token. A `401` means the person is signed out.

On a protected call that returns `401`, try refresh once, store the new token, then retry the original call. If refresh fails, clear the stored access token and send the person to sign in.

Sign out with `POST /api/auth/logout`, then clear the stored access token. The device cookie stays.

Use `GET /api/auth/me` when the UI needs the current user.

Registration is two steps, as described in Taskman’s auth docs. Keep `registration_id` for the verify screen, then sign in.

## Response handling

Branch on HTTP status first. Parse the body only after that, using [api-responses.md](https://github.com/Gerum-Berhanu/taskman/blob/main/docs/api-responses.md) and OpenAPI.

Show the API `detail` or operation `message` when it is safe and useful. On `429`, respect `Retry-After` when the header is present. A `403` is a normal error state.

## Time

Send and read datetimes as timezone-aware RFC 3339. Prefer `Z`. Naive datetimes are rejected with `422`.

## Do not

Do not invent endpoints, envelopes, or auth headers.

Do not put refresh or `device_id` in `localStorage`, `sessionStorage`, or a readable cookie.

Do not retry a failed refresh in a loop.

Do not treat every `401` as a form validation error. Refresh or sign-in is the recovery path.
