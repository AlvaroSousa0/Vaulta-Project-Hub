# CLAUDE.md — Vaulta Project Hub

## Project overview

Vaulta Project Hub is an independent application for planning, tracking and documenting development of the Vaulta financial product.

The Hub manages the development process. It is not the Vaulta financial application.

## Source of truth

- `PROJECT_SPEC.md` is the primary product specification.
- `ROADMAP.md` defines delivery phases and priorities.
- `README.md` contains project orientation and setup information.
- If implementation and documentation disagree, identify the discrepancy and ask before making a major product or architectural change.

## Working principles

- Work in small, reviewable increments.
- Do not build the entire application in one pass.
- Prefer simple, maintainable solutions over unnecessary abstraction.
- Use modular architecture; do not introduce microservices.
- Do not implement future integrations prematurely.
- Do not invent requirements or silently change the agreed scope.
- Keep frontend, backend, domain and persistence responsibilities clear.
- Use strict TypeScript where applicable.
- Avoid duplicated logic and unnecessary dependencies.
- Keep accessibility and responsive behavior in mind.

## Before implementation

For the initial task:
1. Read `README.md`, `PROJECT_SPEC.md`, `CLAUDE.md` and `ROADMAP.md`.
2. Review the repository and existing code before changing files.
3. Identify ambiguities, contradictions and technical risks.
4. Propose architecture, folder structure and the exact scope of the next increment.
5. Wait for approval before starting a major implementation.

For later tasks, summarize the intended change and inspect relevant code before editing.

## Quality requirements

- Validate untrusted input on the server.
- Handle loading, empty, success and error states.
- Use accessible labels and keyboard navigation where appropriate.
- Add tests for important business rules and non-trivial logic.
- Run relevant linting, type checks and tests after changes.
- Report commands that could not be run and why.
- Never claim tests passed unless they were actually executed.

## Security

- Never commit `.env`, credentials, API keys, tokens or private certificates.
- Keep `.env.example` limited to variable names and safe placeholders.
- Do not expose secrets in logs, UI, generated AI context or error messages.
- Use secure authentication and authorization if/when implemented.
- Use least-privilege permissions for external integrations.
- Do not store access tokens in plaintext.

## Data integrity

- Do not hardcode progress metrics as real project data.
- Clearly label seed or demo data.
- Derive progress from persisted task states and documented rules.
- Do not automatically mark a task complete just because its dependencies are complete.
- Do not delete user-created project data without an explicit action and confirmation.

## Documentation

Update documentation when a change affects:
- Product behavior.
- Architecture.
- Data model.
- API contracts.
- Setup or environment configuration.
- Security assumptions.
- Important technical decisions.

Record meaningful architectural decisions in the Decision Log or its corresponding document.

## Completion report

At the end of each implementation increment, report:
1. What changed.
2. Files created or modified.
3. Important decisions.
4. Tests, lint and type checks actually executed, with results.
5. Known limitations or remaining risks.
6. Recommended next step.

Do not claim a feature is complete if it is only a visual mockup or uses temporary in-memory data.
