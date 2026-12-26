# Agent instructions

This is the entry point for AI agents working in Taskman Frontend.

Humans start at [README.md](README.md). Agents start here, then follow the docs. Do not invent project rules that these files do not state.

## Read first

Before planning or changing anything, read [docs/README.md](docs/README.md) and follow its reading order.

## Hard rules

- Strictly follow [docs/workflow.md](docs/workflow.md).
- Keep navigation and UI within [docs/design.md](docs/design.md).
- Put code where [docs/architecture.md](docs/architecture.md) says.
- Call the API only as [docs/client.md](docs/client.md) says.
- Write and update docs according to [docs/standards/philosophy.md](docs/standards/philosophy.md).
- After verification succeeds, commit as described in the workflow. The repository owner is the sole author.
- Do not open a pull request unless asked.

## Run and verify

The runnable app scaffold is not in the repo yet. Do not invent start, lint, or test commands. When those commands exist, they will be named in the project docs; use those.

For UI work, exercise the changed screens once the app can run.

## Scratch space

`.agent/` is the agent dumping ground. Use it for experiments, scratch UI, temporary context, and other throwaway work. Nothing there is product code or project documentation. Do not commit it.

`.local/` is shared working space for the repository owner and agents. It is also not project docs.
