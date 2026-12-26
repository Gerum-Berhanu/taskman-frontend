# Prompt blueprint

This file is for the human writing prompts. Agents start at [AGENTS.md](../AGENTS.md) and follow the project docs from there.

Use this shape when you ask an agent to change the project. Keep the prompt short. The docs already hold the rules.

## Template

```text
Follow AGENTS.md.

Goal:
<one outcome>

Description:
<what to include, and what to leave out>

Done when:
<how we will know it worked>
```

## Example

```text
Follow AGENTS.md.

Goal:
Scaffold the Vue app so it runs locally with the planned stack.

Description:
Include Vite, TypeScript, Tailwind, shadcn-vue, Vue Router, TanStack Vue Query, a theme toggle, and the /api proxy.
Leave product features such as login and workspaces for later. This is just a scaffolding phase.

Done when:
The dev server starts, the shell follows the design docs, and light/dark works on a wide and a narrow viewport.
```

## Notes

Ask for one implementation, or a short sequence of implementations. The agent follows [workflow.md](workflow.md): it decides ordinary questions itself and asks only when it needs your opinion.

Do not paste the design, architecture, or client rules into the prompt. Point at `AGENTS.md` and state the goal.

If the request is only a question, say so. Do not ask for a plan and a code change in the same breath unless you want both.
