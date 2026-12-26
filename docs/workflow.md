# Development Workflow

AI agents follow this workflow when implementing changes.

Work follows [design.md](design.md), [architecture.md](architecture.md), and [client.md](client.md). Commit messages follow [standards/conventions.md](standards/conventions.md).

Pull requests are rare. Do not open one unless asked. If a pull request is requested, follow the pull request notes in [standards/conventions.md](standards/conventions.md).

## Decisions

Decide ordinary questions yourself from the request, the code, and the docs. Ask the repository owner only when you cannot or do not want to decide, including in the middle of an implementation.

## 1. Plan

Understand the request. Inspect the relevant code and documentation. Identify dependencies and constraints.

If the request needs more than one implementation, write a modular sequential plan. Each item has one objective and a verifiable outcome.

Present the plan, then implement. Ask before starting only when a choice needs the owner's opinion.

## 2. Implement

Work on one implementation at a time.

Stay inside the requested scope. If a choice needs the owner's opinion, stop and ask.

## 3. Verify

Check the implementation against its intended outcome. Run the project's quality checks. For UI work, exercise the changed screens.

Update documentation when the change makes an existing doc wrong or incomplete. Write those docs according to [standards/philosophy.md](standards/philosophy.md).

When verification succeeds, create a git commit for that implementation. The repository owner is the sole author. Do not name the agent as author or co-author, and do not add a co-author trailer.

## 4. Review

Present the result: what changed, how it was verified, the commit, and any leftover issues.

Continue to the next implementation unless a remaining choice needs the owner's opinion.

## 5. Complete

The request is complete when every planned implementation has been verified and committed.

Present a short completion report covering the changes, verification, and any outstanding issues.
