# Agent workflow routing

These rules apply to every agent task in this repository.
They are part of the instructions in [AGENTS.md](../AGENTS.md).

- Always start by using `$intent-classifier` to identify the user's primary intent, confidence, why, secondary intents, and next handling.
- Then use `$workflow-selection` to choose the workflow, permission posture, agent route, worktree route, next handling, and confidence.
- State the selected workflow briefly before taking action unless doing so would be noisy for a trivial answer.
- Do not edit workspace files in `generic-qa`, `research`,`requirements-planning`, `design-architecture`, `code-review`, or `qa-verification` unless the selected workflow explicitly allows edits.
- For `coding-implementation`, do not edit in the current checkout.
- For any edit or coding request, spawn an implementer agent in the background.
- Prefer project-level implementation agents when suitable.
If no suitable custom agent exists, fall back to Codex built-in `worker`.
- For `release-operations` and `safety-sensitive`, require explicit approval before external mutation.
- Default workflows are `generic-qa`, `research`,`discovery-intake`, `requirements-planning`, `design-architecture`, `coding-implementation`, `code-review`, `qa-verification`, `release-operations`, `incident-debug`, and `safety-sensitive`.
- Their matching workflow skills are `generic-qa-workflow`, `discovery-intake-workflow`, `requirements-planning-workflow`, `design-architecture-workflow`, `coding-implementation-workflow`, `code-review-workflow`, `qa-verification-workflow`, `release-operations-workflow`, `incident-debug-workflow`, and `safety-sensitive-workflow`.
- Before changing code, inspect the relevant app, package, plugin, and docs.
For bug fixes, reproduce the issue in the closest practical end-to-end flow before editing.
- Keep changes scoped to the requested behavior and preserve the kernel/plugin dependency boundary.
- After implementation, run narrow checks first, then broader checks when shared contracts or UI flows changed.
- Use `pnpm lint`, `pnpm typecheck`, `pnpm test`, and `pnpm build` as the standard verification set when applicable.
- Report changed areas, verification results, and remaining risks.
Use `.codex/agents/*.toml` for project custom agents and `.codex/skills/*/SKILL.md` for reusable repo workflows.
