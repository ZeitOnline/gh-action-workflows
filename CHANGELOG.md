# Changelog

## [4.11.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.10.2...4.11.0) (2026-12-02)


### Features

* **lockfile-report:** initial implementation, because renovate does not have this, sigh ([#197](https://github.com/ZeitOnline/gh-action-workflows/issues/197)) ([c953aa9](https://github.com/ZeitOnline/gh-action-workflows/commit/c953aa9a13709b01901868472bc7fbe7657df686))

## [4.10.2](https://github.com/ZeitOnline/gh-action-workflows/compare/4.10.1...4.10.2) (2026-11-22)


### Bug Fixes

* **release-freeze:** don't cancel other pull requests' runs ([#190](https://github.com/ZeitOnline/gh-action-workflows/issues/190)) ([44cd4e2](https://github.com/ZeitOnline/gh-action-workflows/commit/44cd4e2e034750543b38a0279ff02e5e2143c42f))

## [4.10.1](https://github.com/ZeitOnline/gh-action-workflows/compare/4.10.0...4.10.1) (2026-11-13)


### Bug Fixes

* **release-freeze:** read only commit statuses ([#188](https://github.com/ZeitOnline/gh-action-workflows/issues/188)) ([0e167e3](https://github.com/ZeitOnline/gh-action-workflows/commit/0e167e31f3c22661555dfeee0b28225db0c7107f))

## [4.10.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.9.0...4.10.0) (2026-11-12)


### Features

* block merging while a pull request carries a freeze label ([#185](https://github.com/ZeitOnline/gh-action-workflows/issues/185)) ([0c2296f](https://github.com/ZeitOnline/gh-action-workflows/commit/0c2296fc726ccb887606ced5710afaedb7469fd4))


### Bug Fixes

* **build-test-push:** log in to the registry before the tests ([#186](https://github.com/ZeitOnline/gh-action-workflows/issues/186)) ([9244277](https://github.com/ZeitOnline/gh-action-workflows/commit/9244277f449c2ab91f32f65c4672cd5e22a9e415))

## [4.9.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.8.0...4.9.0) (2026-10-29)


### Features

* **pypi-release:** publish to the internal registry ([#182](https://github.com/ZeitOnline/gh-action-workflows/issues/182)) ([4b25eef](https://github.com/ZeitOnline/gh-action-workflows/commit/4b25eefd2f452bfe6aa3c469bc98363f7aac0556))

## [4.8.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.7.3...4.8.0) (2026-10-29)


### Features

* add pypi-release workflow for open source Python packages ([#180](https://github.com/ZeitOnline/gh-action-workflows/issues/180)) ([2c5771b](https://github.com/ZeitOnline/gh-action-workflows/commit/2c5771bf2b6b7c04c85371ddd00eb987a2e5a215))

## [4.7.3](https://github.com/ZeitOnline/gh-action-workflows/compare/4.7.2...4.7.3) (2026-10-15)


### Bug Fixes

* **build-test-push:** no literal backticks in the versions commit message ([#176](https://github.com/ZeitOnline/gh-action-workflows/issues/176)) ([3ca3fa0](https://github.com/ZeitOnline/gh-action-workflows/commit/3ca3fa0b79359580a8954a1a7b9420b264dc794c))

## [4.7.2](https://github.com/ZeitOnline/gh-action-workflows/compare/4.7.1...4.7.2) (2026-10-14)


### Bug Fixes

* commit updated image tags through the GitHub API ([#174](https://github.com/ZeitOnline/gh-action-workflows/issues/174), replays [#170](https://github.com/ZeitOnline/gh-action-workflows/issues/170)) ([ecb36b6](https://github.com/ZeitOnline/gh-action-workflows/commit/ecb36b6e12348cc7c82334a1f1b2ea4dfa7819cb))

## [4.7.1](https://github.com/ZeitOnline/gh-action-workflows/compare/4.7.0...4.7.1) (2026-10-14)


### Bug Fixes

* commit the image tags through the GitHub API ([#170](https://github.com/ZeitOnline/gh-action-workflows/issues/170)) ([144486a](https://github.com/ZeitOnline/gh-action-workflows/commit/144486a334f15f5773a12982a724fa210d8ba454))
* refresh the checkout before the API commit ([#171](https://github.com/ZeitOnline/gh-action-workflows/issues/171)) ([8ff4d4c](https://github.com/ZeitOnline/gh-action-workflows/commit/8ff4d4ce2314e02aba058c71a8f0146907b9f690))

## [4.7.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.6.0...4.7.0) (2026-10-09)


### Features

* **nightwatch:** push the image version with a broker token ([#166](https://github.com/ZeitOnline/gh-action-workflows/issues/166)) ([e730b4c](https://github.com/ZeitOnline/gh-action-workflows/commit/e730b4c82d0e6050522be8282a3d76548b7f42b6))

## [4.6.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.5.1...4.6.0) (2026-10-07)


### Features

* **add-tag:** refuse to promote images lacking recent changes ([#160](https://github.com/ZeitOnline/gh-action-workflows/issues/160)) ([9c064df](https://github.com/ZeitOnline/gh-action-workflows/commit/9c064df6f4aa8e637d0b855630f47ddce5551fc3))
* **nightwatch-build:** make docker build context configurable ([#163](https://github.com/ZeitOnline/gh-action-workflows/issues/163)) ([d8c03e7](https://github.com/ZeitOnline/gh-action-workflows/commit/d8c03e74de2fad359a62d554382fd3d258f040dc))

## [4.5.1](https://github.com/ZeitOnline/gh-action-workflows/compare/4.5.0...4.5.1) (2026-10-02)


### Bug Fixes

* **lefthook:** install `setup-command` tools into the root venv ([#158](https://github.com/ZeitOnline/gh-action-workflows/issues/158)) ([e50cbe1](https://github.com/ZeitOnline/gh-action-workflows/commit/e50cbe1c4ad3cccbbb18e0bd8f3dc53b3129056e))

## [4.5.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.4.0...4.5.0) (2026-09-04)


### Features

* make slack notifications optional ([#152](https://github.com/ZeitOnline/gh-action-workflows/issues/152)) ([191ab46](https://github.com/ZeitOnline/gh-action-workflows/commit/191ab4635501b6a3a2340e83281942bf8c46e89e))

## [4.4.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.3.1...4.4.0) (2026-09-04)


### Features

* **lefthook:** optionally pin python version ([#153](https://github.com/ZeitOnline/gh-action-workflows/issues/153)) ([a81b952](https://github.com/ZeitOnline/gh-action-workflows/commit/a81b952f25ae530e4d31584defdd5575ce7f6ee1))

## [4.3.1](https://github.com/ZeitOnline/gh-action-workflows/compare/4.3.0...4.3.1) (2026-09-02)


### Bug Fixes

* **lefthook:** declare permissions a) at all b) with id-token needed for baseproject ([#145](https://github.com/ZeitOnline/gh-action-workflows/issues/145)) ([9ba3b66](https://github.com/ZeitOnline/gh-action-workflows/commit/9ba3b6600369df9d5b0e2915a7de2224ad7fc72d))

## [4.3.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.2.0...4.3.0) (2026-09-02)


### Features

* **lefthook:** optionally set up baseproject for GAR pypi-zon access ([#143](https://github.com/ZeitOnline/gh-action-workflows/issues/143)) ([0b02a55](https://github.com/ZeitOnline/gh-action-workflows/commit/0b02a553f859801fad3568a631dcc820f1892fda))

## [4.2.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.1.0...4.2.0) (2026-08-10)


### Features

* **k8s-tests:** add reusable workflow to run k8s manifest tests ([#133](https://github.com/ZeitOnline/gh-action-workflows/issues/133)) ([fc1479b](https://github.com/ZeitOnline/gh-action-workflows/commit/fc1479b477930494c195c1a1bc5f583ac2bfada4))


### Bug Fixes

* **k8s-policy-tests:** deterministic kustomize root via generated conftest ([#136](https://github.com/ZeitOnline/gh-action-workflows/issues/136)) ([a222609](https://github.com/ZeitOnline/gh-action-workflows/commit/a2226096679a6528b631b12f0dfa65c8e5c4c1fa))

## [4.1.0](https://github.com/ZeitOnline/gh-action-workflows/compare/4.0.0...4.1.0) (2026-06-24)


### Features

* **build:** scan built images using Sysdig CLI scanner ([#123](https://github.com/ZeitOnline/gh-action-workflows/issues/123)) ([01c9cf8](https://github.com/ZeitOnline/gh-action-workflows/commit/01c9cf8ed4044a025dbfcbf8b875f9e9860bf3b8))

## [4.0.0](https://github.com/ZeitOnline/gh-action-workflows/compare/3.0.2...4.0.0) (2026-06-04)


### ⚠ BREAKING CHANGES

* **nightwatch:** a k8s manifest for the 'nightwatch' test pods is now required

### Features

* **nightwatch:** use `kustomize` to create test pods ([#117](https://github.com/ZeitOnline/gh-action-workflows/issues/117)) ([b265c82](https://github.com/ZeitOnline/gh-action-workflows/commit/b265c82b9484e2e1a158d7929769d1dbc3dff7dd))

## [3.0.2](https://github.com/ZeitOnline/gh-action-workflows/compare/3.0.1...3.0.2) (2026-05-20)


### Miscellaneous Chores

* upgrade used actions ([1a6b468](https://github.com/ZeitOnline/gh-action-workflows/commit/1a6b4682f84841d34a118b634d03d25935abed93))

## [3.0.1](https://github.com/ZeitOnline/gh-action-workflows/compare/3.0.0...3.0.1) (2026-03-05)


### Bug Fixes

* restore input for extra arguments for `docker compose run` ([37805e4](https://github.com/ZeitOnline/gh-action-workflows/commit/37805e4b33ccc513a41b02fcae957a6494475c23))

## [3.0.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.11.3...3.0.0) (2026-03-04)


### ⚠ BREAKING CHANGES

* the 'build-test-push' workflow no longer runs "release-please" nor deploys to 'production'

### Features

* allow to re-tag images for 'production' deployments ([#95](https://github.com/ZeitOnline/gh-action-workflows/issues/95)) ([08a83f1](https://github.com/ZeitOnline/gh-action-workflows/commit/08a83f14511be41827863278a14a5a19e2f4094d))

## [2.11.3](https://github.com/ZeitOnline/gh-action-workflows/compare/2.11.2...2.11.3) (2026-02-17)


### Bug Fixes

* **linter:** don't install Node.js by default after all ([#91](https://github.com/ZeitOnline/gh-action-workflows/issues/91)) ([0bc708a](https://github.com/ZeitOnline/gh-action-workflows/commit/0bc708a86e3c86d97601a3e6063a5b3e96684843))

## [2.11.2](https://github.com/ZeitOnline/gh-action-workflows/compare/2.11.1...2.11.2) (2026-02-17)


### Bug Fixes

* **lefthook:** use `setup-command` to install tools (via `uv`) ([#89](https://github.com/ZeitOnline/gh-action-workflows/issues/89)) ([2a117fa](https://github.com/ZeitOnline/gh-action-workflows/commit/2a117fa005f5e88980fb7c3736fd7a64aa965818)), closes [#87](https://github.com/ZeitOnline/gh-action-workflows/issues/87)

## [2.11.1](https://github.com/ZeitOnline/gh-action-workflows/compare/2.11.0...2.11.1) (2026-02-12)


### Bug Fixes

* **lefthook:** switch to `uv run` and allow passing extra options ([#87](https://github.com/ZeitOnline/gh-action-workflows/issues/87)) ([503741b](https://github.com/ZeitOnline/gh-action-workflows/commit/503741b4600e8fa4027ebba7fc006aff51cb418b))

## [2.11.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.10.1...2.11.0) (2026-01-22)


### Features

* **linter:** add workflow to run 'pre-commit' checks with 'lefthook' ([#80](https://github.com/ZeitOnline/gh-action-workflows/issues/80)) ([008fb5b](https://github.com/ZeitOnline/gh-action-workflows/commit/008fb5b7eee1a9a374c15c4049ece4218b4fb6c8))

## [2.10.1](https://github.com/ZeitOnline/gh-action-workflows/compare/2.10.0...2.10.1) (2025-12-04)


### Bug Fixes

* **nightwatch:** handle duplicate, but identical image names ([5ebbfd5](https://github.com/ZeitOnline/gh-action-workflows/commit/5ebbfd57f34983593f9eccf627e6024cccacc11e)), closes [#70](https://github.com/ZeitOnline/gh-action-workflows/issues/70)

## [2.10.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.9.0...2.10.0) (2025-12-02)


### Features

* **nightwatch:** read image name from project kustomization ([#70](https://github.com/ZeitOnline/gh-action-workflows/issues/70)) ([3c04aba](https://github.com/ZeitOnline/gh-action-workflows/commit/3c04abaeeb2ecefac784fcb8f2f86680204acd5e))

## [2.9.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.8.0...2.9.0) (2025-11-26)


### Features

* **nightwatch:** pass cluster to baseproject action ([#68](https://github.com/ZeitOnline/gh-action-workflows/issues/68)) ([1fcc48b](https://github.com/ZeitOnline/gh-action-workflows/commit/1fcc48b5389e635ae3cb620feefc0f56112b1aff))

## [2.8.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.7.0...2.8.0) (2025-10-17)


### Features

* install & run 'pre-commit' using `uv(x)` ([#56](https://github.com/ZeitOnline/gh-action-workflows/issues/56)) ([9d4de6a](https://github.com/ZeitOnline/gh-action-workflows/commit/9d4de6a8c4d32cf9118412c915aaa55f0e94f110))


### Bug Fixes

* **k8s-validation:** use 'staging' and 'production' by default ([0c6b13e](https://github.com/ZeitOnline/gh-action-workflows/commit/0c6b13ed7b8bab4ecba4b746af12b743d25b0462)), closes [#33](https://github.com/ZeitOnline/gh-action-workflows/issues/33)

## [2.7.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.6.1...2.7.0) (2025-10-17)


### Features

* **k8s-validation:** add input to be flexible which environments to validate ([#33](https://github.com/ZeitOnline/gh-action-workflows/issues/33)) ([38cfaa9](https://github.com/ZeitOnline/gh-action-workflows/commit/38cfaa937e982a51ccf1adb6aa43be8c710b0834))


### Bug Fixes

* **pre-commit:** make pre-commit actually use the node we just installed, sigh ([#57](https://github.com/ZeitOnline/gh-action-workflows/issues/57)) ([5245d81](https://github.com/ZeitOnline/gh-action-workflows/commit/5245d81a34fa5a3193bb1f022bc31d01a4aec5fb))

## [2.6.1](https://github.com/ZeitOnline/gh-action-workflows/compare/2.6.0...2.6.1) (2025-10-02)


### Bug Fixes

* **pre-commit:** show diff on failure to aid debugging ([6dda9aa](https://github.com/ZeitOnline/gh-action-workflows/commit/6dda9aa7e9f44d471149951b202884a3e3a77fc2))

## [2.6.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.5.0...2.6.0) (2025-10-02)


### Features

* **pre-commit:** support installing dependency runtimes (python, nodejs) ([#51](https://github.com/ZeitOnline/gh-action-workflows/issues/51)) ([784ba2f](https://github.com/ZeitOnline/gh-action-workflows/commit/784ba2fc2056ffa05642b9a3eb67b2644882c8a1))

## [2.5.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.4.2...2.5.0) (2025-08-29)


### Features

* **commit-lint:** add inputs to commit-lint workflow ([#48](https://github.com/ZeitOnline/gh-action-workflows/issues/48)) ([db20672](https://github.com/ZeitOnline/gh-action-workflows/commit/db20672a26f1c809d1710d4b98632d2c48385d62))

## [2.4.2](https://github.com/ZeitOnline/gh-action-workflows/compare/2.4.1...2.4.2) (2025-08-21)


### Miscellaneous Chores

* upgrade package dependencies ([7ed868a](https://github.com/ZeitOnline/gh-action-workflows/commit/7ed868a11bcdc08cfd63a926e62ebf1ae33e53ef))

## [2.4.1](https://github.com/ZeitOnline/gh-action-workflows/compare/2.4.0...2.4.1) (2025-07-17)


### Bug Fixes

* **nighwatch:** scan security only on PRs not main ([cc11024](https://github.com/ZeitOnline/gh-action-workflows/commit/cc11024ef6960f4653fb4c2faca65d6631f0afe0))

## [2.4.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.3.0...2.4.0) (2025-07-17)


### Features

* **nightwatch:** scan for security issues [BEM-216] ([a65b938](https://github.com/ZeitOnline/gh-action-workflows/commit/a65b938f2336c0c3308f26f9612c01ce52d9c610))
* **nightwatch:** support pypi-zon mirror [BEM-210] ([b624be2](https://github.com/ZeitOnline/gh-action-workflows/commit/b624be254d04eb0aa1e64ca2b0f30690e6bf5934))

## [2.3.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.2.1...2.3.0) (2025-05-23)


### Features

* **nightwatch:** allow to set the environment ([#34](https://github.com/ZeitOnline/gh-action-workflows/issues/34)) ([7d0c359](https://github.com/ZeitOnline/gh-action-workflows/commit/7d0c3595b7c2932f71e22aa4936902f6f59164a9))

## [2.2.1](https://github.com/ZeitOnline/gh-action-workflows/compare/2.2.0...2.2.1) (2025-04-10)


### Bug Fixes

* add issues write permission to release-please job ([#28](https://github.com/ZeitOnline/gh-action-workflows/issues/28)) ([7201356](https://github.com/ZeitOnline/gh-action-workflows/commit/720135651890608dfe97a45b7b640343b94ce6e0))

## [2.2.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.1.0...2.2.0) (2025-04-10)


### Features

* **nightwatch:** assume we do want the change if it is pushed on main ([#29](https://github.com/ZeitOnline/gh-action-workflows/issues/29)) ([d94da43](https://github.com/ZeitOnline/gh-action-workflows/commit/d94da43619ad99160e5307ba0d041aa15f504155))

## [2.1.0](https://github.com/ZeitOnline/gh-action-workflows/compare/2.0.0...2.1.0) (2025-03-21)


### Features

* add workflow to lint commit messages with 'commitlint' ([5f91b76](https://github.com/ZeitOnline/gh-action-workflows/commit/5f91b761c85c28cbbc7eb896285031b5addf7463))
* **nightwatch:** always mount the nighwatch secret, keeping it optional ([#24](https://github.com/ZeitOnline/gh-action-workflows/issues/24)) ([4b139e1](https://github.com/ZeitOnline/gh-action-workflows/commit/4b139e181d1bde19d7ea236b1bc1563ef80d6838))

## [2.0.0](https://github.com/ZeitOnline/gh-action-workflows/compare/v1.18.0...2.0.0) (2024-12-19)


### ⚠ BREAKING CHANGES

* remove no longer needed workflows

### Features

* **release:** integrate "release-please" action into build workflow ([48ad7fd](https://github.com/ZeitOnline/gh-action-workflows/commit/48ad7fd9e7e6409461e8dbd7b970292ac5e858e1))
* **release:** set up "release-please" for future releases ([b55aadd](https://github.com/ZeitOnline/gh-action-workflows/commit/b55aaddc73cb2534e14718388922e091869d3ead))
* **release:** use the conventional name for change log files by default ([1526248](https://github.com/ZeitOnline/gh-action-workflows/commit/1526248f48be66a13c7bb7387d9db44fc44f51f1))


### Bug Fixes

* **release:** pass on outputs from "release-please" to workflow ([0831598](https://github.com/ZeitOnline/gh-action-workflows/commit/083159842190e4e59303ccaa3552fc4984a25f41))
* **release:** try to fix conditionals ([5e6f320](https://github.com/ZeitOnline/gh-action-workflows/commit/5e6f3208b992c07ec9106555190acbd4f4004fe2))


### Miscellaneous Chores

* remove no longer needed workflows ([aa72c2f](https://github.com/ZeitOnline/gh-action-workflows/commit/aa72c2f2c3c3576f8c0a9ee288aad6a44c4811ad))
