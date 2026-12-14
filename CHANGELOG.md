## [1.0.1](https://github.com/WYRE-AI/node-mailprotector/compare/v1.0.0...v1.0.1) (2026-08-25)


### Bug Fixes

* migrate to WYRE-AI org (npm scope, ghcr namespace, registry) ([#1](https://github.com/WYRE-AI/node-mailprotector/issues/1)) ([6d69c84](https://github.com/WYRE-AI/node-mailprotector/commit/6d69c84bf2c157ca640395ce3a9e881392abdd72))

# 1.0.0 (2026-08-18)


### Features

* initial Mailprotector SDK — client, 15 resources, full endpoint coverage ([823d2b6](https://github.com/wyre-technology/node-mailprotector/commit/823d2b670d6dc88b00e0421e16319e269890309b))

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
Releases are cut automatically by semantic-release from conventional commits.

## [Unreleased]

### Security

- Bump vite to 7.3.8 (via vitest ^3.2.4) to fix CVE-2026-140097 / GHSA-p4f5-76q4-ffq7 in the dev server (WYREAI-2194).

### Added

- **Release workflow no longer persists a write-scoped git credential across `npm ci`.** The release job declares `contents: write`, which overrides this repo's read-only default workflow permission, so `actions/checkout`'s default persisted credential was write-scoped and lived in `.git/config` through dependency install, build and test — readable by any compromised dependency lifecycle script. `persist-credentials: false` is semantic-release's own documented GitHub Actions recipe; it authenticates its pushes from `GITHUB_TOKEN` directly and never needed the persisted credential. (CWE-250)

- Initial SDK: `MailprotectorClient` with fifteen resource classes (`resellers`,
  `customers`, `domains`, `userGroups`, `users`, `managers`, `messages`,
  `allowBlockRules`, `configuration`, `logs`, `statements`, `emailRouting`,
  `userSyncs`, `notificationDestinations`, `results`) covering every documented
  Mailprotector API endpoint.
- Native-fetch `HttpClient` with Bearer auth, token-bucket rate limiting
  (25 req / 5 s), per-request timeout, and exponential-backoff retries
  (network errors, 429 with Retry-After, 5xx).
- Typed error hierarchy: `MailprotectorError` → `AuthenticationError`,
  `ForbiddenError`, `NotFoundError`, `ValidationError`, `RateLimitError`,
  `ServerError`.
- Scope helpers (`scopePath`, `EntityScope` and friends) for the multi-scope
  operations (messages, allow/block rules, logs, configuration, statements,
  email routing).
- Vitest + MSW test suite covering every resource's happy paths plus
  401/404/429 error handling; fixtures drawn from the vendor's documented
  example responses.
