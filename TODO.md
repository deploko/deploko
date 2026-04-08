# Deploko — TODO

Tracking board for the `deploko` org. Items are organized by SDLC phase. Each phase maps to a milestone and a SemVer target.

**Versioning:** This project follows [Semantic Versioning 2.0.0](https://semver.org).
- `0.x.y` — pre-stable, public API may change
- `1.0.0` — stable public spec and CLI interface, managed cloud GA
- Breaking spec changes increment MINOR until `1.0.0`, then MAJOR

---

## Phase 0 — Repository Bootstrap
**Target:** `v0.1.0-alpha` | **Scope:** Infrastructure before code

### OSS Governance
- [ ] `README.md` — project overview, install, quickstart ✅
- [ ] `ARCHITECTURE.md` — layer model, data flow, tech choices ✅
- [ ] `CONTRIBUTING.md` — development setup, PR process, DCO sign-off requirement
- [ ] `CODE_OF_CONDUCT.md` — Contributor Covenant v2.1
- [ ] `SECURITY.md` — vulnerability disclosure policy, supported versions, contact
- [ ] `LICENSE` — Apache License 2.0
- [ ] `CHANGELOG.md` — Keep a Changelog format, linked to SemVer tags
- [ ] `.github/CODEOWNERS` — define review ownership per path
- [ ] `.github/ISSUE_TEMPLATE/bug_report.yml` — structured bug report
- [ ] `.github/ISSUE_TEMPLATE/feature_request.yml` — structured feature request
- [ ] `.github/ISSUE_TEMPLATE/spec_proposal.yml` — for deploy.toml schema changes
- [ ] `.github/PULL_REQUEST_TEMPLATE.md` — checklist: tests, docs, changelog, DCO
- [ ] `ROADMAP.md` — public roadmap by milestone

### Rust Workspace Setup
- [ ] Initialize Cargo workspace at repo root
- [ ] Create `crates/deploko-spec/` crate skeleton
- [ ] Create `crates/deploko-cli/` crate skeleton
- [ ] Configure `workspace.package` for shared metadata (version, authors, license)
- [ ] `rust-toolchain.toml` — pin stable toolchain version
- [ ] `.rustfmt.toml` — formatting rules
- [ ] `.clippy.toml` — lint configuration
- [ ] `deny.toml` — `cargo-deny` config (licenses, advisories, duplicates)
- [ ] `Makefile` or `justfile` — common dev tasks (`make test`, `make lint`, `make release`)

### CI/CD — GitHub Actions
- [ ] `ci.yml` — triggered on push/PR to `main` and `develop`
  - [ ] `cargo fmt --check`
  - [ ] `cargo clippy -- -D warnings`
  - [ ] `cargo test --workspace`
  - [ ] `cargo deny check`
  - [ ] Matrix: Linux, macOS, Windows × stable + MSRV
- [ ] `release.yml` — triggered on `v*` tag push
  - [ ] `cargo publish` to crates.io (deploko-spec first, then deploko-cli)
  - [ ] Build cross-platform binaries (x86_64, aarch64 × Linux, macOS, Windows)
  - [ ] Upload binaries to GitHub Release
  - [ ] Generate `CHANGELOG.md` section from conventional commits
- [ ] `security.yml` — weekly scheduled
  - [ ] `cargo audit` (RustSec advisory database)
  - [ ] `cargo deny check advisories`
  - [ ] Dependabot for Cargo dependencies (monthly auto-PRs)
- [ ] `docs.yml` — deploy `docs/` to GitHub Pages on merge to `main`

### DevSecOps — Supply Chain
- [ ] Enable GitHub secret scanning (repo setting)
- [ ] Enable GitHub push protection (block secrets on push)
- [ ] Enable Dependabot security updates (auto-PRs for CVEs)
- [ ] Configure Dependabot for Cargo (`dependabot.yml`)
- [ ] Add `cargo-deny` to CI (license + advisory + duplicate checks)
- [ ] Add `cargo-audit` to CI and weekly schedule
- [ ] SBOM generation on release (`cargo cyclonedx` or `cargo spdx`)
- [ ] Sign release binaries with `cosign` (keyless, GitHub OIDC)
- [ ] Publish SBOM as release artifact
- [ ] OpenSSF Scorecard integration (auto-runs on public repo)
- [ ] Branch protection rules on `main`: require PR, require CI pass, no force push
- [ ] Require DCO sign-off on all commits (`github.com/apps/dco`)

---

## Phase 1 — Spec Parser (`deploko-spec`)
**Target:** `v0.1.0` | **Crate:** `deploko-spec`

### Schema Definition
- [ ] Define `DeploySpec` top-level struct
- [ ] `[project]` — name, region, environment
- [ ] `[frontend]` — framework enum, repo, branch, build_cmd, env
- [ ] `[backend]` — runtime enum, dockerfile, scale (min/max), healthcheck
- [ ] `[database]` — engine enum, version, pooler bool, backups (schedule, retain)
- [ ] `[auth]` — enabled, providers (email, oauth list)
- [ ] `[storage]` — enabled, limit
- [ ] `[observability]` — logs, metrics, uptime, alerts
- [ ] `[env]` — key-value map with `${secrets.*}` reference syntax
- [ ] `[environments.*]` — override blocks for staging/production

### Parser Implementation
- [ ] TOML deserialization via `serde` + `toml` crate
- [ ] YAML deserialization via `serde_yaml` (same struct, alternate entrypoint)
- [ ] Custom deserializer for secret reference syntax `${secrets.KEY}`
- [ ] Custom deserializer for size strings (`"10gb"`, `"500mb"`)
- [ ] Custom deserializer for duration strings (`"30d"`, `"7d"`, `"1h"`)

### Validation Engine
- [ ] Required field validation with descriptive errors
- [ ] Enum value validation (framework, runtime, engine, provider names)
- [ ] Cross-field validation:
  - [ ] `auth.enabled = true` requires `database` block
  - [ ] `storage.enabled = true` requires `project.region`
  - [ ] `backend.scale.min` must be ≤ `backend.scale.max`
  - [ ] `database.backups.retain` must be valid duration
- [ ] Secret reference format validation
- [ ] Region string validation against supported region list
- [ ] Output: `ValidationError` enum with span information (line/col)

### CompiledSpec Output
- [ ] Define `CompiledSpec` serializable struct
- [ ] Environment overlay resolution (base + environment-specific overrides)
- [ ] Deterministic output — same input always produces byte-identical output
- [ ] JSON serialization of `CompiledSpec` for API transport

### Testing
- [ ] Unit tests for each field type parser
- [ ] Unit tests for each validation rule
- [ ] Integration tests: valid full spec parses correctly
- [ ] Integration tests: invalid specs produce correct error messages
- [ ] Snapshot tests for `CompiledSpec` JSON output
- [ ] Fuzz testing entry point (`cargo fuzz`)
- [ ] Test fixtures directory: `tests/fixtures/valid/`, `tests/fixtures/invalid/`

### Documentation
- [ ] Rustdoc for all public types and functions
- [ ] `docs/spec-reference.md` — full `deploy.toml` field reference
- [ ] `docs/validation-errors.md` — error code catalogue

### Publishing
- [ ] `Cargo.toml` metadata complete (description, keywords, categories, repository)
- [ ] `README.md` in crate root
- [ ] Publish `v0.1.0` to crates.io
- [ ] Create `v0.1.0` GitHub Release with CHANGELOG entry

---

## Phase 2 — CLI (`deploko-cli`)
**Target:** `v0.2.0` | **Crate:** `deploko-cli`

### Commands
- [ ] `deploko init` — detect stack, scaffold `deploy.toml` interactively
  - [ ] Framework detection (Next.js, SvelteKit, Astro, etc.)
  - [ ] Runtime detection (Dockerfile present, package.json, Cargo.toml, etc.)
  - [ ] Output sensible defaults for detected stack
- [ ] `deploko validate` — parse + validate `deploy.toml`, exit 1 on error
- [ ] `deploko plan` — dry-run, show diff of what will change (like `terraform plan`)
- [ ] `deploko up` — provision/update stack from spec
- [ ] `deploko down` — tear down stack (with `--confirm` flag, no accidental deletes)
- [ ] `deploko logs [service]` — tail logs from any service
- [ ] `deploko status` — show current stack health and endpoints
- [ ] `deploko promote <from> <to>` — promote environment (staging → production)
- [ ] `deploko backup` — trigger manual backup
- [ ] `deploko restore <backup-id>` — restore from backup with confirmation
- [ ] `deploko env set KEY VALUE` — set a secret
- [ ] `deploko env list` — list secret keys (not values)

### CLI Infrastructure
- [ ] Clap v4 with derive macros
- [ ] Config file: `~/.config/deploko/config.toml` (API token, default region)
- [ ] `DEPLOKO_API_TOKEN` environment variable override
- [ ] Colored output with `--no-color` flag support
- [ ] `--output json` flag for all commands (machine-readable)
- [ ] `--quiet` / `--verbose` flags
- [ ] Exit codes: 0 success, 1 validation error, 2 API error, 3 user abort

### API Client
- [ ] Async HTTP client (`reqwest` + `tokio`)
- [ ] Authentication: Bearer token
- [ ] Retry logic with exponential backoff (3 retries, 5s max)
- [ ] Timeout configuration
- [ ] Error types mapped from API responses

### Testing
- [ ] Unit tests for argument parsing
- [ ] Integration tests with mock API server (`wiremock`)
- [ ] `deploko validate` tested against spec fixtures
- [ ] CLI output snapshot tests

### Distribution
- [ ] Cross-compilation targets: `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, `aarch64-apple-darwin`, `x86_64-pc-windows-msvc`
- [ ] GitHub Actions release binary builds
- [ ] Install script (`install.sh`) hosted at `deploko.dev/install`
- [ ] Homebrew formula (tap: `deploko/tap`)
- [ ] Scoop manifest (Windows)
- [ ] Publish `deploko-cli` `v0.2.0` to crates.io
- [ ] Create `v0.2.0` GitHub Release with binaries

---

## Phase 3 — Managed Cloud (Private)
**Target:** `v0.3.0` | **Scope:** Provisioner + single region

> This phase is in a private repository. Tracked here for cross-repo visibility.

- [ ] Provisioner API — OpenAPI 3.1 spec published
- [ ] Single region: `ap-southeast-1` (Singapore)
- [ ] Coolify API integration layer
- [ ] Supabase Docker Compose orchestration
- [ ] Secret vault integration (HashiCorp Vault)
- [ ] Idempotent apply logic
- [ ] Staging → production promotion logic
- [ ] Tenant isolation model
- [ ] Billing integration (Stripe)
- [ ] Waitlist landing page at `deploko.dev`

---

## Phase 4 — Observability Bundle
**Target:** `v0.4.0` | **Scope:** Zero-config observability per project

- [ ] Auto-provision Grafana per project
- [ ] Auto-provision Loki (log aggregation)
- [ ] Auto-provision Prometheus (metrics)
- [ ] Auto-provision Uptime Kuma (uptime checks)
- [ ] Wire all services to dashboards automatically on `deploko up`
- [ ] Pre-built dashboards: service health, DB connections, request rate, error rate
- [ ] Alert channel configuration from `deploy.toml` `[observability.alerts]`
- [ ] `observe.<project>.deploko.app` subdomain auto-provisioned
- [ ] Backup dashboard: last backup time, size, restore history

---

## Phase 5 — Stability & GA
**Target:** `v1.0.0` | **Scope:** Stable API, stable spec

- [ ] `deploy.toml` schema frozen (no breaking changes without MAJOR bump)
- [ ] CLI interface frozen (no breaking changes without MAJOR bump)
- [ ] Provisioner API v1 published as OpenAPI spec (enables third-party provisioners)
- [ ] Self-hosting guide complete (`docs/self-hosting.md`)
- [ ] Full spec reference documentation at `docs.deploko.dev`
- [ ] Multi-region support (EU, US-East)
- [ ] Custom domain support for deployed services
- [ ] GitHub Actions integration (`deploko/action`)
- [ ] `v1.0.0` tag — stable release

---

## Ongoing — DevSecOps & Maintenance

### Dependency Management
- [ ] Weekly `cargo audit` run (CI scheduled)
- [ ] Monthly Dependabot PRs reviewed and merged
- [ ] `cargo deny` license policy enforced (no GPL in dependencies)
- [ ] MSRV (Minimum Supported Rust Version) declared and tested in CI

### Release Process (SemVer)
- [ ] All commits follow [Conventional Commits](https://www.conventionalcommits.org/) spec
  - `feat:` → MINOR bump
  - `fix:` → PATCH bump
  - `feat!:` or `BREAKING CHANGE:` → MAJOR bump (post-1.0.0)
- [ ] CHANGELOG generated from conventional commits on release
- [ ] Release tags: `v{MAJOR}.{MINOR}.{PATCH}` (e.g. `v0.1.0`, `v1.0.0`)
- [ ] Pre-release tags: `v0.1.0-alpha.1`, `v0.1.0-beta.1`, `v0.1.0-rc.1`
- [ ] Release checklist:
  - [ ] All tests pass on CI
  - [ ] `cargo deny check` passes
  - [ ] `cargo audit` clean
  - [ ] CHANGELOG updated
  - [ ] Version bumped in `Cargo.toml`
  - [ ] Tag pushed → triggers release workflow
  - [ ] crates.io publish succeeds
  - [ ] GitHub Release created with binaries + SBOM
  - [ ] Announcement posted (GitHub Discussions + deploko.dev/blog)

### Security Response
- [ ] Security contact published in `SECURITY.md` and `FUNDING.yml`
- [ ] CVE response target: patch within 7 days of confirmed vulnerability
- [ ] Private security advisory workflow enabled (GitHub)
- [ ] SBOM published with every release for downstream consumers

### Community
- [ ] GitHub Discussions enabled (Q&A, Ideas, Show and Tell)
- [ ] Issue triage: response within 5 business days
- [ ] `good first issue` labels applied to onboarding-suitable issues
- [ ] `help wanted` labels for community contribution targets
- [ ] Monthly contributor acknowledgement in CHANGELOG

---

## Icebox (Future / Unscoped)

- [ ] `deploy.toml` LSP (Language Server Protocol) for IDE autocompletion
- [ ] VS Code extension with schema validation
- [ ] Multi-region active-active deployment
- [ ] GPU workload support
- [ ] Distributed background workers
- [ ] `deploko pull` — generate `deploy.toml` from existing running stack (reverse scaffold)
- [ ] Terraform provider for Deploko (enables IaC workflows)
- [ ] Mobile-first observability dashboard
- [ ] Cost estimation in `deploko plan` output
- [ ] `deploko.my` SEA-regional landing page
