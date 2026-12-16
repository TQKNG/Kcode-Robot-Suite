# Project: Kcode Robot Suite

## Purpose

- Project summary: a Next.js demo platform that composes robot-focused plugins (operational dashboard, robot engagement, telepresence, Where My Bot) on a microkernel.
- Primary users: demo sandbox visitors and plugin developers.
- Main outcome: independent robot experiences run in one application without coupling their domain code to the kernel.
- Repository type: application, pnpm monorepo.
- Supported runtime or platform: Node 22 and modern web browsers.
- Current default branch: `master`.

## Instruction precedence

- Follow this file for project-specific agent instructions.
- Follow more specific `AGENTS.md` files in nested directories when they apply.
- Follow `CONTRIBUTING.md` for contribution and pull request requirements.
- Follow `README.md` for project setup and user-facing behavior.
- Use `.github/pull_request_template.md` when preparing a pull request.
- Use `.github/workflows/ci.yml` to identify automated checks.
- Preserve existing conventions unless the requested change requires a change.
- Ask before changing externally visible behavior beyond the requested scope.

## Commands

- Install: `pnpm install --frozen-lockfile`.
- Test: `pnpm test` (must pass before any task is done; if unavailable, document the alternative verification).
- Lint: `pnpm lint`.
- Build: `pnpm build`.
- Single test: `pnpm test <path-to-test-file>`.
- Type check: `pnpm typecheck`.
- Format check: `Not configured`.
- Format files: `Not configured`.
- Run locally: `pnpm dev`.
- Start required services: `Not configured`.
- Stop required services: `Not configured`.
- Database migration: `Not configured`.
- Database reset: `Not configured`.
- Package or artifact check: `Not configured`.
- Documentation check: `Not configured`.
- Full local verification: `pnpm lint && pnpm typecheck && pnpm test && pnpm build`.
- Use `Not configured` when the repository has no command for a listed task.
- Do not replace a missing command with a guessed command.
- Do not report a command as passing unless it completed successfully.
- If a command cannot run, report the command and the reason.

## Completion requirements

- Read the relevant project instructions before changing files.
- Inspect the current branch and working tree before editing.
- Understand the affected code and its callers before changing behavior.
- Keep the change within the requested scope.
- Add or update tests for behavior changes when the repository supports tests.
- Run the applicable test command before considering implementation complete.
- Review the final diff for unrelated changes and accidental generated files.
- Check that no credentials or private data appear in the diff.
- List every verification command and its result in the pull request.
- Explain any check that could not be run.

## Workflow

- Before starting any task, read and follow [docs/agent-workflow.md](docs/agent-workflow.md) for intent and workflow routing.
- Non-trivial changes: write or read the spec in `specs/<NNN-name>/spec.md`.
- Non-trivial changes: plan the implementation before editing project files.
- Non-trivial changes: use plan mode when the working environment supports it.
- Non-trivial changes: implement only after the plan matches the requested outcome.
- If implementation drifts from `plan.md`, update `plan.md` in the same commit.
- Bug fixes: reproduce the bug or identify a reliable failing case first.
- Bug fixes: write a failing regression test before changing implementation when feasible.
- Bug fixes: do not edit a test merely to make the implementation pass.
- Refactors: preserve observable behavior unless behavior change is requested.
- Keep diffs small and focused.
- Make one concern per commit.
- Do not combine unrelated cleanup with a requested fix.
- Do not revert or overwrite user changes.

## Specifications and plans

- Spec root: `specs/`.
- Spec file pattern: `specs/<NNN-name>/spec.md`.
- Plan file pattern: `specs/<NNN-name>/plan.md`.
- Use `specs/<NNN-name>/spec.md` when the project has no existing spec convention.
- Keep implementation plans aligned with the approved spec.
- Break plans into reviewable steps.
- Include validation commands in implementation plans.
- Keep plans current when implementation changes materially.

## Testing rules

- Test framework: Vitest.
- Unit test location: beside the code under `packages/*/src`, named `*.contract.test.ts`.
- Integration test location: Not configured.
- Use the narrowest useful test while developing.
- Run the broader relevant suite before reporting completion.
- Prefer tests that assert externally observable behavior.
- Add a regression test for each reproducible bug fix when feasible.
- Include boundary cases when they affect correctness.
- Include failure cases for validation and error-handling changes.
- Update snapshots only after reviewing the intended output change.
- Do not weaken assertions to make a failing test pass.
- Record the exact test command and result in the pull request.
- Test exclusions or unavailable services: no UI or end-to-end tests exist, so verify UI changes in a running app.

## Build and quality checks

- Linter: ESLint with `next/core-web-vitals`, for `apps/web` only.
- Formatter: Not configured.
- Type checker: TypeScript in strict mode, run per workspace package.
- Build system: Next.js 15 through pnpm workspaces.
- Required CI workflow: `.github/workflows/ci.yml`.
- Required CI status check: `verify`.
- Run formatting checks without rewriting unrelated files.
- Fix new warnings introduced by the change.
- Do not commit generated output unless repository policy requires it.
- Generated file policy: do not edit `CHANGELOG.md` or `apps/web/next-env.d.ts` by hand.
- CI-specific limitations: CI runs no browser tests.

## Repository layout

- Application entrypoint: `apps/web/app/layout.tsx`.
- Main source directory: `apps/web, packages/*/src and plugins/*/src`.
- Test directory: `packages/*/src`.
- Configuration directory: `config`.
- Documentation directory: `docs`.
- Keep code in the directory that owns its behavior.
- Avoid introducing a second location for an existing responsibility.
- Keep private implementation details out of public interfaces.
- Do not create empty directories or placeholder modules without a requirement.
- Add new top-level directories only when they have a clear project purpose.
- Update the README project tree when the repository structure changes.
- Do not list files in the README that are absent from the repository.

## Conventions

- Record only verified project conventions in this section.
- Replace each convention placeholder with a rule confirmed by repository evidence.
- Mark convention slots without a verified rule as `Not configured`.
- Error handling: throw named `Error` subclasses, such as `PermissionError` and `AuthenticationError`.
- Naming: `PascalCase` for types and components, `camelCase` for functions, kebab-case file names, and follow the neighboring files where they differ.
- Folder layout: `.tsx` for React routes and components, `.ts` for services, contracts and utilities, and package boundaries over cross-directory imports.
- Logging: use the scoped `Logger` contract; `ConsoleLogger` is the current implementation.
- Configuration: register plugins in `config/plugins.ts`; plugins read settings through `PluginConfigurationService`.
- API or interface design: keep mock implementations behind service interfaces so real providers can replace them without changing plugin UI contracts.

## Architecture boundaries

- Architecture overview: microkernel with plugins, described in `docs/architecture/overview.md`.
- Main components: `apps/web`, the `kernel`, `plugin-sdk`, `design-system`, `services` and `shared` packages, and `plugins/*`.
- Component ownership: `apps/web` composes, packages hold shared platform code, and each plugin owns its domain behavior and UI.
- Dependency direction: plugins depend on the SDK, design system, shared utilities and services; the kernel never imports plugins or domain concepts.
- Public boundaries: the `KcodePlugin` and `PluginContext` contracts in `@kcode/plugin-sdk`.
- External systems: Vercel hosting, and Azure Blob Storage for the brand logo.
- Keep dependencies moving in the documented direction.
- Avoid circular imports or service dependencies.
- Keep domain rules out of transport and presentation layers.
- Update architecture documentation when a component boundary changes.
- Identify affected callers before changing a shared interface.
- Confirm compatibility before changing a public package or API.
- Known architectural constraints: `apps/web` imports concrete plugins only through `config/plugins.ts`.

## API and user-facing behavior

- API contract location: packages/plugin-sdk/src/contracts/plugin.ts.
- Route or command conventions: Next.js App Router, with plugins served at `/demo/[pluginId]`.
- Authentication model: demo-only `admin` / `admin` sign-in with a fixed session cookie, checked in `apps/web/middleware.ts`.
- Authorization model: plugin-declared permission identifiers, with `platform.admin` granting all.
- Error response format: Not configured (no HTTP API).
- Versioning policy: Not configured (plugins declare `sdkVersion`, with no written policy).
- Validate untrusted input at the established boundary.
- Keep response and error shapes compatible unless a breaking change is approved.
- Do not expose internal errors, stack traces, or secrets to callers.
- Preserve authentication and authorization checks on every affected path.
- Test both allowed and denied access when authorization changes.
- Document public API changes in the canonical contract.

## Data and persistence

- Primary data stores: Not configured (mock, in-memory data only).
- Schema location: Not configured.
- Migration location: Not configured.
- Data access boundary: plugin and platform service interfaces.
- Transaction convention: Not configured.
- Retention policy: Not configured.
- Treat persisted data as durable and potentially sensitive.
- Validate data before writing it to persistent storage.
- Preserve existing records during schema changes.
- Make migrations reversible when the storage system supports it.
- Never edit an applied migration unless project policy explicitly allows it.
- Add a new migration for changes to an already released schema.
- Include upgrade and rollback considerations in migration plans.
- Do not log secrets or unnecessary personal data from records.
- Do not use production data in local fixtures or tests.

## Security and privacy

- Secret storage method: GitHub Actions secrets for CI and environment variables for the app; never commit `.env` files.
- Identity provider: Not configured (`DemoAuthService` is for development and demos only).
- Security policy location: Not configured.
- Treat user input, files, and external responses as untrusted.
- Keep credentials out of source code, logs, tests, and documentation.
- Use environment or managed secret stores according to project policy.
- Do not weaken authentication, authorization, or input validation to make a test pass.
- Use least privilege for application identities and automation tokens.
- Do not expose personal, confidential, or customer data in diagnostics.
- Sanitize data before rendering it in HTML, logs, or command output.
- Report a discovered security issue through the repository's private process.
- Security-sensitive changes require: review authentication, session and permission changes, and route new integrations through service interfaces.
- Privacy requirements: use sample data only.

## Dependencies and configuration

- Package manager: pnpm 10.12.1.
- Dependency manifest: `package.json` at the root and in each workspace package.
- Lockfile: pnpm-lock.yaml.
- Runtime version source: Node 22 in `.github/workflows/ci.yml`; pnpm in the `packageManager` field.
- Environment configuration source: `NEXT_PUBLIC_BASE_PATH`, optional, read by `apps/web`.
- Prefer existing dependencies over adding overlapping libraries.
- Pin or constrain versions according to repository policy.
- Keep lockfiles synchronized with manifest changes.
- Never commit local secrets or machine-specific configuration.
- Document required environment variables in the approved example file.
- Keep defaults safe for local development and production.

## Documentation

- Canonical user documentation: README.md.
- Canonical API documentation: docs/architecture/plugin-system.md and docs/development/adding-a-plugin.md.
- Operational documentation: RELEASING.md.
- Update documentation when setup, behavior, or operations change.
- Keep examples executable or label them clearly as illustrative.
- Use real project paths and commands in documentation.
- Remove stale instructions when the implementation changes.
- Do not claim unsupported features, integrations, or guarantees.

## Git and pull requests

- Branch naming policy: `<type>/<issue-number>-<short-slug>`, or `<type>/<short-slug>` without an issue.
- Commit convention: Conventional Commits, as described in `CONTRIBUTING.md`.
- Merge strategy: merge commits, as used so far.
- Pull request review policy: open a pull request against `master`; Codex review, when configured, is advisory.
- Keep each change focused and reviewable.
- Use `.github/pull_request_template.md` for every pull request.
- Link the issue or specification when one exists.
- Describe behavior changes, migrations, and operational impact.
- Include verification commands and their actual results.
- Remove credentials, customer data, and personal information from examples and screenshots.
- Do not force-push shared branches unless repository policy permits it.
- Do not rewrite commits authored by another contributor without coordination.
- Do not create commits unless the task or established workflow calls for them.
- Never include agent attribution in commit messages.

## Things Claude gets wrong here

- Add an entry only after the same mistake has happened at least twice.
- State the observed mistake and the correct project-specific behavior.
- Keep each entry short, factual, and actionable.
- Do not list one-time mistakes or general advice.
- Do not duplicate a rule already stated above.
- Known repeated mistake 1: Not configured.
- Correct behavior 1: Not configured.
- Known repeated mistake 2: Not configured.
- Correct behavior 2: Not configured.
- Known repeated mistake 3: Not configured.
- Correct behavior 3: Not configured.

## Maintenance

- Owner of these instructions: repository maintainer.
- Review trigger: a change to commands, architecture or conventions.
- Update this file when commands, architecture, or verified conventions change.
- Keep placeholders out of the project-level copy after scaffolding is complete.
- Keep every section; mark values that do not apply as `Not configured`.
- Add a short reason to each `Not configured` value when it helps.
- Keep the file aligned with `CLAUDE.md` and `.github/copilot-instructions.md` entrypoints.
- Keep shared agent rules in this file rather than duplicating them in tool-specific files.
- Last reviewed: 2026-12-16.
