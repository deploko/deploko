# Deploko

> Drop a `deploko.toml`. Get a full stack. Grab a coffee.

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/deploko/deploko/badge)](https://scorecard.dev/viewer/?uri=github.com/deploko/deploko)

**Deploko** is a declarative full-stack deployment platform. Define your entire infrastructure in a single `deploko.toml` file. Deploko resolves, provisions, and wires it together — frontend, backend, database, auth, storage, observability, and backups included.

No dashboards. No DevOps degree. No surprise bills.

---

## The File

```toml
[project]
name   = "my-app"
region = "ap-southeast-1"

[frontend]
framework = "sveltekit"
repo      = "github.com/you/repo"
branch    = "main"
build_cmd = "pnpm build"

[backend]
runtime    = "rust"
dockerfile = "./Dockerfile"
scale      = { min = 1, max = 3 }

[database]
engine  = "postgres"
version = 16
pooler  = true
backups = { schedule = "daily", retain = "30d" }

[auth]
enabled   = true
providers = ["email", "google", "github"]

[storage]
enabled = true
limit   = "10gb"

[observability]
logs    = true
metrics = true
uptime  = true
alerts  = { email = ["ops@you.com"] }

[env]
DATABASE_URL = "${secrets.db_url}"
```

---

## Repositories

| Repo | Description | Docs |
|------|-------------|------|
| [deploko-spec](https://github.com/deploko/deploko-spec) | `deploko.toml` parser and validator (Rust crate) | [Spec Reference](docs/spec-reference.md) |
| [deploko-cli](https://github.com/deploko/deploko-cli) | CLI binary — `deploko up`, `deploko plan`, etc. | [CLI Reference](docs/cli-reference.md) |
| [deploko](https://github.com/deploko/deploko) | This repo — OSS docs and community hub | — |

---

## Install

```bash
# via cargo
cargo install deploko-cli

# via install script
curl -fsSL https://deploko.dev/install | sh

# via Homebrew
brew install deploko/tap/deploko
```

---

## Quick Start

```bash
# Scaffold a deploko.toml for your project
deploko init

# Preview what will be provisioned
deploko plan

# Provision everything
deploko up

# Tail logs from any service
deploko logs

# Promote staging → production
deploko promote staging production
```

See the [CLI Reference](docs/cli-reference.md) for all commands.

---

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md) for the system layer model, data flow, and the open/closed source boundary.

---

## Documentation

- [Spec Reference](docs/spec-reference.md) — all `deploko.toml` fields
- [CLI Reference](docs/cli-reference.md) — all commands and flags
- [Validation Errors](docs/validation-errors.md) — error catalogue
- [Self-Hosting Guide](docs/self-hosting.md) — run deploko on your own VPS
- [Tutorials](docs/tutorials/) — step-by-step guides

Full documentation at [docs.deploko.dev](https://docs.deploko.dev).

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). All contributions require a signed [DCO](https://developercertificate.org/).

## Security

See [SECURITY.md](SECURITY.md) for the vulnerability disclosure policy.

## Code of Conduct

[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — Contributor Covenant v2.1.

## License

Apache License 2.0 — see [LICENSE](LICENSE).

---

*Deploko — deploy it for you, relax.*
