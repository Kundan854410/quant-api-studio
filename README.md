# QuantStudio API

Quantrinity's open-source API testing and developer workbench.

- Web: https://studio.quantrinity.in
- License: MIT (see [`LICENSE`](LICENSE) and [`NOTICES.txt`](NOTICES.txt))
- Upstream: [hoppscotch/hoppscotch](https://github.com/hoppscotch/hoppscotch) (MIT)

QuantStudio API is a fork of Hoppscotch. It keeps the upstream feature set and
adds Quantrinity integration: QuantID sign-in (OIDC) and the QuantI AI gateway.

## Features

Inherited from upstream:

- REST, GraphQL, WebSocket, Server-Sent Events, Socket.IO and MQTT clients
- Collections, environments, history, pre-request scripts and post-request tests
- Auth helpers: Basic, Bearer, OAuth 2.0, OIDC/PKCE
- Teams, workspaces and an admin dashboard (`packages/hoppscotch-sh-admin`)
- CLI (`packages/hoppscotch-cli`), desktop app and agent

Quantrinity additions (configuration in `.env.quantrinity.example`):

- QuantID SSO via `QUANTID_ISSUER` (`https://id.quantmail.in/oidc`)
- QuantI AI endpoint via `QUANTI_AI_URL` (`https://ai.quantrinity.in/v1`)

## Repository layout

The pnpm monorepo layout is unchanged from upstream. Package directories keep
their `hoppscotch-*` names so workspace builds and imports keep working.

| Package | Purpose |
| --- | --- |
| `packages/hoppscotch-selfhost-web` | Self-hosted web app (QuantStudio API web, port 3030) |
| `packages/hoppscotch-sh-admin` | Admin dashboard |
| `packages/hoppscotch-backend` | NestJS backend |
| `packages/hoppscotch-common` | Shared UI and app logic |
| `packages/hoppscotch-cli` | Command-line runner |

## Development

Requirements: Node.js 22, pnpm 10.

```sh
cp .env.example .env
cat .env.quantrinity.example >> .env
pnpm install
pnpm dev
```

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for contribution guidelines and
[`SECURITY.md`](SECURITY.md) for reporting vulnerabilities.

## CI

- `.github/workflows/quant-ci.yml`: governance checks (JSON validity, required
  license/notice files) plus install and tests.
- `.github/workflows/tests.yml`: upstream test workflow.

## License and attribution

QuantStudio API is released under the MIT License. It is based on
[Hoppscotch](https://github.com/hoppscotch/hoppscotch), copyright Hoppscotch
and contributors, also MIT. The upstream license is kept in
[`LICENSE`](LICENSE); attribution details are in [`NOTICES.txt`](NOTICES.txt).
QuantStudio API is not affiliated with or endorsed by the Hoppscotch project.
