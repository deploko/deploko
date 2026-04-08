# Deploko — Architecture

This document covers the public, open-source architecture of Deploko. Internal provisioner and business layer details are maintained separately.

---

## System Overview

```
┌──────────────────────────────────────────────────────┐
│                    User                               │
│            deploko.toml  +  deploko CLI                │
└───────────────────────┬──────────────────────────────┘
                        │
          ┌─────────────▼─────────────┐
          │     deploko-spec          │  [Apache-2.0]
          │  parse → validate →       │
          │  compile → CompiledSpec   │
          └─────────────┬─────────────┘
                        │
          ┌─────────────▼─────────────┐
          │     deploko-cli           │  [Apache-2.0]
          │  init / plan / up / down  │
          │  logs / promote / backup  │
          └─────────────┬─────────────┘
                        │  HTTPS (CompiledSpec JSON)
          ┌─────────────▼─────────────┐
          │   Provisioner API         │  [closed source]
          │   POST /v1/deployments    │
          │   GET  /v1/plan           │
          │   ...                     │
          └─────────────┬─────────────┘
                        │
          ┌─────────────▼─────────────┐
          │   Runtime Layer           │  [managed infra]
          │   Coolify  +  Supabase    │
          └─────────────┬─────────────┘
                        │
          ┌─────────────▼─────────────┐
          │   Observability Bundle    │  [managed infra]
          │   Grafana + Loki +        │
          │   Prometheus + Uptime Kuma│
          └──────────────────────────┘
```

---

## Open Source Boundary

```
PUBLIC (Apache-2.0)                   PRIVATE (Deploko)
─────────────────────────────         ─────────────────────────────
deploko-spec                          Provisioner API service
  ├── deploko.toml schema              Coolify integration layer
  ├── TOML parser              Supabase orchestration
  ├── validation engine               Secret vault integration
  └── CompiledSpec output             Billing and tenant management

deploko-cli                           deploko-website
  ├── all user-facing commands        Pricing pages
  ├── Provisioner API client          Payment integration
  └── install scripts                 Waitlist and onboarding
```

**Design intent:** The spec is an open standard. Any developer can build their own provisioner against self-hosted Coolify + Supabase. The managed cloud is Deploko's monetization layer, not the mechanism of lock-in.

---

## Layer Descriptions

### Layer 1 — Spec Compiler (`deploko-spec`)


- Input: raw TOML string
- Output: `CompiledSpec` (validated, defaults applied, environment overlay merged)
- Deterministic: same input always produces byte-identical output
- Open source, published to crates.io

See [`deploko-spec` repo](https://github.com/deploko/deploko-spec) for internals.

### Layer 2 — CLI (`deploko-cli`)

User-facing binary. Calls `deploko-spec` to parse and compile, then sends `CompiledSpec` to the Provisioner API. Handles polling, streaming logs, and user output.

- Binary name: `deploko`
- Distributed as prebuilt binaries (Linux, macOS, Windows) and via crates.io
- Open source, Apache-2.0

See [`deploko-cli` repo](https://github.com/deploko/deploko-cli) for internals.

### Layer 3 — Provisioner API (closed source)

Receives `CompiledSpec`, diffs against current infrastructure state, and drives Coolify and Supabase to match the desired state. Idempotent — re-running the same spec is a no-op.

- OpenAPI 3.1 spec published at `deploko.dev/openapi.yaml`
- Third parties can implement a compatible provisioner (self-hosting path)
- Closed source

### Layer 4 — Runtime

Coolify manages container deployments (frontend, backend, workers). Supabase manages the BaaS layer (Postgres, auth, storage, realtime, edge functions).

Both are open source and can be self-hosted.

### Layer 5 — Observability

Grafana, Loki, Prometheus, and Uptime Kuma — auto-provisioned per project on `deploko up`. Accessible at `observe.{project}.deploko.app`. All open source, zero per-seat cost to users.

---

## Spec File Resolution Order

```
1. --spec flag path (if provided)
2. ./deploko.toml
3. Error: NoSpecFile
```

---

## Environment Promotion Model

```
deploko.toml (base config)
  └── environments/
        ├── staging   (overrides)
        └── production (overrides)

deploko promote staging production
  → snapshot DB (optional, default: true)
  → apply production spec
  → verify health
```

---

## Technology Choices

| Component | Technology | Rationale |
|---|---|---|
| Spec parser / CLI | Rust | Single binary, no runtime, crates.io distribution |
| Spec format | TOML | Single format, unambiguous, Rust-native |
| Frontend runtime | Coolify | Open source, Docker-native, covers static + SSR |
| BaaS | Supabase | Open source, Postgres-native, auth + storage + realtime |
| Observability | Grafana + Loki + Prometheus + Uptime Kuma | Fully open source, no per-seat pricing |

---

## Self-Hosting

`deploko-spec` and `deploko-cli` work against any provisioner that implements the Deploko Provisioner API. The reference self-hosting target is Coolify + Supabase on a single VPS.

See [Self-Hosting Guide](docs/self-hosting.md).
