# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository

Single-package repository providing **utilities for writing tests with Playwright**. Published as `@cronn/playwright-utils`. The package lives at the repository root; the VitePress documentation site lives in `docs/`.

## Tooling

- Always use Turborepo to run tasks including dependencies
- Build: `tsdown` (ESM-only, `publint` and `attw` checks run as part of the build)
- Lint: Oxlint with type-aware rules (config in `oxlint.config.ts`), format: `oxfmt`, unused code: `knip`

## Tests

- Unit tests: Vitest, located in `src/**/*.test.ts` (`pnpm turbo test:unit`)
- Integration tests: Playwright, located in `tests/**/*.spec.ts` (`pnpm turbo test:integration`)

## Conventions

- Use Conventional Commits
- Use `kebab-case` for directory and file names
- Use `UPPER_CASE` for naming top-level constants

## Documentation

- Add JSDoc with examples for public APIs
- Document interfaces and types only when they are not self-descriptive
- Do not include implementation details which are likely to change

## Before committing

- Run `pnpm turbo fix`
- Adding a user-visible change? Run `pnpm changeset add` to add a changeset entry

## GitHub Pull Requests

- Self-assign the PR
- Provide a short paragraph summarizing the introduced changes
- For features, include only changes affecting consumers of the library
- Provide a simple example demonstrating the changes
- Reference related GitHub issues closed by the changes
