# Changelog

All notable changes to this project will be documented in this file. See [commit-and-tag-version](https://github.com/absolute-version/commit-and-tag-version) for commit guidelines.

## [1.4.0](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/compare/v1.3.0...v1.4.0) (2026-12-16)

### Added

* **config:** add module config schema ([a014621](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/a014621751d9796c049923ccfc6883464ae44716))

### Fixed

* correct npm script commands in automated tests workflow ([3e0f22a](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/3e0f22a7fb5ddc028654d557c22f29f9c2eea08c))

### Chores

* **deps-dev:** bump commit-and-tag-version from 12.7.3 to 13.1.2 ([14b1f5c](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/14b1f5ce95be0977d851e0af94adbf50b9390393))
* **deps-dev:** bump jsdom from 29.1.1 to 30.0.1 ([78ec367](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/78ec3673dff67c13b30c943c9f0d67977b25ebb9))
* **deps-dev:** bump xo from 3.0.2 to 4.0.0 ([19520af](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/19520af25bea667fee15772188cf4ba15face7cf))
* **deps:** bump actions/setup-node from 6 to 7 ([43b9a05](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/43b9a05aa53293167c99422f7f75dc9a683b725b))
* solve new linter issues ([9f3d6ea](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/9f3d6ea064f58d9bc622aa4cdc8b481c218ef942))
* update devDependencies ([3a12a18](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/3a12a1842ebc8b02b8c0818407107f6cb605b820))
* update test commands to use node --run syntax ([abf538a](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/abf538ac40202e05a5941e07f046b33935d250b8))

## [1.3.0](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/compare/v1.2.0...v1.3.0) (2026-07-05)


### Added

* add CSS-based layout options and hideLogo option ([#7](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/issues/7)) ([e53f2cf](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/e53f2cfa91607f80d808ba7b8eb679a6d340ea4c))


### Fixed

* normalize scheduleUpdate fallback to seconds-based ms conversion ([8c1e005](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/8c1e0050297ba204e046f8d416c96f9a9fe23e6f))
* replace iframe innerHTML with safe DOM creation ([b93094f](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/b93094ff8ea70b5222111e008bb99b6c46164139))
* set default width/height to 100% ([f4cd794](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/f4cd7947a717af9944476284c30bc9cb4662fa51))


### Documentation

* clarify module works with any Grafana panel type, add bar chart example ([35bc3df](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/35bc3df8fb7fe9c55b0204f2c9c6f0618b56741b))


### Chores

* add Dependabot config ([5800dc2](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/5800dc29ea0fc8c8f28835cf5a234b6222cff461))
* add linting with XO ([15e3f05](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/15e3f057dbd59e45ea56464385c42c2dee4d8d9a))
* add unit tests ([108f47e](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/108f47e8715428f18731970d1035655bab09a6c3))
* update devDependencies ([4db2d12](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/4db2d12a115683f2c7cb41c14ac2ab7fa6d7b296))


### Code Refactoring

* apply linting rules ([305cef3](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/305cef3a874dddba1590b7286698e884e9f837d6))
* encode Grafana URL parts with URL API ([02895c9](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/02895c92eeb06be788acaa94c80527a6567b29da))

## [1.2.0](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/compare/v1.1.0...v1.2.0) (2026-04-25)


### Added

* **module:** add Grafana 6 URL support ([841215a](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/841215ad1472b07cd6ce8eb19a12d6f27c9f6256))


### Fixed

* **module:** harden Grafana URL handling ([8f731be](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/8f731be071b5c17c499e532cc79b722bb804b3ff))


### Documentation

* add Code of Conduct ([3ca21d2](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/3ca21d29fc69e89c0243b055ddb907327a8c2e88))
* **readme:** add local test workflow ([35f0a3c](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/35f0a3c73007ab23e2b25be3d09251c292922c4b))
* **readme:** fix examples and links ([408a555](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/408a5557c2dd92f072a098064bcddbb581b7341f))
* **readme:** update Grafana 6 config example ([04d621f](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/04d621fe0af3cd4193eff50fbe8351f5b120e573))
* review and clean up readme ([6bd8423](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/6bd842305458df261b14a8d2a39c20a776978ffc))


### Chores

* add release automation ([3441eb8](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/3441eb88dbd9adaff272729f9f7a44426c94a4d8))
* **repo:** switch License file to markdown ([22c7f07](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/22c7f0725fd7dcd3f09fdb4c4c551f986f2251c9))


### Tests

* **harness:** add local Grafana demo setup ([31ee77e](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/31ee77e1c209709fe90a5fcada0a0e22ec6e0496))

## [1.1.0](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/compare/v1.0.0...v1.1.0) (2020-07-29)


### Added

* add support for https:// URLs ([c6c6499](https://github.com/MagicMirrorModules/MMM-GrafanaGauges/commit/c6c6499))

## 1.0.0 (2017-07-07)

Initial release
