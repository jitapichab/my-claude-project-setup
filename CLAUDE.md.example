# OrbitPay Secrets-Hardened Infrastructure

## Project Overview
Payment gateway connector with secrets management, zero-downtime credential rotation, and monitoring. Simulates AWS Secrets Manager via LocalStack on minikube.

## Tech Stack
| Component | Tool | Purpose |
|-----------|------|---------|
| Secrets Store | LocalStack (AWS SM) + ESO | Centralized secrets with K8s-native sync |
| Orchestration | Minikube + Argo Rollouts | Local K8s with canary deployments |
| Service Mesh | Istio Ambient | mTLS without sidecar overhead |
| Monitoring | Prometheus + Grafana | Metrics, alerts, dashboards |
| App Framework | Python FastAPI | Async HTTP with Prometheus client |
| CI/CD | GitHub Actions | Lint, test, build, push to DockerHub |

## Directory Layout
- `services/` - Python microservices (payment-gateway-connector, vaultgateway-mock)
- `k8s/` - Kubernetes manifests organized by component
- `scripts/` - Setup, teardown, rotation, and demo scripts
- `.github/workflows/` - CI/CD pipeline

## Session Roles
- **Worker**: Formulates plan, executes implementation. Writes code, tests, manifests.
- **Supervisor**: Reviews all worker output. Checks security, code quality, consistency.

## Commit Conventions
- Use [Conventional Commits](https://www.conventionalcommits.org/): `type(scope): description`
- Types: `feat`, `fix`, `docs`, `chore`, `ci`, `test`, `refactor`
- Scopes: `scaffold`, `setup`, `vaultgateway`, `connector`, `k8s`, `secrets`, `rollouts`, `istio`, `monitoring`, `rotation`, `ci`
- Each commit = one self-contained epic. Target 10+ commits.
- All work on `master` branch.

## Code Standards
- Python: FastAPI, type hints, async where beneficial, `ruff` for linting
- Dockerfiles: Multi-stage builds, non-root user, minimal base images
- K8s manifests: Resource limits on all containers, readiness/liveness probes, least-privilege RBAC
- Scripts: `set -euo pipefail`, `command -v` checks, colored output, error handling
- Secrets: NEVER in code, env vars baked in images, or logs. Always via volume mounts from K8s Secrets synced by ESO

## Architecture Decisions
- **Dual-credential pattern**: App holds `current` + `previous` keys; tries current first, falls back to previous. Zero dropped transactions.
- **Hot-reload via file watcher**: `watchfiles` monitors `/etc/secrets/` volume mount. No pod restart needed for rotation.
- **ESO refresh 30s**: External Secrets Operator polls LocalStack every 30s. Combined with kubelet volume sync (~60s), total propagation ~90s.
- **Namespace isolation**: `orbitpay`, `vaultgateway`, `localstack`, `external-secrets`, `monitoring` with NetworkPolicies between them.

## Testing
- Unit tests with `pytest` using realistic mocked data
- Mock VaultGateway responses for connector tests
- Test dual-credential fallback, hot-reload, and health check logic
- End-to-end demo script validates zero-downtime rotation

## Documentation
- `DESIGN.md`: Engineering trade-offs, failure scenarios, PCI-DSS alignment
- `SETUP.md`: Step-by-step guide with prerequisites, commands, and troubleshooting
- `README.md`: Project overview and quick start
