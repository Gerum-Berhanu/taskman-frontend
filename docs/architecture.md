# Architecture

How code is organized in Taskman Frontend.

The aim is a structure where adding or changing something is straightforward. A change should land in one place. It should not scatter across many files and folders.

That place is a **feature**.

UI behavior and screen layout follow [design.md](design.md). This document only says where the code lives and what may import what.

## Layout

```text
src/
  app/                 # shell, router, providers, theme
  features/
    auth/
    workspaces/
    tasks/
    workspace-members/
  shared/              # UI kit, HTTP client, tokens, small shared helpers
```

`app/` starts the SPA and composes features. It does not own product rules.

`features/` holds product code. Each feature matches a Taskman concern.

`shared/` holds code that more than one feature needs and that is not itself a product feature.

Do not add a top-level folder under `src/` without a reason that this layout cannot hold.

## Features

A feature owns its screens, components, API calls, query hooks, and types.

### Root entries (optional, fixed names only)

Only these may sit directly under `features/<name>/`:

- `index.ts` — public API of the feature
- `api.ts` — HTTP calls for this feature
- `queries.ts` — server-state hooks
- `types.ts` — types for this feature
- `pages/` — route-level screens, when the feature owns a page
- `components/` — UI used only inside this feature

No other root files. No other root folders except `internal/`.

`index.ts` is the only entry other features and `app/` may import. Keep internals unexported unless another part of the app truly needs them.

### `internal/`

Feature-specific code that is not one of the root entries lives under `features/<name>/internal/`.

Use `internal/` only when a standard root entry cannot hold the concern cleanly. Prefer a file. Add a folder there only in rare cases, when one file cannot hold that concern.

Each piece there is one named concern (for example `session.ts`, `otp.ts`, `export.ts`). Do not add catch-all files or folders (`utils`, `helpers`, `misc`). If a helper does not belong in an existing concern, add a new named one.

Other features and `app/` must not import from `internal/`. If something there must be public, export it through `index.ts`.

### Current features

| Feature | Owns |
|---------|------|
| `auth` | Sign in, register, verify email code, session restore, sign out, account sessions |
| `workspaces` | Workspace list (layer 1) and the workspace page shell (layer 2) |
| `tasks` | Task list, task detail in place, create/edit/status, summary, export |
| `workspace-members` | Members and roles on the workspace page |

Tasks stay their own feature even though they always appear inside a workspace. The workspace page composes tasks and members; it does not absorb them.

Do not create a `users` feature unless the UI grows a real users surface. Member rows can show the ids and roles the API already returns.

## Where a change goes

Put product changes inside the feature that owns the behavior.

Examples:

- A new task field: `features/tasks/`
- Workspace list empty state: `features/workspaces/`
- Login form: `features/auth/`
- A button used by several features: `shared/`
- Theme toggle or app chrome: `app/`

If a change seems to need edits in many features, stop and find the owning feature. Shared code is for true reuse, not for leftovers.

Page composition follows the two-layer map in [design.md](design.md). Layer 1 and the layer 2 shell live in `workspaces`. Pieces on the workspace page that belong to tasks or members stay in those features and are imported through `index.ts`.

## Imports

- `app/` may import features and `shared/`.
- A feature may import `shared/` and another feature’s `index.ts`.
- A feature may not import another feature’s files except through that feature’s `index.ts`.
- `shared/` may not import features or `app/`.

Keep the graph one-way. If two features need the same product UI, either the owning feature exports it, or the piece is truly generic and belongs in `shared/`.

## Shared

`shared/` may grow a small internal layout when that stays clearer than a flat pile, for example `shared/ui/` for shadcn-vue components and `shared/api/` for the HTTP client.

Shared UI stays generic. A workspace card is not shared UI. A button is.

## Do not

Do not organize by technical layer across the whole app (`components/`, `views/`, `stores/` at `src/` root). That splits one change across many folders.

Do not put feature API calls or query hooks in `shared/` or `app/`.

Do not reach into another feature past its `index.ts`.

Do not create a new feature for a single dialog or helper. Extend the owning feature.

Do not add a root file or folder under a feature outside the fixed names. Put overflow in `internal/`.
