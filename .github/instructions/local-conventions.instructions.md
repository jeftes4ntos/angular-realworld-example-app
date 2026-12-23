---
applyTo: '**'
description: "Conventions observed in this repository's code (architecture-as-built). Follow them when adding or changing code."
---

# Conventions of this repository

## Where code goes

- Business areas live in `src/app/features/<area>/` with `pages/`, `components/`, `services/`, `models/`. Reference: `src/app/features/article/`, `src/app/features/profile/`.
- App-wide infrastructure (auth, interceptors, layout, base models) goes in `src/app/core/`; reusable UI in `src/app/shared/`.
- Pages are standalone components with a **default export**, lazy-loaded with `loadComponent: () => import(...)` in `src/app/app.routes.ts`. A feature with child routes exports a default `Routes` array (`profile/profile.routes.ts`).
- Standalone components only; list dependencies in `imports: [...]`. Selectors are `app-*`.

## Naming

Files are kebab-case with a kind suffix: `*.component.ts`, `*.service.ts`, `*.model.ts`, `*.pipe.ts`, `*.directive.ts`, specs `*.spec.ts` next to the file. Services are `@Injectable({ providedIn: 'root' })` named `<Noun>Service`.

## Calling the API

- Services use `HttpClient` with a relative URL (the `apiInterceptor` adds the base URL) and unwrap the envelope with `map(data => data.article)`. Reference: `articles.service.ts`, `profile.service.ts`.
- Never put the token or base URL in a service: the interceptors do it.
- Components subscribe with `takeUntilDestroyed(this.destroyRef)` (`destroyRef = inject(DestroyRef)`). Reference: `settings.component.ts`.

## Forms and errors

- Typed reactive forms (`FormGroup<Interface>`, `nonNullable: true`). On error, store the error body in `errors: Errors` and render `<app-list-errors>`; reset `isSubmitting`. Reference: `auth.component.ts`, `editor.component.ts`.
- Auth-dependent buttons check `UserService.isAuthenticated` and redirect anonymous users (`follow-button.component.ts`, `favorite-button.component.ts`). Route protection uses an inline `canActivate` calling `UserService`.

## Tests

- Unit tests: Vitest + jsdom, `*.spec.ts` next to the service (`src/app/**/services/*.spec.ts`). Only services have unit tests today.
- E2E: Playwright in `e2e/*.spec.ts`, helpers in `e2e/*.ts` (`auth.ts`, `articles.ts`); they hit the external API, run serially.
- Commands: `npm test`, `npm run test:e2e`, `npm run format:check`. Run Prettier before committing (Husky + lint-staged do it).

## Pitfalls observed (do not copy)

- `// @ts-ignore` in `articles.service.ts` and `Object` typed parameters in `home.component.ts`.
- `settings.component.ts` passes an `Observable` cast to `Partial<User>` to `patchValue`.
- Circular imports between `features/article` and `features/profile`.
- Constructor injection and `inject()` are both used; prefer `inject()` for new code only if the surrounding file does (both are present, e.g. `home.component.ts`).
