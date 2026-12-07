# Secure Runtime

This document describes secure runtime practices for Hex registry infrastructure.

## Deployment Controls

Deployments are triggered via a Slack bot by authorized operators. The bot
initiates a CI pipeline (GitHub Actions) that builds Docker images and applies
Kubernetes manifests. Deployments are only automatically applied from the `main`
branch; other branches are validated but not deployed. The bot monitors rollout
progress (pod readiness) in real time and reports status back to Slack.
Rollbacks are performed manually by redeploying a previous commit via the same
mechanism. Concurrency controls prevent simultaneous deployments to the same
environment.

## Secrets Management

### In Development

| Practice | Status |
|----------|--------|
| No secrets in source code | Enforced |
| Environment-based configuration | Implemented |
| Separate credentials per environment | Implemented |

### In CI/CD

| Secret | Storage | Access |
|--------|---------|--------|
| GCP service account (application repos) | None in repo secrets | OIDC workload identity |
| GCP service account (infrastructure repo) | None in repo secrets | OIDC workload identity, scoped per environment |
| Database credentials | Runtime secrets | Production only |

### Production

| Aspect | Implementation |
|--------|----------------|
| Secrets storage | Encrypted with GCP KMS, stored in infrastructure config |
| Application repo CI access | OIDC workload identity federation (no long-lived keys) |
| Infrastructure repo CI access | OIDC workload identity federation (no long-lived keys), scoped per environment |
| Cloud access of the servers | Short-lived identity of the workload: a Google service account, and AWS web identity for the package storage. The servers hold no long-lived cloud access keys |
| Registry signing keys | Cloud KMS. Only the registry worker can sign, and the web servers can't. See [Signing](../supply-chain/signing.md#key-management) |
| Environment isolation | Separate credentials for staging and production |

### Hardening of the Servers

| Aspect | Implementation |
|--------|----------------|
| File system | The application runs with a read-only root file system |
| Outbound connections | Limited to the destinations that the application needs, and logged |
| Web and worker separation | The web servers answer requests. The workers build and sign the registry, and only they can use the signing key |
| Request bodies | A request body or a release's metadata in the Erlang term format is refused if it holds a struct |

## Service Ownership

### Response Team

The operators of the infrastructure respond to an incident. They have no fixed roles, see [Incident Response](../operations/incident-response.md#working-together).

## Monitoring

### Health and Availability

| Activity | Purpose |
|----------|---------|
| Health checks | Verify service availability |
| Uptime monitoring | Track service availability |

### Error Tracking

| Activity | Purpose |
|----------|---------|
| Error monitoring | Sentry integration |
| Alerting | Notification on anomalies |

### Metrics

| Activity | Purpose |
|----------|---------|
| Telemetry | Performance and usage metrics |
| Logging | Audit trail and debugging |

### Security Logs

These logs answer what code on a server did, also when the application reports no error.

| Log | Records |
|-----|---------|
| Process log | The programs that start in the application's containers |
| Connection log | The outbound connections of the application, and the network flows of the cluster |
| Database audit log | Database sessions, and reads of the account tables. Kept for 90 days |
| Storage logs | Reads of the private buckets, and the access log of the package storage |
| Request log | The client address and the body headers of every request |
| Firewall log | The firewall rule that decided each request |

## Related Documentation

- [Secure Build](./build.md) - Build pipeline and dependencies
- [Secure Process](./process.md) - Code review and quality assurance
- [Operations - Incident Response](../operations/incident-response.md) - Incident handling
