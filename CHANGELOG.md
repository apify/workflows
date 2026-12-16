# Changelog

## [3.0.0](https://github.com/apify/workflows/compare/v2.0.1...v3.0.0) (2026-12-16)


### ⚠ BREAKING CHANGES

* **factory-review:** remove the reusable review workflow ([#364](https://github.com/apify/workflows/issues/364))

### Features

* **factory-review:** remove the reusable review workflow ([#364](https://github.com/apify/workflows/issues/364)) ([49f91d0](https://github.com/apify/workflows/commit/49f91d0431eef8c4547dd27648ba2bee4f285127))
* Remove unused workflows ([#367](https://github.com/apify/workflows/issues/367)) ([529d815](https://github.com/apify/workflows/commit/529d81501a6113957b54357ecd9bff9828c5eb6f))

## [2.0.1](https://github.com/apify/workflows/compare/v2.0.0...v2.0.1) (2026-11-24)


### Bug Fixes

* update release-pr-action to 3.9.0 ([#361](https://github.com/apify/workflows/issues/361)) ([a902a43](https://github.com/apify/workflows/commit/a902a4306ce3b3a0f95a0637903fb252a4115a96))

## [2.0.0](https://github.com/apify/workflows/compare/v1.4.1...v2.0.0) (2026-11-19)


### ⚠ BREAKING CHANGES

* the serviceAccountGithubToken secret is replaced by the githubAppId input and the githubAppPrivateKey secret. The workflow creates the installation token in the job that creates the release branch.

### Features

* add useMergedPullRequestHead input to get_values ([#357](https://github.com/apify/workflows/issues/357)) ([4573327](https://github.com/apify/workflows/commit/4573327c5c61e23869db978dabd0a2584916575b))
* authenticate create prod release with a GitHub App ([#359](https://github.com/apify/workflows/issues/359)) ([adbc771](https://github.com/apify/workflows/commit/adbc77139667012fa3025099313c8991388f449a))

## [1.4.1](https://github.com/apify/workflows/compare/v1.4.0...v1.4.1) (2026-11-19)


### Bug Fixes

* validate the version number before the version bump ([#355](https://github.com/apify/workflows/issues/355)) ([4754f6a](https://github.com/apify/workflows/commit/4754f6a762fcf7727d0731dbf803c1a76a714879))

## [1.4.0](https://github.com/apify/workflows/compare/v1.3.0...v1.4.0) (2026-11-18)


### Features

* write build files to the runner temp directory ([#353](https://github.com/apify/workflows/issues/353)) ([839dc00](https://github.com/apify/workflows/commit/839dc00b924df7679c2d7357d5d1a706dc4ec8fa))

## [1.3.0](https://github.com/apify/workflows/compare/v1.2.0...v1.3.0) (2026-11-18)


### Features

* add environment input to AWS workflows ([#350](https://github.com/apify/workflows/issues/350)) ([64bd8da](https://github.com/apify/workflows/commit/64bd8da2f2e56ae8675efbe67fc7adcc15372488))

## [1.2.0](https://github.com/apify/workflows/compare/v1.1.2...v1.2.0) (2026-11-17)


### Features

* add helmfileVersion input to lint helmfile workflow ([#346](https://github.com/apify/workflows/issues/346)) ([ec80098](https://github.com/apify/workflows/commit/ec80098e33c84d43a4eb55e9b02ca2cf52c33730))

## [1.1.2](https://github.com/apify/workflows/compare/v1.1.1...v1.1.2) (2026-11-17)


### Bug Fixes

* send VPN image builds through Tailscale DNS ([#345](https://github.com/apify/workflows/issues/345)) ([2069af7](https://github.com/apify/workflows/commit/2069af7122a8fedd31ed4777fa1042562b45623b))

## [1.1.1](https://github.com/apify/workflows/compare/v1.1.0...v1.1.1) (2026-11-16)


### Bug Fixes

* resolve MongoDB through the runner DNS during VPN builds ([#342](https://github.com/apify/workflows/issues/342)) ([a068348](https://github.com/apify/workflows/commit/a068348c01678dafdc808f802ed55173f5258851))

## [1.1.0](https://github.com/apify/workflows/compare/v1.0.0...v1.1.0) (2026-11-16)


### Features

* add VPN support to Docker build workflow ([#341](https://github.com/apify/workflows/issues/341)) ([be55887](https://github.com/apify/workflows/commit/be55887c13a010c12fe4cf74c085426ecfab06d4))
* **factory-review:** run automatic reviews from the reusable workflow ([#339](https://github.com/apify/workflows/issues/339)) ([dd2da11](https://github.com/apify/workflows/commit/dd2da111435fb0a8b90a1300cc812dcb9d9faedd))

## [1.0.0](https://github.com/apify/workflows/compare/v0.50.1...v1.0.0) (2026-11-02)


### ⚠ BREAKING CHANGES

* Remove reusable actions that were migrated to apify/actions ([#331](https://github.com/apify/workflows/issues/331))

### Features

* add a job timeout to the Python unit tests workflow ([#333](https://github.com/apify/workflows/issues/333)) ([c204e60](https://github.com/apify/workflows/commit/c204e60373e947b684d09b2a2d8cdefb62c02163))
* add the apify-factory review workflow ([#335](https://github.com/apify/workflows/issues/335)) ([2f71e9d](https://github.com/apify/workflows/commit/2f71e9d4989f78cc669040855b66318e3572d0ad))
* **factory-review:** record each review on the factory dashboard ([#337](https://github.com/apify/workflows/issues/337)) ([0e7b1e2](https://github.com/apify/workflows/commit/0e7b1e2baba19dd1855a7e34816ede841aa20d9e))
* pin the Tailscale client to 1.104.4 ([#338](https://github.com/apify/workflows/issues/338)) ([3c4eadc](https://github.com/apify/workflows/commit/3c4eadc887aebd96ac2f5a5b85dae91ef2b88b1e))


### Bug Fixes

* ensure the committed changelog ends with a trailing newline ([#314](https://github.com/apify/workflows/issues/314)) ([ad24b89](https://github.com/apify/workflows/commit/ad24b890850b41fc953320dcdb48110e8ec8f2fe))


### Code Refactoring

* Remove reusable actions that were migrated to apify/actions ([#331](https://github.com/apify/workflows/issues/331)) ([def9644](https://github.com/apify/workflows/commit/def964461a7b9223e81168ee2976090f991c5ec7))

## [0.50.1](https://github.com/apify/workflows/compare/v0.50.0...v0.50.1) (2026-10-06)


### Bug Fixes

* **agents-md:** skip release, hotfix and back-merge PRs ([#327](https://github.com/apify/workflows/issues/327)) ([98b927a](https://github.com/apify/workflows/commit/98b927afd3a258ba4462d90dd3b0990b01746d26))
* shorter clean branch name ([#329](https://github.com/apify/workflows/issues/329)) ([ca18414](https://github.com/apify/workflows/commit/ca1841451c8ca56fcb8f2a926a65b1a351f237ca))


### Performance Improvements

* **python_unit_tests:** use the runner's local disk for temp files on Windows ([#323](https://github.com/apify/workflows/issues/323)) ([c643cf7](https://github.com/apify/workflows/commit/c643cf7cdf987281b7cb7b790ed318bf6df6f435))

## [0.50.0](https://github.com/apify/workflows/compare/v0.49.0...v0.50.0) (2026-08-31)


### Features

* New `create prod release` workflow ([#320](https://github.com/apify/workflows/issues/320)) ([82047f1](https://github.com/apify/workflows/commit/82047f18f32b8eec21d3342263b92e5834591292))

## [0.49.0](https://github.com/apify/workflows/compare/v0.48.1...v0.49.0) (2026-08-25)


### Features

* add reusable workflow that keeps AGENTS.md accurate in the PR that changed it ([#311](https://github.com/apify/workflows/issues/311)) ([a333e4d](https://github.com/apify/workflows/commit/a333e4dc26846f52de0e863401c91d2d17256297))
* skip role chaining when awsRoleArn is empty ([#318](https://github.com/apify/workflows/issues/318)) ([d62affa](https://github.com/apify/workflows/commit/d62affa272832c38204e7adaf6932e980e873b16))

## [0.48.1](https://github.com/apify/workflows/compare/v0.48.0...v0.48.1) (2026-08-17)


### Bug Fixes

* read the changelog from an artifact in the Python release workflow ([#312](https://github.com/apify/workflows/issues/312)) ([92607e6](https://github.com/apify/workflows/commit/92607e6915ea46ac229ab4745dfe8b975d5eddff))

## [0.48.0](https://github.com/apify/workflows/compare/v0.47.0...v0.48.0) (2026-08-10)


### Features

* add copy proofread review workflow ([#309](https://github.com/apify/workflows/issues/309)) ([d8e7c26](https://github.com/apify/workflows/commit/d8e7c26a06fc3da38c8399f71b40d67fa5236394))

## [0.47.0](https://github.com/apify/workflows/compare/v0.46.0...v0.47.0) (2026-07-16)


### Features

* add Tailscale version and ping inputs to Helmfile deployment wo… ([#307](https://github.com/apify/workflows/issues/307)) ([32e8c3c](https://github.com/apify/workflows/commit/32e8c3c03098b88bc49efc018a14b872876387cf))

## [0.46.0](https://github.com/apify/workflows/compare/v0.45.1...v0.46.0) (2026-06-10)


### Features

* update CFN lint ([#305](https://github.com/apify/workflows/issues/305)) ([a0adf5e](https://github.com/apify/workflows/commit/a0adf5ebe5f93d8d56f5fe930d89d600d0d05aea))

## [0.45.1](https://github.com/apify/workflows/compare/v0.45.0...v0.45.1) (2026-06-08)


### Bug Fixes

* **get_values:** use head ref/sha on pull_request_target ([#303](https://github.com/apify/workflows/issues/303)) ([f199e0f](https://github.com/apify/workflows/commit/f199e0f38c8c12676bc563fe5299bc72cc480f7e))

## [0.45.0](https://github.com/apify/workflows/compare/v0.44.0...v0.45.0) (2026-05-21)


### Features

* Add more inputs and outputs to the `commit` action to make it more useful ([#298](https://github.com/apify/workflows/issues/298)) ([a1e8619](https://github.com/apify/workflows/commit/a1e86199fa508a289dd4c4c26477341f55d8d87b))


### Bug Fixes

* switch packageManager devEngines to warn + add minimumReleaseAge ([#286](https://github.com/apify/workflows/issues/286)) ([c0c1014](https://github.com/apify/workflows/commit/c0c10147263b2b6ea7c134e9c737a11dcf56699e))

## [0.44.0](https://github.com/apify/workflows/compare/v0.43.0...v0.44.0) (2026-05-13)


### Features

* Add `commit-sha` output to the `commit` action ([#294](https://github.com/apify/workflows/issues/294)) ([51a7a2d](https://github.com/apify/workflows/commit/51a7a2d7c87be72e6f5b6b9fcc3a7be1d4f0c052))

## [0.43.0](https://github.com/apify/workflows/compare/v0.42.0...v0.43.0) (2026-05-13)


### Features

* Add default inputs to the `commit` action, add a README for it ([#292](https://github.com/apify/workflows/issues/292)) ([b8f2f31](https://github.com/apify/workflows/commit/b8f2f31b3338c310ac55e1adc6b245f7347c088c))
* Move `commit` action to top level to align with other actions ([#291](https://github.com/apify/workflows/issues/291)) ([36f5d99](https://github.com/apify/workflows/commit/36f5d991ba6d594a9b07c0aaa596cd2fdf9fed8e))

## [0.42.0](https://github.com/apify/workflows/compare/v0.41.2...v0.42.0) (2026-05-12)


### Features

* Use `pnpm config` instead of `npm config` ([#289](https://github.com/apify/workflows/issues/289)) ([42a61d7](https://github.com/apify/workflows/commit/42a61d74a91e6b84cf341a3e014e8bc878b3ffc7))

## [0.41.2](https://github.com/apify/workflows/compare/v0.41.1...v0.41.2) (2026-05-12)


### Bug Fixes

* **get_values:** lowercase clean_branch_name outputs ([#287](https://github.com/apify/workflows/issues/287)) ([2da18a4](https://github.com/apify/workflows/commit/2da18a48ae1a62a503a135c986983c03a20c275a))

## [0.41.1](https://github.com/apify/workflows/compare/v0.41.0...v0.41.1) (2026-05-09)


### Bug Fixes

* **pnpm-install:** pin lock-hash to step output so cache-save survives teardown ([#284](https://github.com/apify/workflows/issues/284)) ([5e01e87](https://github.com/apify/workflows/commit/5e01e87a9839c4a1436e99f3afc6a9293443dc1a))

## [0.41.0](https://github.com/apify/workflows/compare/v0.40.1...v0.41.0) (2026-05-07)


### Features

* bump all GitHub actions versions ([#282](https://github.com/apify/workflows/issues/282)) ([dc24739](https://github.com/apify/workflows/commit/dc2473980423e3c0c65bab4a6b2f0b9c0903cb0e))

## [0.40.1](https://github.com/apify/workflows/compare/v0.40.0...v0.40.1) (2026-05-07)


### Bug Fixes

* Update `getsentry/action-release` to fix handling of 504 errors ([#280](https://github.com/apify/workflows/issues/280)) ([235dce9](https://github.com/apify/workflows/commit/235dce9859aabb1b67880666c45b651614a1735a))

## [0.40.0](https://github.com/apify/workflows/compare/v0.39.0...v0.40.0) (2026-05-05)


### Features

* pnpm install action ([#267](https://github.com/apify/workflows/issues/267)) ([34be977](https://github.com/apify/workflows/commit/34be977c08bfc2df907caced8dd9bf532565f4a7))
* **pnpm-install:** add working-directory input ([#269](https://github.com/apify/workflows/issues/269)) ([ea5bf00](https://github.com/apify/workflows/commit/ea5bf000e4c4a028a4f964c4e38f464fe57fbe61))
* **pnpm-install:** optional github-registry-token input ([#277](https://github.com/apify/workflows/issues/277)) ([d035277](https://github.com/apify/workflows/commit/d035277bc372ba0069246ae854685c84f7fbf5f4))


### Bug Fixes

* **pnpm-install:** drop ${{ }} expression from description ([#278](https://github.com/apify/workflows/issues/278)) ([6cf59c7](https://github.com/apify/workflows/commit/6cf59c788c638cb14e79d7250098c52c6148121b))
* **pnpm-install:** keep github-registry-token off disk ([#279](https://github.com/apify/workflows/issues/279)) ([aaa1a36](https://github.com/apify/workflows/commit/aaa1a36dd8538c6281dc289eb7135de8296406ce))
* **pnpm-install:** pass working-directory to package_json_file ([#270](https://github.com/apify/workflows/issues/270)) ([588e2e3](https://github.com/apify/workflows/commit/588e2e3c96c7a54335f6ce2b0d8688139539386f))
* **pnpm-install:** skip swap setup on ARM64 runners ([#276](https://github.com/apify/workflows/issues/276)) ([7de7795](https://github.com/apify/workflows/commit/7de77954816459b93a86d690d18c57267521cb66))

## [0.39.0](https://github.com/apify/workflows/compare/v0.38.0...v0.39.0) (2026-04-13)


### Features

* add signed commit composite action ([#261](https://github.com/apify/workflows/issues/261)) ([19abdfe](https://github.com/apify/workflows/commit/19abdfe3b311eba732c31f552dfbdbc2f85b8f51))

## [0.38.0](https://github.com/apify/workflows/compare/v0.37.0...v0.38.0) (2026-04-08)


### Features

* Update `actionlint` to support schedule timezones ([#263](https://github.com/apify/workflows/issues/263)) ([4bc301a](https://github.com/apify/workflows/commit/4bc301a86b94261170d702f0d2f1e5d07c31d5f6))

## [0.37.0](https://github.com/apify/workflows/compare/v0.36.2...v0.37.0) (2026-03-11)


### Features

* support OIDC invalidate cloudfront ([#259](https://github.com/apify/workflows/issues/259)) ([974611a](https://github.com/apify/workflows/commit/974611ad964573ba1f5af31c8223cfc1cac3596e))


### Bug Fixes

* Fix changelog generation for non-breaking chnages ([#257](https://github.com/apify/workflows/issues/257)) ([69fcbcf](https://github.com/apify/workflows/commit/69fcbcf6064612ccab31354facf3d6e234f0a90a))

## [0.36.2](https://github.com/apify/workflows/compare/v0.36.1...v0.36.2) (2026-03-05)


### Bug Fixes

* bump release-pr-action with a fix ([#254](https://github.com/apify/workflows/issues/254)) ([3bb8d2a](https://github.com/apify/workflows/commit/3bb8d2a3b85ab874b79a158980ea85fbba2770f0))
* **git-cliff-release:** add emojis for breaking changes of skipped commit types ([#256](https://github.com/apify/workflows/issues/256)) ([88fa65b](https://github.com/apify/workflows/commit/88fa65b8d123d5103daa5348ed89b16e755c2cff))

## [0.36.1](https://github.com/apify/workflows/compare/v0.36.0...v0.36.1) (2026-02-27)


### Bug Fixes

* **sync_branches:** always sync with merge commit ([#249](https://github.com/apify/workflows/issues/249)) ([9305611](https://github.com/apify/workflows/commit/930561131ebd56964ac3ed056bad8ad28955933a))

## [0.36.0](https://github.com/apify/workflows/compare/v0.35.1...v0.36.0) (2026-02-20)


### Features

* Add CLAUDE.md generation workflow and system prompt documentation ([#245](https://github.com/apify/workflows/issues/245)) ([eb355ff](https://github.com/apify/workflows/commit/eb355fff70217f9a63c5ad99024f9e02749fe92a))
* Add execute-workflow action ([#228](https://github.com/apify/workflows/issues/228)) ([1751282](https://github.com/apify/workflows/commit/1751282df5a42a2035bd924e63828d47797a5c60))


### Bug Fixes

* Allow fork PRs to run without CODECOV_TOKEN ([#240](https://github.com/apify/workflows/issues/240)) ([11e564c](https://github.com/apify/workflows/commit/11e564c241f12e29f55aad62fdef693c3b893840))
* Exclude `build` commit type from changelog generation ([#244](https://github.com/apify/workflows/issues/244)) ([da6b4d3](https://github.com/apify/workflows/commit/da6b4d3e814e80f493e037c0317ad764889a19fd))
* Fix git cliff release workflow ([#239](https://github.com/apify/workflows/issues/239)) ([e86aabf](https://github.com/apify/workflows/commit/e86aabf1093a8ba778a09f10995fc6f4695be5d1))
* Update actions/checkout to v6 and enhance CLAUDE.md generation prompt ([#246](https://github.com/apify/workflows/issues/246)) ([8fe53fc](https://github.com/apify/workflows/commit/8fe53fc75cfd2b1da98f12269a7b863c4370c7c3))

## [0.35.1](https://github.com/apify/workflows/compare/v0.35.0...v0.35.1) (2025-10-09)


### Bug Fixes

* local lint workflow and PR toolkit ([#225](https://github.com/apify/workflows/issues/225)) ([1ffab79](https://github.com/apify/workflows/commit/1ffab79d7742b23dc656c1cad42bda97b9037b8d))

## [0.35.0](https://github.com/apify/workflows/compare/v0.34.0...v0.35.0) (2025-10-07)


### Features

* run workflows on ARM (phase 1: most used) ([#222](https://github.com/apify/workflows/issues/222)) ([1604185](https://github.com/apify/workflows/commit/16041859d1246f1255835048564b17ca49343965))

## [0.34.0](https://github.com/apify/workflows/compare/v0.33.2...v0.34.0) (2025-09-26)


### Features

* limited support for secure parameters passed to CF stack ([#217](https://github.com/apify/workflows/issues/217)) ([c455286](https://github.com/apify/workflows/commit/c4552861499024c3d6df0ba32693d5d7acb1f5a9))

## [0.33.2](https://github.com/apify/workflows/compare/v0.33.1...v0.33.2) (2025-09-10)


### Bug Fixes

* **git-cliff-release:** Handle rc tags ([#213](https://github.com/apify/workflows/issues/213)) ([8230ca7](https://github.com/apify/workflows/commit/8230ca74f027e3a708c6401bcc81a0cdb32e0687))
* sync branches ([#216](https://github.com/apify/workflows/issues/216)) ([cbc1b9e](https://github.com/apify/workflows/commit/cbc1b9e21de4802c4217f597c04dd6e8425c43fa))

## [0.33.1](https://github.com/apify/workflows/compare/v0.33.0...v0.33.1) (2025-07-01)


### Bug Fixes

* Full OIDC support for Build workflow ([#205](https://github.com/apify/workflows/issues/205)) ([5e28871](https://github.com/apify/workflows/commit/5e288710b9efcbb84c349bba24cd5715f458fbfb))

## [0.33.0](https://github.com/apify/workflows/compare/v0.32.2...v0.33.0) (2025-06-24)


### Features

* runs deploy workflows on ARM by default ([#203](https://github.com/apify/workflows/issues/203)) ([286eb89](https://github.com/apify/workflows/commit/286eb893d45ee5a0200a44ea0a9e990c8c2404da))

## [0.32.2](https://github.com/apify/workflows/compare/v0.32.1...v0.32.2) (2025-06-23)


### Bug Fixes

* eksctl ARCH support in deploy helmfile workflow ([#201](https://github.com/apify/workflows/issues/201)) ([a4c58f1](https://github.com/apify/workflows/commit/a4c58f1f4df8bb42aa663d743bab22b8bc457093))

## [0.32.1](https://github.com/apify/workflows/compare/v0.32.0...v0.32.1) (2025-06-23)


### Bug Fixes

* Add back `eksctl` to `deploy_helmfile` workflow [internal] ([#199](https://github.com/apify/workflows/issues/199)) ([fe04175](https://github.com/apify/workflows/commit/fe0417567655ff5dedf40bc5b97c7457c882dd65))

## [0.32.0](https://github.com/apify/workflows/compare/v0.31.0...v0.32.0) (2025-06-13)


### Features

* **helmfile:** configurable helm versions ([#197](https://github.com/apify/workflows/issues/197)) ([c35f671](https://github.com/apify/workflows/commit/c35f67181f16e7cbff8449152692bf7368afc456))

## [0.31.0](https://github.com/apify/workflows/compare/v0.30.0...v0.31.0) (2025-06-06)


### Features

* OIDC support for Helmfile deployment ([#196](https://github.com/apify/workflows/issues/196)) ([ad7eb3f](https://github.com/apify/workflows/commit/ad7eb3f9f7b9fd2cee7ad9d3175c99c432cce726))


### Bug Fixes

* Fix pre-release version bump ([#194](https://github.com/apify/workflows/issues/194)) ([463d2e4](https://github.com/apify/workflows/commit/463d2e4428ae1b7c35b50d4b2017764cf362d9a2))

## [0.30.0](https://github.com/apify/workflows/compare/v0.29.0...v0.30.0) (2025-05-13)


### Features

* OIDC support for build and push docker image workflow ([#186](https://github.com/apify/workflows/issues/186)) ([3ad73aa](https://github.com/apify/workflows/commit/3ad73aa3925c13b5a68fb75fae307946f1ea4f93))

## [0.29.0](https://github.com/apify/workflows/compare/v0.28.0...v0.29.0) (2025-05-02)


### Features

* add dyff for helmfile deployment ([#191](https://github.com/apify/workflows/issues/191)) ([289b5ff](https://github.com/apify/workflows/commit/289b5ffc88a8c37959e9bad8a49d88af98b33d8a))
* OIDC support for Cloudformation deployment ([#184](https://github.com/apify/workflows/issues/184)) ([c8532a9](https://github.com/apify/workflows/commit/c8532a9a2951de76ca7b8140eaa790ed4b909268))


### Bug Fixes

* Always do at least a patch bump in git-cliff-release ([#188](https://github.com/apify/workflows/issues/188)) ([05acf8b](https://github.com/apify/workflows/commit/05acf8b70e121bc0ecce431efa725a0a65150c8f))

## [0.28.0](https://github.com/apify/workflows/compare/v0.27.0...v0.28.0) (2025-03-18)


### Features

* update actionlint ([#179](https://github.com/apify/workflows/issues/179)) ([bf462e5](https://github.com/apify/workflows/commit/bf462e58f778f240e6edb35b2e5af48c9be0071c))


### Bug Fixes

* Remove New Relic from Release Marker workflow ([#177](https://github.com/apify/workflows/issues/177)) ([bfdf878](https://github.com/apify/workflows/commit/bfdf878c72cd926163d7aa035e5eaa23530040fe))

## [0.27.0](https://github.com/apify/workflows/compare/v0.26.0...v0.27.0) (2025-02-07)


### Features

* readme update ([#171](https://github.com/apify/workflows/issues/171)) ([cd86335](https://github.com/apify/workflows/commit/cd86335ac3e388dc305d546b165625e58d267ff2))

## [0.26.0](https://github.com/apify/workflows/compare/v0.25.1...v0.26.0) (2025-01-21)


### Features

* `no-github` input option for `git-cliff-release` ([#165](https://github.com/apify/workflows/issues/165)) ([f05ba4e](https://github.com/apify/workflows/commit/f05ba4e024b0d74fca68660c2b57e558ce2ec8bb))

## [0.25.1](https://github.com/apify/workflows/compare/v0.25.0...v0.25.1) (2024-12-05)


### Bug Fixes

* Tailscale steps order ([#162](https://github.com/apify/workflows/issues/162)) ([b3343e1](https://github.com/apify/workflows/commit/b3343e1d7c7598e384e1e080f318adb2da991469))

## [0.25.0](https://github.com/apify/workflows/compare/v0.24.1...v0.25.0) (2024-12-03)


### Features

* Wait until Tailscale is ready in the deploy workflow ([#160](https://github.com/apify/workflows/issues/160)) ([e445d74](https://github.com/apify/workflows/commit/e445d745ef75cc13435802af9bdced6bf10423f8))

## [0.24.1](https://github.com/apify/workflows/compare/v0.24.0...v0.24.1) (2024-11-26)


### Bug Fixes

* tailscale dns - another workaround ([#157](https://github.com/apify/workflows/issues/157)) ([7c153bb](https://github.com/apify/workflows/commit/7c153bbeaa829fa9e2f215e2dacef0c94c4cd240))

## [0.24.0](https://github.com/apify/workflows/compare/v0.23.0...v0.24.0) (2024-11-19)


### Features

* Add httpbin_url input to python unit tests workflow ([#154](https://github.com/apify/workflows/issues/154)) ([a841601](https://github.com/apify/workflows/commit/a8416015c923919e36e35822af9f742b6a4f024e))


### Bug Fixes

* Tailscale sleep workaround ([#156](https://github.com/apify/workflows/issues/156)) ([d378038](https://github.com/apify/workflows/commit/d378038202d75218812bb2c69bd0803ca730a6af))

## [0.23.0](https://github.com/apify/workflows/compare/v0.22.3...v0.23.0) (2024-11-05)


### Features

* add Python workflows ([#129](https://github.com/apify/workflows/issues/129)) ([b648b85](https://github.com/apify/workflows/commit/b648b85c94c33304168cb73fe81fed27c9058844))
* add workflow permisions for relase-please; also release, please ([#151](https://github.com/apify/workflows/issues/151)) ([74c95c8](https://github.com/apify/workflows/commit/74c95c87adb14890c229550c268b1a14d5334c3a))
* Allow prepending the generated changelog to an existing one in git-cliff-release ([#142](https://github.com/apify/workflows/issues/142)) ([f4a3cc0](https://github.com/apify/workflows/commit/f4a3cc0e2a1551106d5cf4306f9f21c6003987ff))
* git-cliff-release and prepare-pypi-distribution actions, python_bump_and_update_changelog workflow ([#133](https://github.com/apify/workflows/issues/133)) ([0598248](https://github.com/apify/workflows/commit/059824878284a1bfeeb5de56d3dccd531e61c970))


### Bug Fixes

* add tailscale sleep workaround ([#150](https://github.com/apify/workflows/issues/150)) ([a7078e4](https://github.com/apify/workflows/commit/a7078e417573e0d8f6ce7ea9846114708c539782))
* Fix changelog prepending in git-cliff-release action ([#147](https://github.com/apify/workflows/issues/147)) ([304e617](https://github.com/apify/workflows/commit/304e617e6dda3223b3157812c6b8bd263688081b))
* git-cliff-release release notes format ([#137](https://github.com/apify/workflows/issues/137)) ([39716bd](https://github.com/apify/workflows/commit/39716bd9e6a11223c34396f4b22dee90a100fb32))
* move Python workflows to top level ([#131](https://github.com/apify/workflows/issues/131)) ([260a213](https://github.com/apify/workflows/commit/260a21371a66c540670882be915e6d7deeb64af5))
* Use correct link to releases in git-cliff-release action ([#146](https://github.com/apify/workflows/issues/146)) ([67cb412](https://github.com/apify/workflows/commit/67cb412cc2e2f3c0d994dd5472461518d315d295))

## [0.22.3](https://github.com/apify/workflows/compare/v0.22.2...v0.22.3) (2024-08-22)


### Bug Fixes

* lint and cleanup ([#127](https://github.com/apify/workflows/issues/127)) ([b2c2a35](https://github.com/apify/workflows/commit/b2c2a35ce7b4f91291e730f1d119a2e7c38681eb))

## [0.22.2](https://github.com/apify/workflows/compare/v0.22.1...v0.22.2) (2024-08-21)


### Bug Fixes

* type missing in input for tailscale task ([#124](https://github.com/apify/workflows/issues/124)) ([aea9759](https://github.com/apify/workflows/commit/aea9759a9d7f7916de4467f3cbb18605baa8c43a))

## [0.22.1](https://github.com/apify/workflows/compare/v0.22.0...v0.22.1) (2024-06-11)


### Bug Fixes

* use environment as a annotation tag ([#119](https://github.com/apify/workflows/issues/119)) ([ae44e53](https://github.com/apify/workflows/commit/ae44e53a49e1befed336fbd2caf623b18e07c02a))

## [0.22.0](https://github.com/apify/workflows/compare/v0.21.3...v0.22.0) (2024-05-23)


### Features

* Update release-please action ([e87c85a](https://github.com/apify/workflows/commit/e87c85af0a16c80daaaf916222a8594267b72154))

## [0.21.3](https://github.com/apify/workflows/compare/v0.21.2...v0.21.3) (2024-04-15)


### Bug Fixes

* Merge branch syncing PRs with Apify Service Account [internal] ([65d56cd](https://github.com/apify/workflows/commit/65d56cdb1dddd04f231dcc24b8e842a6799ed793))

## [0.21.2](https://github.com/apify/workflows/compare/v0.21.1...v0.21.2) (2024-04-15)


### Bug Fixes

* Sync master to develop through Apify Service Account [internal] ([75b4b65](https://github.com/apify/workflows/commit/75b4b65bcb804ec3683e084f300fa79bbf3bdd77))

## [0.21.1](https://github.com/apify/workflows/compare/v0.21.0...v0.21.1) (2024-04-15)


### Bug Fixes

* Wait for PR toolkit to finish before attempting merge of PR to develop ([#109](https://github.com/apify/workflows/issues/109)) ([f4b6bbb](https://github.com/apify/workflows/commit/f4b6bbb0667ba3731257af4f718e5e665451a8dd))

## [0.21.0](https://github.com/apify/workflows/compare/v0.20.1...v0.21.0) (2024-03-05)


### Features

* add grafana annotation action ([#107](https://github.com/apify/workflows/issues/107)) ([e8aa2fd](https://github.com/apify/workflows/commit/e8aa2fdbc3c22c707ad6cb863c79a0aacb0f7263))

## [0.20.1](https://github.com/apify/workflows/compare/v0.20.0...v0.20.1) (2024-02-22)


### Bug Fixes

* build-args for docker build ([#103](https://github.com/apify/workflows/issues/103)) ([5107fce](https://github.com/apify/workflows/commit/5107fcee11b923967efdc62c11c0d138f11bd0e4))

## [0.20.0](https://github.com/apify/workflows/compare/v0.19.2...v0.20.0) (2024-02-19)


### Features

* Reverting Update pull_request_toolkit.yaml back ([b41aa73](https://github.com/apify/workflows/commit/b41aa7327dfd04c0d78ce6a6d9e1c86bf8157d8d))


### Bug Fixes

* Attempting to fix a PR toolkit getting stuck ([2a0b92d](https://github.com/apify/workflows/commit/2a0b92d51f2140ba5001ce0824d05777f4436178))


### Miscellaneous

* **deps:** update all non-major dependencies ([#100](https://github.com/apify/workflows/issues/100)) ([1aafbc7](https://github.com/apify/workflows/commit/1aafbc7a30cf5bb9de4c39db6e23a277fc4e0b9b))
* **deps:** update docker/setup-buildx-action action to v3 ([#101](https://github.com/apify/workflows/issues/101)) ([ca4c9fd](https://github.com/apify/workflows/commit/ca4c9fd0c81329fbb491eb750687cbdfb0eea17a))

## [0.19.2](https://github.com/apify/workflows/compare/v0.19.1...v0.19.2) (2024-01-04)


### Miscellaneous

* **deps:** update actions/checkout action to v4 ([#90](https://github.com/apify/workflows/issues/90)) ([22e6625](https://github.com/apify/workflows/commit/22e6625deeac9b6fe3159ce5ddbc4c5d39950bb0))
* **deps:** update actions/github-script action to v7 ([#96](https://github.com/apify/workflows/issues/96)) ([ab1e0d8](https://github.com/apify/workflows/commit/ab1e0d832472e8782cb5fce662732c0fdff05321))
* **deps:** update actions/setup-node action to v4 ([#94](https://github.com/apify/workflows/issues/94)) ([dcf55bf](https://github.com/apify/workflows/commit/dcf55bf3fa2bbe58fb24bf4c39b2f539cedf1980))
* **deps:** update actions/setup-python action to v5 ([#98](https://github.com/apify/workflows/issues/98)) ([072358d](https://github.com/apify/workflows/commit/072358d355315bc4df1530ed8e7ca35a97206b1a))
* **deps:** update all non-major dependencies ([#84](https://github.com/apify/workflows/issues/84)) ([38e3b89](https://github.com/apify/workflows/commit/38e3b89016091401d0c5c3a3ad2eeabbdb04c3f1))
* **deps:** update all non-major dependencies ([#93](https://github.com/apify/workflows/issues/93)) ([14c0d58](https://github.com/apify/workflows/commit/14c0d5883cff26c4f31275bc6f3f78b936e78c6c))
* **deps:** update aws-actions/configure-aws-credentials action to v4 ([#91](https://github.com/apify/workflows/issues/91)) ([8fbcdf7](https://github.com/apify/workflows/commit/8fbcdf77d63fdb7cfe454f6aaadfacf40f32b308))
* **deps:** update docker/build-push-action action to v5 ([#97](https://github.com/apify/workflows/issues/97)) ([766e713](https://github.com/apify/workflows/commit/766e7132dbf9876a9121fe7d45f80c6d51375c5e))
* **deps:** update docker/login-action action to v3 ([#99](https://github.com/apify/workflows/issues/99)) ([4369b4c](https://github.com/apify/workflows/commit/4369b4c6f08df1c1ccd046dff437fe3b648e3134))

## [0.19.1](https://github.com/apify/workflows/compare/v0.19.0...v0.19.1) (2023-09-21)


### Bug Fixes

* add version prefix to helmfile version variable ([#88](https://github.com/apify/workflows/issues/88)) ([09daf7a](https://github.com/apify/workflows/commit/09daf7ac8a423938eaae50fded8af6e22bf00258))

## [0.19.0](https://github.com/apify/workflows/compare/v0.18.1...v0.19.0) (2023-09-19)


### Features

* Adding PR toolkit action to centralize it's config at one place ([4befe14](https://github.com/apify/workflows/commit/4befe146e20785094b464173c968d2f4204cc8be))
* Running PR toolkit only on PRs to default branch ([fcae0fa](https://github.com/apify/workflows/commit/fcae0fa31cbc575a79f36d3d411951feec0d1129))


### Bug Fixes

* Attempt to fix PR toolkit ([#83](https://github.com/apify/workflows/issues/83)) ([5ed385c](https://github.com/apify/workflows/commit/5ed385c260b370f06e9cc879526e548e45e8e3fa))
* Attempts to fix PR toolkit action ([#82](https://github.com/apify/workflows/issues/82)) ([7bbab1b](https://github.com/apify/workflows/commit/7bbab1b01a56e48b4d941cc56eec2566399adbdf))
* Removing branch filtering from PR toolkit ([#81](https://github.com/apify/workflows/issues/81)) ([888600d](https://github.com/apify/workflows/commit/888600dbe3adda5983ead42050dfccc7b9a670ed))


### Miscellaneous

* add renovate configuration to all relevant variables ([#76](https://github.com/apify/workflows/issues/76)) ([319b31b](https://github.com/apify/workflows/commit/319b31b69abc540016c3a485cc5116ea1b137f5e))
* Experimenting with a different setup for PR toolkit ([#79](https://github.com/apify/workflows/issues/79)) ([b8d9202](https://github.com/apify/workflows/commit/b8d92020448f8995920450dfe6eec9fd4b3176b9))
* Trying to fix PR toolkit ([#80](https://github.com/apify/workflows/issues/80)) ([0a8e9f9](https://github.com/apify/workflows/commit/0a8e9f9b4165785edd11dc97da6c9225c5ba2e75))
* Update `cfn-lint` in CloudFormation lint workflow ([#87](https://github.com/apify/workflows/issues/87)) ([90acb40](https://github.com/apify/workflows/commit/90acb40f416262b008edfc88a4382782a0e61e39))

## [0.18.1](https://github.com/apify/workflows/compare/v0.18.0...v0.18.1) (2023-08-01)


### Bug Fixes

* renovate config ([#71](https://github.com/apify/workflows/issues/71)) ([8c82e1a](https://github.com/apify/workflows/commit/8c82e1acdbcc1c35f441d31378f13d326bcc3713))


### Miscellaneous

* **deps:** update actions/checkout action to v3 ([d2261c0](https://github.com/apify/workflows/commit/d2261c0d2caa4d21900e281574b79c88591feb7c))
* update helmfile ([#75](https://github.com/apify/workflows/issues/75)) ([d11beaf](https://github.com/apify/workflows/commit/d11beaf5887ba2a694391fcf668f432f0fd39303))

## [0.18.0](https://github.com/apify/workflows/compare/v0.17.0...v0.18.0) (2023-07-25)


### Features

* update release_pr_action version ([#70](https://github.com/apify/workflows/issues/70)) ([553ec41](https://github.com/apify/workflows/commit/553ec411dae7321d8af022101df1ed8fccfdf68c))


### Miscellaneous

* add workflow for detecting leaked secrets via gitleaks ([945bfc2](https://github.com/apify/workflows/commit/945bfc2b0ef8971146eb30d9c6425acd6ce7307d))
* add workflow for detecting licenses via scancode ([db6245e](https://github.com/apify/workflows/commit/db6245e8ec5dba41f6082bc4ed075fee0a0d5a13))

## [0.17.0](https://github.com/apify/workflows/compare/v0.16.2...v0.17.0) (2023-06-19)


### Features

* add required workflow for detecting leaked secrets ([#63](https://github.com/apify/workflows/issues/63)) ([88ad601](https://github.com/apify/workflows/commit/88ad601a5ae4216997c8aed4d71d6d09e3cf24b9))
* add secrets env vars to build workflow ([#68](https://github.com/apify/workflows/issues/68)) ([408f4fa](https://github.com/apify/workflows/commit/408f4faa743f4d3365e293c0df30a13ad206286d))


### Miscellaneous

* **deps:** update slackapi/slack-github-action action to v1.24.0 ([1060dd3](https://github.com/apify/workflows/commit/1060dd3036e88a243af7ac7a98c959a26bbc8381))

## [0.16.2](https://github.com/apify/workflows/compare/v0.16.1...v0.16.2) (2023-05-23)


### Miscellaneous

* bump helmfile version ([bd72cfb](https://github.com/apify/workflows/commit/bd72cfba92c8ad75f4bcbdbc907eb9501f36160c))

## [0.16.1](https://github.com/apify/workflows/compare/v0.16.0...v0.16.1) (2023-05-18)


### Bug Fixes

* add test user on tests action as secrets input ([#60](https://github.com/apify/workflows/issues/60)) ([bbec8a9](https://github.com/apify/workflows/commit/bbec8a980b5e8699985962e7144ac549d7ecf2a3))


### Miscellaneous

* replace sync with apply ([273008e](https://github.com/apify/workflows/commit/273008e308e40332c97ff2c0750ac6785587729c))
* Unify YAML file extensions to .yaml ([#56](https://github.com/apify/workflows/issues/56)) ([824e251](https://github.com/apify/workflows/commit/824e251865f3fc3b1af025a655f66174841c8f8e))
* update `configure-aws-credentials` action to Node 16 ([#59](https://github.com/apify/workflows/issues/59)) ([c7e7420](https://github.com/apify/workflows/commit/c7e7420be848ca37a33645d26cd4fee2f6a03e06))

## [0.16.0](https://github.com/apify/workflows/compare/v0.15.1...v0.16.0) (2023-03-30)


### Features

* add hemlfile and cloudformation linters ([#53](https://github.com/apify/workflows/issues/53)) ([a1eb3e4](https://github.com/apify/workflows/commit/a1eb3e410b5d8f5628a3faaa041c10d7ce6a19ab))


### Miscellaneous

* renovate regex ([3502402](https://github.com/apify/workflows/commit/35024021d7a3ba1ebfcb42254629163b3118d074))

## [0.15.1](https://github.com/apify/workflows/compare/v0.15.0...v0.15.1) (2023-02-01)


### Miscellaneous

* **deps:** update apify/release-pr-action action to v3.1.0 ([35af5d3](https://github.com/apify/workflows/commit/35af5d3dddee18a59c4d0876c38bbd5f6f495508))
* **deps:** update docker/build-push-action action to v4 ([da8cce6](https://github.com/apify/workflows/commit/da8cce62619cac187200ab16297fbbcc18eca67a))

## [0.15.0](https://github.com/apify/workflows/compare/v0.14.1...v0.15.0) (2023-01-31)


### Features

* Updating pull request toolkit config [INTERNAL] ([05b0092](https://github.com/apify/workflows/commit/05b0092021da75216f92ddc4a4772111a94d216c))


### Miscellaneous

* Adding .editorconfig file [INTERNAL] ([2d166e6](https://github.com/apify/workflows/commit/2d166e655a9df904c7c48641d044be73f9abf2f4))
* Adding some standard stuff to .gitignore [INTERNAL] ([f8f7576](https://github.com/apify/workflows/commit/f8f7576dc1a711ca1a628368a25731bd0f46bedc))
* update release_pr_action version ([#48](https://github.com/apify/workflows/issues/48)) ([dad63ac](https://github.com/apify/workflows/commit/dad63ac30fcc74f3d545fd5dda14b528be8bb2ce))

## [0.14.1](https://github.com/apify/workflows/compare/v0.14.0...v0.14.1) (2023-01-12)


### Miscellaneous

* add missing open AI token ([#45](https://github.com/apify/workflows/issues/45)) ([d6b32bb](https://github.com/apify/workflows/commit/d6b32bbfb6dae23d1d73b6a75f17f954bc480b4b))

## [0.14.0](https://github.com/apify/workflows/compare/v0.13.1...v0.14.0) (2023-01-10)


### Features

* bump version release-pr-action ([#43](https://github.com/apify/workflows/issues/43)) ([66e13c7](https://github.com/apify/workflows/commit/66e13c7a7d6c651b4072152171a46bcf7d2a603a))

## [0.13.1](https://github.com/apify/workflows/compare/v0.13.0...v0.13.1) (2023-01-09)


### Bug Fixes

* add missing baseBrach parameter ([#41](https://github.com/apify/workflows/issues/41)) ([38356b1](https://github.com/apify/workflows/commit/38356b1e730f79bf6f94994660297718f6621fb3))

## [0.13.0](https://github.com/apify/workflows/compare/v0.12.0...v0.13.0) (2023-01-06)


### Features

* parametrize create_changelog workflow ([#39](https://github.com/apify/workflows/issues/39)) ([b1634b1](https://github.com/apify/workflows/commit/b1634b1e491e0fc38d1f8b5ae219f141e3a0408d))

## [0.12.0](https://github.com/apify/workflows/compare/v0.11.0...v0.12.0) (2023-01-04)


### Features

* add clean_branch_name_with_suffix to get_values workflows ([#37](https://github.com/apify/workflows/issues/37)) ([d7468df](https://github.com/apify/workflows/commit/d7468df9198f1461880fad5febb70f039daeb1e0))

## [0.11.0](https://github.com/apify/workflows/compare/v0.10.0...v0.11.0) (2023-01-03)


### Features

* consolidate changelog creation in release-pr-action ([#35](https://github.com/apify/workflows/issues/35)) ([eeb784e](https://github.com/apify/workflows/commit/eeb784e7ed1b2bb379f14daba7f1d11bba04fed8))


### Bug Fixes

* delete empty changesets after cloudformation deploy ([#33](https://github.com/apify/workflows/issues/33)) ([eab3f00](https://github.com/apify/workflows/commit/eab3f00dd79aee92d24a14c01f9c3bc82e0028cc))

## [0.10.0](https://github.com/apify/workflows/compare/v0.9.3...v0.10.0) (2022-12-21)


### Features

* read changelog from file ([#31](https://github.com/apify/workflows/issues/31)) ([d25d64a](https://github.com/apify/workflows/commit/d25d64ad6a5690d2e14374deea1d204c65cfe7b2))

## [0.9.3](https://github.com/apify/workflows/compare/v0.9.2...v0.9.3) (2022-12-13)


### Bug Fixes

* add git config to sync_branches_push ([#29](https://github.com/apify/workflows/issues/29)) ([8f2b171](https://github.com/apify/workflows/commit/8f2b171632de80fc40ee1e692176ba70141ea2ad))

## [0.9.2](https://github.com/apify/workflows/compare/v0.9.1...v0.9.2) (2022-12-13)


### Bug Fixes

* expanding paths invalidate_cloudfront ([#27](https://github.com/apify/workflows/issues/27)) ([c3645b8](https://github.com/apify/workflows/commit/c3645b8198f2f0c80d8ebb86c004e0de5a4fec8b))

## [0.9.1](https://github.com/apify/workflows/compare/v0.9.0...v0.9.1) (2022-12-13)


### Bug Fixes

* get commit author ([#25](https://github.com/apify/workflows/issues/25)) ([23a10a0](https://github.com/apify/workflows/commit/23a10a01e6c34db84024aebe33b9704ae35b8ea6))

## [0.9.0](https://github.com/apify/workflows/compare/v0.8.0...v0.9.0) (2022-12-12)


### Features

* add sync_branches_push.yaml workflow ([#23](https://github.com/apify/workflows/issues/23)) ([802529c](https://github.com/apify/workflows/commit/802529c32802efd7f51d9d3f766cfaa2a53ce9bd))
* get changelog from pr commits ([#22](https://github.com/apify/workflows/issues/22)) ([e4f78fb](https://github.com/apify/workflows/commit/e4f78fbc84317e5f99bd5285e29396648120d7d8))

## [0.8.0](https://github.com/apify/workflows/compare/v0.7.0...v0.8.0) (2022-11-30)


### Features

* add release_marker workflow ([#20](https://github.com/apify/workflows/issues/20)) ([d523b83](https://github.com/apify/workflows/commit/d523b83dc9d9141c598f41e5d5d76fcbfd4a6d49))

## [0.7.0](https://github.com/apify/workflows/compare/v0.6.2...v0.7.0) (2022-11-18)


### Features

* add release please action ([#17](https://github.com/apify/workflows/issues/17)) ([f2931ad](https://github.com/apify/workflows/commit/f2931adf5535b3de01bf9621e8a6784c6ffd27db))


### Bug Fixes

* make release workflow run on every push ([#19](https://github.com/apify/workflows/issues/19)) ([3ca2c33](https://github.com/apify/workflows/commit/3ca2c3360340e9a85f109d0a39177ba9ed28429f))
