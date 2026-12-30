---
type: Reference
title: Dependencies
description: Dependency classes, human pins, holds and verification for oddshawk-sdk (`node-js-sdk`), per `github:oddshawk/internal-documentation/okf-bundle/dependencies.md`.
tags: [okf, dependencies, oddshawk-sdk]
timestamp: 2026-11-14T13:20:16Z
---

## Summary and classes

| kind | class | members |
|---|---|---|
| package | Application packages | `package.json` and `package-lock.json`: the runtime dependencies `axios`, `js-sha256` and `ws` |
| package | Application packages | the dev toolchain in `package.json`: `mocha`, `chai`, `sinon`, `sinon-chai`, `serialize-javascript` and `c8`, plus `eslint` with `@eslint/eslintrc`, `eslint-config-standard`, `eslint-config-semistandard`, `eslint-plugin-import`, `eslint-plugin-n`, `eslint-plugin-promise` and `globals` |
| package | Application packages | `.npmrc` `legacy-peer-deps=true`, and the `overrides` floors `minimatch ^11.0.4` and `glob ^14.0.3` |
| package | Application packages | `.github/dependabot.yml`: weekly npm updates, `open-pull-requests-limit: 10`, majors ignored for `eslint` and `mocha` |
| publish | Application packages | the npm registry: `@oddshawk/oddshawk-sdk` with `publishConfig.access: public`, published as its own sources (`files`: `index.js` and `src/`), with no build step and no type declarations. No container image, service, server or database is deployed from this repository |
| runtime | Language runtime | `engines.node: ">=26"`, run on the CI image `cimg/node:26.13.1` |
| ci | CI toolchain | `.circleci/config.yml`: the orbs `oddshawk/npm-audit@1.0.0` and `circleci/slack@6.1.3`, and the `test` job running `npm ci`, the audit orb, `npm test` and the coverage gate `npm run test:coverage` |

## Human pins

| kind | item | repos | pinned at |
|---|---|---|---|
| package | `eslint` | `node-js-sdk` | `10` (`^10.12.0`; Dependabot ignores its majors) |
| package | `eslint-plugin-promise` | `node-js-sdk` | `^7.3.0` |
| package | `mocha` | `node-js-sdk` | `12` (`^12.0.3`; Dependabot ignores its majors) |
| package | `minimatch` override floor | `node-js-sdk` | `^11.0.4` |
| package | `glob` override floor | `node-js-sdk` | `^14.0.3` |
| package | peer resolution in `.npmrc` | `node-js-sdk` | `legacy-peer-deps=true` |
| runtime | Node.js | `node-js-sdk` | `26` (`engines.node: ">=26"`) |
| ci | CI image `cimg/node` | `node-js-sdk` | `26.12.1` |
| ci | orb `oddshawk/npm-audit` | `node-js-sdk` | `1.0.0` |
| ci | orb `circleci/slack` | `node-js-sdk` | `6.1.3` |

## Held / do-not-bump

| kind | item | repos | held at | blocking reason | unblock condition |
|---|---|---|---|---|---|
| package | `eslint` major 11 and later | `node-js-sdk` | `10` | Dependabot ignores eslint majors. The tree resolves only with `legacy-peer-deps=true` in `.npmrc`, because declared peers are unsatisfied: `eslint-config-standard@^17.1.0` and `eslint-config-semistandard@^17.0.0` peer `eslint ^8`, both of them peer `eslint-plugin-n` below 17 against the installed `eslint-plugin-n@18.5.0`, `eslint-plugin-import@2.32.0` peers `eslint ^2`–`^9`, and both configs peer `eslint-plugin-promise ^6.0.0` against the installed `7.3.0` | those peers allow `eslint 11` and `eslint-plugin-n` runs at a version the two configs peer, and the ignore is lifted |
| package | `mocha` major 13 and later | `node-js-sdk` | `12` | Dependabot ignores mocha majors | a deliberate major bump, with its tests |

## Cross-repo consumers

| kind | item | provider | consumers | version constraint |
|---|---|---|---|---|
| package | `@oddshawk/oddshawk-sdk` | `oddshawk-sdk` | `betfred-scraper`, `boylesports-scraper`, `goalbet-scraper`, `oddshawk-spreadex-scraper`, `williamhill-scraper`, each declaring it in `dependencies` | `^1.1.1` |

## Verify

| kind | item | command | expected result |
|---|---|---|---|
| package | audit gate | `npm audit --audit-level=high` | exit 0: no high or critical advisory |
| package | resolved tree | `npm ls --depth=0` | exit 0: no missing or peer problem |
| package | lint and tests | `npm test` | exit 0: `eslint --fix .` reports nothing and the full mocha suite passes |
| package | accepted peer deviation | `npm ls eslint-plugin-promise` | exit 1: `invalid: "^6.0.0"` from `eslint-config-standard` and `eslint-config-semistandard`, the declared peer the pin runs outside of by the owner's decision; `npm ls --depth=0` stays exit 0 |
| runtime | Node version of the machine the command runs on | `node --version` | `v26.x` (`engines.node` is `>=26`). A local check: it measures that machine, not CI, which the image row below reads from the manifest instead |
| ci | Node image CI runs the suite on | `grep 'image: cimg/node' .circleci/config.yml` | `- image: cimg/node:26.13.1` |
| ci | audit orb pin | `grep 'npm-audit:' .circleci/config.yml` | `npm-audit: oddshawk/npm-audit@1.0.0` |
| ci | lint and test step | `grep -A2 'lint + unit tests' .circleci/config.yml` | the step `lint + unit tests` runs `command: npm test` |
| ci | coverage gate step | `grep -A2 'coverage gate' .circleci/config.yml` | the step `coverage gate` runs `command: npm run test:coverage` |
