# Project configuration (DRAFT, proposed by architecture-as-built on 2026-12-22, commit 987b634)

> Only values proven by the code are filled in. Items marked TODO are human decisions.

## Configuration

- stack: angular
- node-version: "^24.15.0" (package.json `engines`)
- comment-language: english (TODO: confirm)
- specialties: frontend
- paths:
  - architecture: docs/architecture/
  - source: src/
  - unit-tests: next to the code (`src/**/*.spec.ts`)
  - e2e-tests: e2e/
- domains:
  - article: articles, home feed, editor, comments, tags, favorites
  - profile: author profiles, follow, author's articles and favorites
  - settings: edit own account, logout
  - auth: login/register, JWT, session, guards, interceptors

## Business context

Conduit is a social blogging site (RealWorld spec): read and publish Markdown articles, comment, favorite, follow authors. Data comes from the external REST API `api.realworld.show`. Source: README.md, src/app/app.routes.ts.

## Target architecture

**Current state (as-built), not the target:** Angular 22 SPA, standalone components, feature folders (`features/`, `core/`, `shared/`), lazy-loaded routes, RxJS services over `HttpClient`, JWT in localStorage. See docs/architecture/overview.md.
TODO: the team states the target.

## Stack

- Solution layout: `src/app/{core,features,shared}`; e2e in `e2e/`.
- Architecture style: feature-folder SPA; interceptors api → token → error.
- Test frameworks: Vitest (jsdom) for unit tests, Playwright (Chromium) for e2e.
- Commands: `npm ci`, `npm start`, `npm run build`, `npm test`, `npm run test:e2e`, `npm run format:check`.

## Glossary

- Conduit: the application name.
- Slug: URL identifier of an article.
- Feed: articles by authors the user follows (global feed = all articles).
- Favorite: a user's like on an article.
- Tag: label attached to an article.

## Guardrails

TODO: human decision. Candidates seen in the code: JWT stored in localStorage; Markdown must stay sanitized (`DomSanitizer`); no secrets in the repository.

## Platform defaults

TODO: human decision.

## Domain decisions that always require a human

TODO: human decision. Candidates: authorization rules for edit/delete, auth token storage, API base URL per environment.

## Notes

The `implement-*` workflows default to `src/` and `tests/`; here tests are next to the code and in `e2e/`, so their `allowed-files` must be adjusted.
