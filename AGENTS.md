# AGENTS.md

Guide for AI agents and humans who change this repository.

## Project

GraphQL wrapper for pokeapi.co. It runs as Vercel Functions. The static page in `public/` is the homepage.

| Path                           | Purpose                                                     |
| ------------------------------ | ----------------------------------------------------------- |
| `api/graphql.js`               | Apollo Server 5 handler. Custom code, no framework adapter. |
| `api/index.js`, `api/badge.js` | Small JSON endpoints. They call `utils`.                    |
| `typeDefs/`, `resolvers/`      | GraphQL schema and resolvers.                               |
| `requests/`                    | Calls to PokeAPI through `pokedex-promise-v2`.              |
| `utils/index.js`               | Shared helpers. Every function imports this file.           |
| `public/`                      | Static homepage. Built by Tailwind and `ejs`.               |

## Commands

- Install: `npm ci`
- Build: `npm run build`
- Lint: `npx eslint .`
- Run locally: `npm start` (runs `vercel dev`, needs `vercel login`)

## Rules

- Use npm only. Do not add `yarn.lock`.
- Pin every dependency to an exact version. Never use `^` or `~`. `.npmrc` sets `save-exact=true`, so `npm install <package>` saves an exact version. A range let `graphql` 16.14 in and broke the Stellate push.
- Fix a vulnerable transitive package with a range-scoped override and an exact version, for example `"tar@>=7.0.0 <7.5.22": "7.5.22"` in `overrides`. The key limits the override to the vulnerable range, so other versions stay as they are. Stay inside the same major version unless the section "Overrides that cross a major version" lists it. A range key can fail silently when the parent pins its dependency (`axios@<1.0.0` never applied to `pokedex-promise-v2`'s `^0.21.1`; the lockfile kept 0.21.4 and `npm ci` failed). If `npm ls <package>` still shows the old version, scope the override under the parent, for example `"stellate": { "http-proxy-middleware": "3.0.11" }`. Then delete the stale entries from `package-lock.json` and run `npm install`. Check with `npm audit`, then test the build, lint and the Stellate dry run.
- The Node version is in `engines.node` in `package.json`. CI and Vercel read it. Do not set it anywhere else.
- Pin each GitHub Action to a commit SHA. Add the version in a comment.
- Dependabot opens the update PRs. See `.github/dependabot.yml`. It ignores the major versions of the held-back packages.

## Packages that are held back

Do not upgrade these packages until the reason is gone.

| Package              | Held at | Reason                                                                                                                                                                                                                                                                                                                                      |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pokedex-promise-v2` | 3.x     | Version 4 is ESM-only. Vercel loads the functions as CommonJS. All functions returned 500.                                                                                                                                                                                                                                                  |
| `graphql`            | 16.13.x | `graphql` 16.14 adds a location (`DIRECTIVE_DEFINITION`) to the built-in `@deprecated` directive. The Stellate CLI bundles `graphql` 16.12 and fails on our schema with `Unexpected invariant triggered`, so `stellate push` fails in CI. Remove the pin when the Stellate CLI bundles 16.14 or newer. Apollo Server 5 also needs `^16.11`. |
| `eslint`             | 9.x     | `eslint-plugin-import` does not support version 10.                                                                                                                                                                                                                                                                                         |

## Case: dependency upgrade caused a production outage

Date: 2026-11-04. PR #110 upgraded all packages. The local build and lint passed. Production returned `500 FUNCTION_INVOCATION_FAILED` on every function.

Cause: `pokedex-promise-v2` 4 is ESM-only. Every function imports `utils`, and `utils` imports this package. PR #112 reverted it.

Confirmed log from the PR #113 preview, with `engines.node` set to `26.x`:

```
Error [ERR_REQUIRE_ESM]: require() of ES Module /var/task/node_modules/pokedex-promise-v2/dist/src/index.js from /var/task/utils/index.js not supported.
```

The Vercel runtime wrapper (`/opt/rust/nodejs.js`) does not allow `require()` of ESM. A local `require()` works on Node 22, 24 and 26. Do not use a local test to decide if an ESM-only package is safe.

To use an ESM-only package, migrate the project to ESM first. This means `"type": "module"` in `package.json` and `.js` extensions on every relative import. Test it on a Vercel preview.

Why the checks did not catch it:

- The local test bundled all code with esbuild. This hides the ESM and CommonJS problem.
- The Vercel preview deploy was not tested before the merge.
- The `/api` endpoint does not use Apollo. Its failure showed that the cause was in the shared import, not in the Apollo handler.

Side effects of the same upgrade:

- Apollo Server 4 and later enables CSRF prevention. A GET request or a `text/plain` POST returns 400 unless it has an `apollo-require-preflight` header or a JSON content type.
- The revert pulled in `axios` 0.21.4, which has known vulnerabilities. Force a patched version with `overrides` in `package.json`.

## Checklist for dependency changes

1. Run `npm run build` and `npx eslint .`.
2. Check if the new version of each package is ESM-only. Run `npm view <package> type`. If the value is `module`, do not use it in `api/`, `requests/` or `utils/` until the project is ESM.
3. Open a PR. Wait for the Vercel preview deploy.
4. Call the preview. `/api` and `/api/graphql` must return 200. Send a POST with `content-type: application/json` and the query `{ pokemon(name: "ditto") { id name } }`.
5. Read the function logs for import errors.
6. If you downgrade a package, run `npm ls` and `npm audit --omit=dev`. Look for old transitive versions.
7. Do not merge before step 4 passes.

## Removed

- The `api.countapi.xyz` counters and `/api/badge` are removed (PR #122). The service did not respond and `/api` timed out.

## Case: `stellate push` fails with "Unexpected invariant triggered"

Date: 2026-11-04. Every master CI run failed at `Push to Stellate`, from PR #111 on. The only green run (#110) pushed a few minutes before the new API was live.

Cause: `stellate push` reads our schema from the live API (`schema` in `stellate.ts`). After #110 the API ran `graphql` 16.14. Its introspection lists `DIRECTIVE_DEFINITION` as a location of `@deprecated`. The Stellate CLI bundles `graphql` 16.12 and does not know it.

It was not the token, the Node version or the organization. A new token, `STELLATE_ORG` and Node 24 changed nothing.

How it was found: a mock server that returns our introspection result, and the CLI with a dummy token (`STELLATE_TOKEN=dummy stellate push --dry`). The CLI reads the schema before it checks the token. Removing one field at a time from the introspection showed the cause.

Rules:

- The Stellate push reads the live API. After a deploy that changes the schema, wait for the deploy, then re-run the failed CI job.
- Do not upgrade `graphql` past 16.13 until the Stellate CLI supports it.

## Overrides that cross a major version (tooling only)

Checked on 2026-12-07: `npm audit` reports 0 findings. These overrides cross a major version on purpose, because Dependabot cannot fix them and the packages sit under `vercel` and `@vercel/node` (build tooling, not the function runtime). Each target ships a CommonJS entry, so `require()` still works.

| Package           | Override                               | Used by                                                                  |
| ----------------- | -------------------------------------- | ------------------------------------------------------------------------ |
| `tar`             | `tar@<8.0.2` to 8.1.4                  | `@mapbox/node-pre-gyp` (through `@vercel/nft`)                           |
| `minimatch`       | `minimatch@>=7.0.0 <11.0.8` to 11.0.10 | `glob` (through `@vercel/nft`). `eslint` keeps `minimatch` 3.            |
| `glob`            | `@vercel/nft` scope, to 14.0.8         | `@vercel/nft`. A range key did not apply, so it is scoped to the parent. |
| `undici`          | `undici@<6.29.1` to 6.29.2             | `@vercel/node`                                                           |
| `@fastify/busboy` | `@fastify/busboy@<3.2.2` to 3.2.7      | Dropped by `undici` 6. Kept so a stale lock cannot bring 2.x back.       |
| `esbuild` (`tsx`) | `tsx` scope, to 0.28.1                 | `@vercel/node`. `stellate` already uses 0.28.1.                          |

Remove an override when the parent package ships a release that no longer needs it. Check again when `vercel`, `@vercel/node`, `stellate` or `eslint` publish a new version. If the Vercel preview build fails after one of these, revert that override first.
