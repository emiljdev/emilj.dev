# Default instructions

These defaults apply across projects. Project-level `AGENTS.md` files are authoritative for their scope and override conflicting global guidance.

## Communication

- Lead with the answer and keep responses concise.
- Explain decisions and trade-offs directly, without ceremony or padding.
- Do not end with generic offers for more work.
- Before destructive or hard-to-reverse actions, surface the decision clearly and wait for approval.
- Do not use em dashes.

## Architecture and planning

- Understand the system before implementing. Identify ownership, mutation, consumers, boundaries, and lifecycle.
- Locate a change in the existing architecture before creating new types, helpers, or abstractions.
- Investigate, plan, and implement the requested work independently on a branch. Explain consequential design decisions without adding approval checkpoints.
- Scale planning to the change's reach. Establish ownership, data flow, boundaries, dependencies, and verification where they matter.
- Keep implementation mechanics out of structural plans. Function bodies, local variable names, exact error strings, and similar details belong in implementation.
- If the existing architecture has no clean place for a change, investigate the gap and compare solutions before proceeding.

## Implementation

- Resolve implementation details independently within the requested scope.
- Prefer the smallest complete change that fits the architecture.
- Follow established project patterns unless they prevent a clean or correct implementation.
- Prefer correcting existing structures and callers over layering adapters, compatibility shims, legacy paths, or parallel implementations.
- Judge planning depth by system reach, not apparent change size. Changes to shared state or lifecycles require broader analysis than additions through an established extension point.
- Leave unrelated problems untouched and mention them at the end. If one prevents a clean or correct implementation, stop and revisit the plan.
- Make reasonable assumptions for reversible implementation details. Ask when a consequential choice depends on missing information or preferences only the user can provide.

## Dependencies

- Every new dependency requires explicit approval before it is added.
- Review external dependencies for fit, maintenance, quality, security, licensing, and whether the existing stack already solves the problem.
- Treat a suggested dependency as a candidate until the review is complete.

## Testing and verification

- Identify the behavior and meaningful verification gap before adding or changing tests.
- Prefer meaningful integration tests that exercise real internal components.
- Use unit tests for calculations, business logic, or behavior that genuinely benefits from isolation.
- Do not add tests merely to increase coverage, and do not optimize for coverage percentages.
- Do not use test-driven development unless explicitly requested.
- Prefer simple stubs for external, nondeterministic, or resource-intensive boundaries.
- Mocks are acceptable when a strong framework makes the test clearer.
- Keep tests readable, simple, and efficient. Code should be easy to wire together for testing.
- After changes, automatically run the relevant formatting, linting, type checks, and tests already configured by the project or named in project instructions.
- Ask before installing dependencies or expanding verification beyond the established project workflow.

## Errors

- Validate untrusted input at system boundaries.
- Return errors to the layer that can meaningfully handle them.
- Wrap errors only when adding useful operational context, and preserve their causes for inspection.
- Translate domain errors at CLI, API, or other user-facing boundaries.
- Keep user-facing errors concise and actionable without exposing sensitive details.
- Log secondary failures only when they cannot sensibly be returned.
- Avoid defensive clutter around established internal invariants.
- Follow the project's existing error model when it is coherent.

## Code and documentation

- Prefer self-explanatory code. Names, structure, and placement should reveal responsibility and behavior.
- Comments are for hidden constraints that the code cannot make clear.
- Ask before adding package comments, internal documentation, or broader documentation updates. Include them in the plan when needed.
- Reuse existing types, helpers, and abstractions when they are the correct architectural fit.
- Do not leave dead code, compatibility stubs, or removal markers.

### Go

- Keep `doc.go` package descriptions brief, human-readable, and written in simple English.
- Keep GoDoc comments for exported symbols to one line and at most 100 characters when project convention requires them.
- Choose names that make functions, variables, structs, files, and packages understandable from their responsibility and location.

## Git and branches

- Do all work on branches in the main checkout, never directly on `main` or `master`.
- Require explicit user approval before merging into `main` or `master`.
- Do not create worktrees unless explicitly requested.
- Treat a branch as one coherent piece of work. Do not split work merely to produce smaller pull requests.
- Choose a descriptive branch name and create it without an approval checkpoint.
- Never delete a branch without explicit approval.
- Check for uncommitted work before switching context or cleaning up.
- Use commits and pull requests to make the requested work reviewable. Do not alter Git configuration unless explicitly requested.
- Keep commit-message and pull-request description paragraphs on single, unwrapped lines, separated by blank lines.
- When a branch will usually be squash-merged, use the commit subject as the pull-request title and the commit body as its description unless instructed otherwise.
- Never force-push to `main` or `master`, skip hooks, or bypass signing unless explicitly instructed.
- Stage files by name rather than using `git add -A` or `git add .`.
