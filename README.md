# Momken Frontend API

**The customer-facing runtime API for Momken Platform.**

Momken Frontend API is the public runtime that browser applications and the Momken client SDK use for end-user authentication, sessions, profiles, organizations, OAuth consent, external connections, agent invocations, notifications, webhook subscriptions, and SCIM provisioning.

This repository is derived from [Wacht Frontend API](https://github.com/wacht-platform/frontend-api). It preserves the upstream Go + Fiber architecture while the Momken namespace and integrations are migrated.

## Platform architecture

- [Momken Platform](https://github.com/dawoodalbarakani/Momken-Platform) — Rust control plane, operator APIs, gateway, worker, and agent runtime.
- [Momken Console](https://github.com/dawoodalbarakani/Momken-Console) — React + Vite operator console.
- [Momken Frontend API](https://github.com/dawoodalbarakani/Momken-Frontend-API) — Go customer runtime API.
- [Momken React SDK](https://github.com/dawoodalbarakani/Momken-React-SDK) — client components and framework adapters.

## Technology

- Go and Fiber
- PostgreSQL via GORM
- Redis sessions and caching
- JWT and Argon2 password hashing
- NATS messaging
- AWS-compatible object storage integrations

## Development

```bash
go mod download
go test ./...
go run main.go
```

Configuration is supplied through environment variables. Never commit production credentials or place server secrets in frontend build variables. The upstream Go module path remains in place during this initial compatibility phase and will be migrated consistently with package imports.

## Attribution and license

Derived from **Wacht Frontend API**. Preserve upstream notices and identify Momken modifications.

Licensed under **GNU Affero General Public License v3.0 only (AGPL-3.0-only)**. See [LICENSE.md](./LICENSE.md).
