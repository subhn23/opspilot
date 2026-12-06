# OpsPilot

**An infrastructure operating system in Go**: one control plane for a small high-availability estate running on physical servers (Proxmox), covering provisioning, deployments, reverse proxying, DNS, logs, metrics and topology.

> **Status: early stage.** The architecture and module scaffolding are in place and parts of the control plane run, but several integrations are still being finished. See [TODO.md](./TODO.md) for the exact list, and [INFRASTRUCTURE_PLAN.md](./INFRASTRUCTURE_PLAN.md) for the design it implements.

Project page: <https://subhendra.com/projects/opspilot>

## What it is for

OpsPilot is designed around a two-server, high-availability setup for a Go development team (roughly 2,000 to 10,000 users): zero or smooth downtime for planned maintenance, multiple environments (dev, staging, testing, production), and no dependence on a public cloud.

## Modules

| Module | Package | Purpose |
|---|---|---|
| Authentication and audit | `internal/auth`, `internal/audit` | Users, roles, MFA enrolment, audit log |
| Terraform provisioning | `internal/terraform` | Create per-environment workspaces from `terraform/base` against the Proxmox API |
| OpsDeploy | `internal/deploy` | Build, push, deploy and roll back services; registry sync between hosts |
| OpsProxy | `internal/proxy` | Native reverse proxy with manual SSL management |
| DNS | `internal/dns` | Manage records on a Windows DNS server |
| Metrics and logs | `internal/metrics` | Container stats and log streaming over WebSockets |
| OpsVisualizer | `internal/visualizer` | Live topology map of hosts, VMs and containers |
| Remote execution | `internal/ssh` | SSH client used for deployments and DNS |

The web UI (`ui/`) is server-rendered Go templates styled with Tailwind CSS.

## Tech stack

Go, Gin, GORM with PostgreSQL, Gorilla WebSocket, the Docker engine client, Terraform (Proxmox provider), Tailwind CSS.

## Getting started

Requirements: Go (see `go.mod`), PostgreSQL, Docker, Node.js (for the CSS build) and Terraform.

```bash
cp example.env .env          # then fill in the values; never commit .env
npm install
npm run build:css            # builds ui/static/css/output.css
go run .
```

`example.env` documents every setting, including the database, Proxmox API token, SSH deployment user, registry and VictoriaMetrics URL. Replace all placeholder values before running anywhere real.

## Repository layout

```
main.go                # HTTP routes, WebSocket endpoints, service wiring
internal/              # modules listed above, plus config, crypto, events and models
terraform/base/        # base Terraform templates mirrored into each environment
ui/                    # templates and static assets
scripts/               # verification scripts for backup, sync, scan, update and websockets
INFRASTRUCTURE_PLAN.md # the full architecture and design document
TODO.md                # remaining integration work
```

## Roadmap

The outstanding work is tracked in [TODO.md](./TODO.md): session and JWT validation, Terraform template mirroring, Git and SSH steps in OpsDeploy, Windows DNS over SSH, real Docker stats and a VictoriaMetrics sink, and Postgres WAL archiving.

## License

[MIT](./LICENSE)
