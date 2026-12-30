# AGENTS.md — RoomCraft Frontend

## Project and tooling

RoomCraft is a client-rendered Angular application for 3D interior design,
developed for the AWS Amplify hackathon. Keep the frontend and infrastructure
in this repository. The Angular project is `roomCraft` and the npm package is
`room-craft`.

- Use Node.js 24 (24.19.0 verified locally). The repository does not pin a Node patch version.
- Use npm 11.17.0 as declared in `package.json` and preserve `package-lock.json`.
- Angular 22.3, TypeScript 6, Angular Router, Signals, and RxJS.
- Tailwind CSS 4 through PostCSS and component CSS.
- Vitest, jsdom, and Angular TestBed for unit tests.

Check `package.json`, `angular.json`, and the TypeScript configs before
assuming a dependency, builder, or path alias is available.

## Project structure

- `src/main.ts` bootstraps the standalone application.
- `src/app/app.config.ts` registers application providers.
- `src/app/app.routes.ts` defines client-side routes.
- `src/app/app.ts`, `app.html`, and `app.css` define the root component.
- Keep feature code under `src/app/` and colocate tests in `*.spec.ts` files.
- Use `src/styles.css` for Tailwind, global styles, and shared design tokens.
- Place public static assets in `public/`. Never put secrets there.
- Keep generated build output in `dist/` out of version control.

## Available commands

Run commands from the repository root.

- `npm start` starts the Angular development server.
- `npm run watch` rebuilds the development bundle on changes.
- `npm test -- --watch=false` runs the unit suite once.
- `npm run build` builds the production app into `dist/roomCraft/browser/`.
- `npm audit --omit=dev --audit-level=high` audits production dependencies.

There is no lint script. Installing with `npm ci` requires explicit user approval.

## Working practices

- Review the relevant implementation and documentation before making changes.
- Keep changes focused on the requested task.
- Preserve the user's existing changes.
- Reuse existing components, services, models, stores, and utilities.
- Use judgment for routine details and ask about product decisions
  that cannot be inferred from context.
- Do not create branches or make commits.
- Do not push or deploy without user approval.

## Architecture and code quality

- Apply SOLID and clean code principles.
- Choose design patterns appropriate to the problem.
- Keep responsibilities clear, cohesion high, and coupling low.
- Avoid duplication, unnecessary abstractions, and circular dependencies.
- No function or method may exceed 200 lines of code.
- Split long functions by responsibility.
- Do not compress statements or sacrifice readability to meet the limit.
- Maintain strict typing and avoid `any` or casts that hide errors.
- Use relative imports unless the project defines a matching path alias.
- Follow `.editorconfig` and the existing formatting configuration.

## Angular conventions

- Follow the conventions of the Angular version used by the project.
- Follow the standalone application's patterns for dependency injection, signals,
  derived values, inputs, and outputs.
- Keep components focused on presentation and interaction.
- Centralize HTTP calls in the appropriate services.
- Keep local UI state in signals and use `computed` for derived values.
- Use RxJS for asynchronous streams and clean up subscriptions on destruction.
- Keep geometry and layout calculations independent of Angular components so
  unit tests can cover them without a browser or GPU.

## Code language

- Write all code in English.
- Use English for variable, function, method, class, interface, type,
  property, and new file names.
- Write comments, docstrings, and test descriptions in English.
- Write all AGENTS.md files in English.

## Styling and accessibility

- Use Tailwind utilities and shared theme values. Define new reusable design
  tokens centrally in `src/styles.css` when the design calls for them.
- Avoid hardcoded design values in templates, inline styles, or TypeScript.
  Keep runtime measurements such as canvas size separate from theme values.
- Reuse components and styles. Support mobile and desktop layouts.
- Preserve semantic HTML, accessible labels, visible focus, and keyboard navigation.
- Cover loading, empty, error, and success states where relevant.

## 3D and browser interactions

- Verify installed dependencies before choosing a rendering library.
- When adding a 3D viewer, isolate rendering from editor state. Keep units and
  coordinate conventions consistent across rendering, editing, and persistence.
- Release animation frames, event listeners, observers, and GPU resources when
  leaving the view. Handle asset failures and unsupported browser capabilities.
- Test pointer, touch, and keyboard interactions in a real browser when relevant.
  jsdom tests alone cannot verify rendering or GPU behavior.
- Only include assets that can be redistributed with the public project.

## Hosting and infrastructure

AWS Amplify Gen 3 is the planned hosting target. Terraform is planned under
`terraform/`. Check the repository before assuming either is configured.

- Read `agents/aws/AGENTS.md` for AWS work. Use the AWS Amplify skill for Amplify tasks.
- Keep the Angular build output and the hosting configuration in sync.
  Verify that direct visits and refreshes on client routes load `index.html`
  while static assets resolve to their own files.
- Keep credentials, private keys, Terraform state, and sensitive variable files
  out of Git and browser bundles. Treat frontend configuration as public.
- Do not manage the same resource through both Terraform and Amplify.

## Removing obsolete code

- When adding or replacing code, remove any code made obsolete by that change
  in the same delivery.
- Remove superseded implementations, unused imports, and any methods,
  properties, styles, components, or files that are no longer needed.
- Verify that removed code has no remaining uses and update or remove
  the corresponding tests and references.
- Do not retain previous implementations as commented-out code.
- Respect restrictions on scripts, dependencies, and configuration during cleanup.

## Actions requiring explicit approval

The following actions require prior, explicit user approval.

- Creating scripts, including temporary or helper scripts.
- Adding, installing, updating, removing, or replacing dependencies.
- Modifying `package.json`, `package-lock.json`, or other manifests and lockfiles.
- Modifying `angular.json`, `tsconfig*.json`, or other configuration files.
- Modifying CI/CD workflows or deployment configuration.

If a solution requires any of these actions, explain the specific change and
ask for permission before proceeding. A general request to implement a feature
or fix a problem does not implicitly authorize these changes.

## Required validation before delivery

- For code changes, run the full unit test suite and production build.
- Check configured CI workflows when available. For documentation-only changes,
  verify content and diff scope instead of running the application suite.
- Run applicable checks against the final changes, wait for completion,
  and review the results.
- Do not consider the work complete while checks are failing or pending.
- Do not skip or disable tests or weaken checks to make them pass.
- Do not change dependencies or configuration to resolve failures without
  the required explicit approval.
- Add or update tests when behavior changes.
- Verify visual changes on mobile and desktop.
- Report errors or blockers that prevent validation from completing.
- Distinguish local checks from actual remote CI results.

## Delivery communication

Respond to the user in Spanish. Briefly describe what changed, what obsolete
code was removed, which tests ran and their results, the CI outcome, and any
remaining blockers or limitations.
