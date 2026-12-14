# Changelog

All notable changes to this project will be documented in this file.

Please choose versions by [Semantic Versioning](http://semver.org/).

* MAJOR version when you make incompatible API changes,
* MINOR version when you add functionality in a backwards-compatible manner, and
* PATCH version when you make backwards-compatible bug fixes.

## Unreleased

- feat: **sign the Darwin release binary with a stable identity.** `.goreleaser.yaml` gains a `builds[].hooks.post` step (`scripts/sign-darwin.sh`) that signs each Darwin target with the `bborbe local codesign` certificate and the fixed identifier `de.bborbe.obsidian-lint`, before archiving, so the cask installs a cert-keyed binary whose designated requirement (`identifier "de.bborbe.obsidian-lint" and certificate leaf = H"21185e9c…"`) is identical across releases instead of a per-build `cdhash`. The release now runs locally via `scripts/release.sh`, which refuses to build when the signing identity is absent from the login keychain; the GitHub Actions release workflow is removed because a CI runner holds no signing key.

## v0.5.2

- chore: update github.com/bborbe/errors to v1.7.3, github.com/bborbe/sentry to v1.11.3, github.com/bborbe/service to v1.12.4, github.com/onsi/ginkgo/v2 to v2.36.0, github.com/onsi/gomega to v1.45.0

## v0.5.1

- chore: update Go to 1.27.5 and github.com/bborbe/errors to v1.7.2, github.com/bborbe/sentry to v1.11.2, github.com/bborbe/service to v1.12.3, github.com/onsi/ginkgo/v2 to v2.35.0

## v0.5.0

- feat: publish as a Homebrew cask from a GoReleaser release

## v0.4.10

- chore: update go module dependencies

## v0.4.9

- chore: update github.com/bborbe/errors to v1.7.1, github.com/bborbe/sentry to v1.11.1, github.com/bborbe/service to v1.12.2

## v0.4.8

- chore: remove stale vulnerability ignore IDs that no longer apply
- ci: install Trivy from a pinned release tarball with sha256 verification (apt-key is gone from Ubuntu 26.04)

## v0.4.7

- chore: update Go to 1.27.4 and github.com/bborbe/service to v1.11.3, github.com/onsi/ginkgo/v2 to v2.34.0

## v0.4.6

- chore: update github.com/bborbe/errors to v1.6.6, github.com/bborbe/sentry to v1.10.7, github.com/bborbe/service to v1.11.2

## v0.4.5

- chore: bump golang.org/x/net to v0.62.0 (CVE-2026-97045)

## v0.4.4

- chore: update Go to 1.27.3 and github.com/bborbe/errors to v1.6.3, github.com/bborbe/sentry to v1.10.5, github.com/bborbe/service to v1.11.0, github.com/onsi/ginkgo/v2 to v2.33.1

## v0.4.3

- fix: bump `osv-scanner` to v2.6.0 so the Linux vulnerability gates stop failing. v2.3.1 pins `golang.org/x/tools` v0.38.0, whose SSA builder aborts with `unexpected expr: *ast.KeyValueExpr` on the promoted-field composite-literal key Go 1.27 permits in the Linux stdlib, so a repo on the old pin passes locally on darwin and fails only in Linux CI. Where `golang.org/x/net` is older than v0.60.0 it is raised to v0.60.0, clearing `GO-2026-6603/6610/6611/6612/6617`, which fail both `vulncheck` and `trivy`.
## v0.4.2

- chore: update Go to 1.27.2 and github.com/bborbe/errors to v1.6.2, github.com/bborbe/sentry to v1.10.3, github.com/onsi/gomega to v1.44.0

## v0.4.1

- chore: update github.com/bborbe/errors to v1.6.1, github.com/bborbe/sentry to v1.10.2, github.com/bborbe/service to v1.10.14

## v0.4.0

- feat: add .reviewignore for the PR size gate

## v0.3.4

- chore: update Go to 1.27.1

## v0.3.3

- chore: update github.com/bborbe/sentry to v1.10.1, github.com/bborbe/service to v1.10.11, github.com/onsi/gomega to v1.43.0

## v0.3.2

- chore: update github.com/bborbe/errors to v1.6.0, github.com/bborbe/sentry to v1.10.0, github.com/bborbe/service to v1.10.10

## v0.3.1

- chore: update github.com/bborbe/errors to v1.5.21, github.com/bborbe/sentry to v1.9.27

## v0.3.0

- feat: opt into `autoMerge.trivial` for mechanically-trivial update PRs

## v0.2.15

- chore: update Go to 1.27.0 and update dependencies

## v0.2.14

- chore: Move `gofmt -w` to run last in the `format` target so golines wrapping is normalized before the gofmt lint check
- chore: Bump golangci-lint to v2.13.1 (fixes staticcheck `buildir` panic on Go 1.27 AST)
- chore: Bump errcheck to v1.20.0 (fixes `package "context" without types` on Go 1.27)

## v0.2.13

- update Go to 1.26.6 and update dependencies

## v0.2.12

- update Go to 1.26.5 and update dependencies

## v0.2.11

- fix: Stop vault-file loops promptly when caller cancels context

## v0.2.10

- Bump `golang.org/x/text` to v0.39.0 (CVE-2026-56852)

## v0.2.9

- bump go toolchain to 1.26.5
- update bborbe/errors, sentry, service, argument, collection, math, parse, run, time, validation dependencies
- update ginkgo, gomega, sentry-go, golang.org/x dependencies

## v0.2.8

- bump Go toolchain to 1.26.4
- update bborbe/service to v1.10.1, bborbe/sentry to v1.9.18
- update onsi/ginkgo v2.29.0, gomega v1.41.0
- update golang.org/x/net, x/sys, x/tools and other stdlib deps
- exclude cloud.google.com/go v0.26.0 to resolve dependency conflict

## v0.2.7

- bump go 1.26.2 → 1.26.3
- bump bborbe/errors, sentry, service, run
- bump getsentry/sentry-go v0.46.1 → v0.46.2

## v0.2.6

- chore: Migrate to tools.env + Makefile @version pattern; remove tools.go and obsolete replace block. go.mod reduced from 449 to 46 lines

## v0.2.5

- bump Go to 1.26.2
- update golangci-lint to v2.11.4 and gosec to v2.25.0
- upgrade bborbe/* libs (errors, sentry, service, run, time, etc.)
- update osv-scanner to v2.3.5 and counterfeiter to v6.12.2
- add new vuln ignore entries for bbolt, aws-sdk-go-v2

## v0.2.4

- Update multiple dependencies (docker, containerd, opentelemetry, go-git, etc.)
- Remove k8s exclude block and replace k8s.io/kube-openapi replace directive
- Add new replace directives for charmbracelet, ginkgolinter, and opencontainers
- Bump golang.org/x/* packages (crypto, net, sys, term, text)

## v0.2.3

- fix: use go-version-file in CI to match go.mod version

## v0.2.2

- chore: verify project health — all tests pass, linting clean, no vulnerabilities

## v0.2.1

- chore: verify project health — all tests pass, linting clean, no vulnerabilities

## v0.2.0

- Update Go to 1.26.0
- Update GitHub Actions workflows to use checkout@v6
- Switch Claude Code review workflow to label-triggered activation
- Update multiple dependency versions including bborbe packages, Google OSV scanner, and golang.org/x packages
- Upgrade golangci-lint from v1 to v2
- Standardize Makefile: add .PHONY declarations, multiline trivy, mocks mkdir
- Update .golangci.yml to v2 format
- Setup dark-factory config

## v0.1.3

- Update GitHub workflows to v1 plugin system
- Simplify Claude Code action with inline conditions
- Add ready_for_review and reopened triggers

## v0.1.2

- Update Go from 1.25.5 to 1.25.6
- Update github.com/bborbe/* dependencies to latest versions
- Update github.com/onsi/ginkgo/v2 from v2.26.0 to v2.28.1
- Update github.com/onsi/gomega from v1.38.2 to v1.39.1
- Update golang.org/x toolchain dependencies

## v0.1.1

- Remove unused Gemini CLI GitHub Actions workflows and commands

## v0.1.0

- Add CLI tool for detecting broken wiki links in Obsidian vaults
- Add support for all Obsidian link formats: [[Note]], [[Note|alias]], [[Note#Heading]], ![[embeds]]
- Add case-insensitive link resolution with alias support from YAML frontmatter
- Add validation for embedded files (images, PDFs, etc.)
- Add text and JSON output formats
- Add comprehensive test suite with 81-100% coverage
- Add exit codes: 0 (no broken links), 1 (broken links found)
