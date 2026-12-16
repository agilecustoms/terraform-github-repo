# Changelog

## [2.0.1](https://github.com/agilecustoms/terraform-github-repo/compare/v2.0.0...v2.0.1) (2026-12-16)

### Dependencies update

* release with GitHub App instead of PAT GH_PUBLIC_RELEASES_TOKEN ([23daca9](https://github.com/agilecustoms/terraform-github-repo/commit/23daca985556a013a9348b01470a07c6be0627eb))

### Documentation

* AGENTS.md sections in rule 003 order [skip ci] ([91e50fd](https://github.com/agilecustoms/terraform-github-repo/commit/91e50fd005bd061c4777edd2060d46c33359b7d1))
* placeholders rule moved to code-standards [skip ci] ([e3fd243](https://github.com/agilecustoms/terraform-github-repo/commit/e3fd2437d9601814895659dcf2f857d0c2d0037e))


## [2.0.0](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.8...v2.0.0) (2026-11-27)

### ⚠ BREAKING CHANGES

* existing Pages site must be imported into github_repository_pages.repo, see docs/MIGRATION.md (v1 -> v2)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
* input ignore_vulnerability_alerts_during_read is removed, see docs/MIGRATION.md (v1 -> v2)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
* GitHub provider >= 6.12.0 is required, see docs/MIGRATION.md (v1 -> v2)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

### Documentation

* AGENTS.md w/o pointer to shared rules, implicit by directory hierarchy ([a446ba7](https://github.com/agilecustoms/terraform-github-repo/commit/a446ba778f26034181f3fb2d61a25ae14e2cb5b5))
* contribution.md, project keeps using next after release ([5fc631d](https://github.com/agilecustoms/terraform-github-repo/commit/5fc631d32c4c86ed24968d049901cfa501ea96e6))
* md reference-style links, grouped at the bottom [skip ci] ([4c54544](https://github.com/agilecustoms/terraform-github-repo/commit/4c54544231f90a8e4c59657bef91fb4349c8ac36))
* release procedure in docs/contribution.md, referenced from README and AGENTS.md ([a479398](https://github.com/agilecustoms/terraform-github-repo/commit/a479398d8bebd38f0b33ee4d15f6bb84c63d0164))
* wrap md lines at 120 chars [skip ci] ([0b510c3](https://github.com/agilecustoms/terraform-github-repo/commit/0b510c35d967311c58f633a766a94e3f162a8396))

### Features

* GitHub Pages via github_repository_pages ([2cbbaf7](https://github.com/agilecustoms/terraform-github-repo/commit/2cbbaf7459c359b83189ce5fce0b0f29a7b24d2c))
* remove input ignore_vulnerability_alerts_during_read, ignored by GitHub provider ([59baaa4](https://github.com/agilecustoms/terraform-github-repo/commit/59baaa483de3e071b5f0f459251c6ad70fa69b89))
* vulnerability alerts via github_repository_vulnerability_alerts, github provider >= 6.12.0 ([b132764](https://github.com/agilecustoms/terraform-github-repo/commit/b132764b20a2ee6700a421b682163305031bc937))

### Miscellaneous

* release secrets via value instead of deprecated plaintext_value ([e0df331](https://github.com/agilecustoms/terraform-github-repo/commit/e0df331786f201d81c8e6be59172d4ea20c3da1a))


## [1.2.8](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.7...v1.2.8) (2026-11-26)

### Documentation

* README structure (rule 002), AGENTS.md with internals ([174df94](https://github.com/agilecustoms/terraform-github-repo/commit/174df9423fba1c7150ee3e9ff4e099283be4979b))


## [1.2.7](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.6...v1.2.7) (2026-11-19)

### Dependencies update

* .releaserc.json same as gha-release: build: releases a patch, 'Dependencies update' section ([ed07e66](https://github.com/agilecustoms/terraform-github-repo/commit/ed07e66acc9e6730bec6cc96ab458dd1c4d2465e))
* make targets lint, test-tf-validate, test-tf, deps-*; pre-commit hook runs make lint ([099586a](https://github.com/agilecustoms/terraform-github-repo/commit/099586a42fb0369af165979b4749eefcd8bdaeea))


## [1.2.6](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.5...v1.2.6) (2026-11-11)

### Miscellaneous

* rename Validate-infra job to Validate (infra-only repo) [skip ci] ([260ce16](https://github.com/agilecustoms/terraform-github-repo/commit/260ce16d57259878d8dd3f0c7dce663cf35a7a70))
* tflint (all rules), typed and documented variables, variables.tf ([bb41ae4](https://github.com/agilecustoms/terraform-github-repo/commit/bb41ae4a818cd797d9776baf0a1ced1473526b16))


## [1.2.5](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.4...v1.2.5) (2026-10-29)

### Bug Fixes

* allow GitHub Pages with workflow build type without source branch ([fb7e172](https://github.com/agilecustoms/terraform-github-repo/commit/fb7e1724f56e60bc936f3a50e23881577380f562))
* correct actions_repository_access_level validation message ([ecb39b9](https://github.com/agilecustoms/terraform-github-repo/commit/ecb39b9b34f832c878176435741056e246d55b57))
* has_projects variable type must be bool ([c1d2393](https://github.com/agilecustoms/terraform-github-repo/commit/c1d23931b088a340dca42bec8c05d88e9925d3a1))
* require Terraform >= 1.9.0 for cross-variable validation ([98afb87](https://github.com/agilecustoms/terraform-github-repo/commit/98afb876aed91371dba2a4bc3a43ba09a6827c06))

### Miscellaneous

* add terraform tests ([b1d469a](https://github.com/agilecustoms/terraform-github-repo/commit/b1d469a0fb3fafa2b1c7ad3238a2af4c88111d4e))
* rename CI step to Terraform validate [skip ci] ([e0ea9a0](https://github.com/agilecustoms/terraform-github-repo/commit/e0ea9a0b5bd367531339bac3cfc726cc8f6fa13a))
* unify .gitignore sections [skip ci] ([063538b](https://github.com/agilecustoms/terraform-github-repo/commit/063538b8b294d5c87743a1188daad97f842226ae))


## [1.2.4](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.3...v1.2.4) (2026-10-09)

### Miscellaneous

* update GitHub actions to latest versions ([03d6e24](https://github.com/agilecustoms/terraform-github-repo/commit/03d6e2401632a2d995160a63f587907d29304826))


## [1.2.3](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.2...v1.2.3) (2026-02-01)

### Miscellaneous

* get rid of npm-extra-deps ([fa39113](https://github.com/agilecustoms/terraform-github-repo/commit/fa39113710747462c41de3533cfcddedbd9a417b))


## [1.2.2](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.1...v1.2.2) (2026-01-20)

### Miscellaneous

* use actions/checkout@v6 ([62ba563](https://github.com/agilecustoms/terraform-github-repo/commit/62ba563276e9170a9501354268ee5647751d4e6b))


## [1.2.1](https://github.com/agilecustoms/terraform-github-repo/compare/v1.2.0...v1.2.1) (2026-01-13)

### Miscellaneous

* use new checkout action for Build phase ([a808282](https://github.com/agilecustoms/terraform-github-repo/commit/a80828247d29ea71c1b64713311249c5b67ab989))


## [1.2.0](https://github.com/agilecustoms/terraform-github-repo/compare/v1.1.1...v1.2.0) (2025-11-09)

### Features

* add input 'dismiss_stale_reviews_on_push' (default true) to dismiss previous approvals if more changes were made ([dcc21f1](https://github.com/agilecustoms/terraform-github-repo/commit/dcc21f15cf893c63f9fffb7b2e29cce880bc6e4e))


## [1.1.1](https://github.com/agilecustoms/terraform-github-repo/compare/v1.1.0...v1.1.1) (2025-11-07)

### Miscellaneous

* rename job ([4f5513d](https://github.com/agilecustoms/terraform-github-repo/commit/4f5513d4d25d3a1bcdaacda7a57205b3147afc0c))


## [1.1.0](https://github.com/agilecustoms/terraform-github-repo/compare/v1.0.4...v1.1.0) (2025-11-07)

### Features

* required_status_checks - require certain checks to pass before PR can be merged ([f0b2004](https://github.com/agilecustoms/terraform-github-repo/commit/f0b20040e21266d9f5fdccd8f7faff7fe90d4d19))


## [1.0.4](https://github.com/agilecustoms/terraform-github-repo/compare/v1.0.3...v1.0.4) (2025-11-06)

### Bug Fixes

* change main branch protection rule ([1910109](https://github.com/agilecustoms/terraform-github-repo/commit/191010977f49cb95d8d6811036cd243065ca7e3b))


## [1.0.3](https://github.com/agilecustoms/terraform-github-repo/compare/v1.0.2...v1.0.3) (2025-10-01)

### Documentation

* replace image path with absolute URL to properly display in Terraform registry ([0e77c96](https://github.com/agilecustoms/terraform-github-repo/commit/0e77c969a7dba2d983ae70fcf4dc4400192fb9ba))


## [1.0.2](https://github.com/agilecustoms/terraform-github-repo/compare/v1.0.1...v1.0.2) (2025-09-30)

### Documentation

* cover scenario when import existing repo with default branch name other than 'main' ([4592354](https://github.com/agilecustoms/terraform-github-repo/commit/459235413c35c6a9b92f829c128737aa2e0dcbee))


## [1.0.1](https://github.com/agilecustoms/terraform-github-repo/compare/v1.0.0...v1.0.1) (2025-09-30)

### Documentation

* fix usage example ([fe942ec](https://github.com/agilecustoms/terraform-github-repo/commit/fe942ecc9e31b5da3135485689127bc32046d72d))


## [1.0.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.14.0...v1.0.0) (2025-09-30)

### ⚠ BREAKING CHANGES

* release

### Features

* release ([3b3cdbe](https://github.com/agilecustoms/terraform-github-repo/commit/3b3cdbe966a2528e0921803087fa76997113c387))

### Documentation

* add tags in header ([a111a5f](https://github.com/agilecustoms/terraform-github-repo/commit/a111a5f87f348ac2f143e3bdc3896645917d6e60))


## [0.14.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.13.5...v0.14.0) (2025-09-29)

### Features

* change release_branches default to be just 'main', remove 'next' ([059eef7](https://github.com/agilecustoms/terraform-github-repo/commit/059eef7a9bd53b8de09183da8f7317772ed2977a))


## [0.13.5](https://github.com/agilecustoms/terraform-github-repo/compare/v0.13.4...v0.13.5) (2025-09-29)

### Documentation

* usage example improved ([7f700f8](https://github.com/agilecustoms/terraform-github-repo/commit/7f700f850e19bf05a060919029c4ad1ceedbf728))


## [0.13.4](https://github.com/agilecustoms/terraform-github-repo/compare/v0.13.3...v0.13.4) (2025-09-28)

### Documentation

* add comment in vulnerability_alerts ([9693bcc](https://github.com/agilecustoms/terraform-github-repo/commit/9693bcc2a3d9050a141b03442d3688a42a1f2d54))


## [0.13.3](https://github.com/agilecustoms/terraform-github-repo/compare/v0.13.2...v0.13.3) (2025-09-28)

### Bug Fixes

* remove auto_init var, false value is always wrong, only true should be ([9601ddb](https://github.com/agilecustoms/terraform-github-repo/commit/9601ddbac30ea82032bc7a99a5e32430a18d737e))


## [0.13.2](https://github.com/agilecustoms/terraform-github-repo/compare/v0.13.1...v0.13.2) (2025-09-28)

### Miscellaneous

* codeowners commit should not trigger build ([f40ce6e](https://github.com/agilecustoms/terraform-github-repo/commit/f40ce6e9fb4a8607e8273add86c1509d6464560c))


## [0.13.1](https://github.com/agilecustoms/terraform-github-repo/compare/v0.13.0...v0.13.1) (2025-09-28)

### Bug Fixes

* reviewers_github in case if CODEOWNERS already exist ([5e33e68](https://github.com/agilecustoms/terraform-github-repo/commit/5e33e685c6a7d3b3d9e43eda5b0e5392d776edf9))


## [0.13.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.12.4...v0.13.0) (2025-09-27)

### Features

* change allow_update_branch default value ([226ac43](https://github.com/agilecustoms/terraform-github-repo/commit/226ac4317aa5109e629d90e4fe8ff58402f8f271))


## [0.12.4](https://github.com/agilecustoms/terraform-github-repo/compare/v0.12.3...v0.12.4) (2025-09-27)

### Documentation

* highlights and usage ([f2aefa3](https://github.com/agilecustoms/terraform-github-repo/commit/f2aefa31dfd0b5afe3100d383d28de39e745d995))


## [0.12.3](https://github.com/agilecustoms/terraform-github-repo/compare/v0.12.2...v0.12.3) (2025-09-27)

### Miscellaneous

* unify build workflow ([04a7f56](https://github.com/agilecustoms/terraform-github-repo/commit/04a7f56b294e60f79cc2ac155741a135676f8dba))


## [0.12.2](https://github.com/agilecustoms/terraform-github-repo/compare/v0.12.1...v0.12.2) (2025-09-27)

### Bug Fixes

* deployment_branch_policy property combination ([3f4d7ee](https://github.com/agilecustoms/terraform-github-repo/commit/3f4d7ee54f99fa99416a14b7d5a98c7fb620cffa))


## [0.12.1](https://github.com/agilecustoms/terraform-github-repo/compare/v0.12.0...v0.12.1) (2025-09-25)

### Miscellaneous

* tighten github_repository_environment ([4e8373b](https://github.com/agilecustoms/terraform-github-repo/commit/4e8373b3241407849a3751ad08d6e2f0c8fa43cc))


## [0.12.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.11.0...v0.12.0) (2025-09-24)

### Features

* add merge_queue support ([6fe15c1](https://github.com/agilecustoms/terraform-github-repo/commit/6fe15c1b8e6ec7b3b2bce31ae2ff89440cea811f))


## [0.11.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.10.0...v0.11.0) (2025-09-24)

### Features

* add required_code_scanning block ([1207b05](https://github.com/agilecustoms/terraform-github-repo/commit/1207b05e7dd065626f43dc18a77c4bc76da340b0))


## [0.10.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.9.0...v0.10.0) (2025-09-24)

### Features

* expose some more default vars ([d6baf15](https://github.com/agilecustoms/terraform-github-repo/commit/d6baf1569e590b1bb70db2c0288e5e70160f7894))


## [0.9.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.8.0...v0.9.0) (2025-09-24)

### Features

* simplify has_discussions and has_issues contract ([e5474a8](https://github.com/agilecustoms/terraform-github-repo/commit/e5474a884af110a5eaaaff5957f1203484f77eab))


## [0.8.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.7.0...v0.8.0) (2025-09-24)

### Features

* finalize github_repository params ([537673e](https://github.com/agilecustoms/terraform-github-repo/commit/537673e4b378d19947d337adb52d0c1dc8164573))


## [0.7.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.6.2...v0.7.0) (2025-09-24)

### Features

* intermediate commit with lots of new vars ([4a4735b](https://github.com/agilecustoms/terraform-github-repo/commit/4a4735b6de8bbcd2414f3c0fe42089d4865b2f8a))


## [0.6.2](https://github.com/agilecustoms/terraform-github-repo/compare/v0.6.1...v0.6.2) (2025-09-20)

### Miscellaneous

* update actions/checkout to v5 ([d498ccc](https://github.com/agilecustoms/terraform-github-repo/commit/d498cccf4708f2a6da8621dec63243bb6017afde))


## [0.6.1](https://github.com/agilecustoms/terraform-github-repo/compare/v0.6.0...v0.6.1) (2025-09-17)

### Documentation

* document defaults ([31e4b86](https://github.com/agilecustoms/terraform-github-repo/commit/31e4b86f7b7b17c8c841b1268f6dda4841ad6501))


## [0.6.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.5.0...v0.6.0) (2025-09-17)

### Features

* add require_last_push_approval ([8e9e559](https://github.com/agilecustoms/terraform-github-repo/commit/8e9e5599f96e096e9bd3e4cc2132c087b4be0270))


## [0.5.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.4.1...v0.5.0) (2025-09-17)

### Features

* rename variables, start documentation ([55f2ff4](https://github.com/agilecustoms/terraform-github-repo/commit/55f2ff458fb10e7560342e1c59f7cb7ad92dd30f))


## [0.4.1](https://github.com/agilecustoms/terraform-github-repo/compare/v0.4.0...v0.4.1) (2025-09-16)

### Bug Fixes

* update var description ([997fc97](https://github.com/agilecustoms/terraform-github-repo/commit/997fc97e8b59ec4ba6d7f289a75c1e200d41e669))


## [0.4.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.3.0...v0.4.0) (2025-09-15)

### Features

* add CODEOWNERS ([bc35a05](https://github.com/agilecustoms/terraform-github-repo/commit/bc35a055f2ca2677f700b6a5c0c2c545230fce60))


## [0.3.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.2.0...v0.3.0) (2025-09-07)

### Features

* configure PR review ([2e0e658](https://github.com/agilecustoms/terraform-github-repo/commit/2e0e65863fb2ea16d30f0037853cc7e1eaacd4cc))


## [0.2.0](https://github.com/agilecustoms/terraform-github-repo/compare/v0.1.0...v0.2.0) (2025-09-07)

### Features

* basic functionality - protected branches, tags and release environment ([a6a4208](https://github.com/agilecustoms/terraform-github-repo/commit/a6a420824170dceeab2fb02b483835dacf3d6748))