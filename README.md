# DR Case Study — a 2,000-Engineer SaaS on AWS

A **practical, step-by-step disaster-recovery plan** applying the [PostgreSQL Disaster Recovery playbook](https://baluraut.github.io/postgres-dr-playbook/) to a realistic company — **NimbusPay**, a payments SaaS with ~2,000 engineers, running **Aurora + RDS PostgreSQL** on AWS.

🔗 **Live:** https://baluraut.github.io/dr-case-study/

## What's inside

- **The premise, addressed honestly** — turns "only 2 of 2,000 have AWS access, so it can't be hacked" into a design principle: make compromise *hard*, but survive it anyway via one immutable, cross-account backup.
- **RPO/RTO tiering** — the payments ledger (≤5s / ≤5m, Aurora Global Database), the core app (≤1m / ≤30m, RDS Multi-AZ + cross-region replica), and analytics (≤24h / ≤4h, PITR + nightly snapshot).
- **Architecture, three ways** — an **ASCII topology**, an **entity (ER) diagram** of the DR object model, and a **sequence diagram** of the region-failover flow.
- **Backup + account-hardening design** with real AWS CLI — Aurora Global Database, RDS replicas, AWS Backup compliance-mode Vault Lock, org SCPs that deny snapshot/vault deletion, SSO + MFA with no long-lived keys, OIDC-scoped CI roles, and GuardDuty.
- **Five step-by-step runbooks** — (A) bad DELETE → PITR, (B) AZ failure → auto-failover, (C) full region outage → promote + repoint, (D) account compromise / ransomware → restore from the untouchable vault, (E) silent corruption.
- **A drill calendar and a 10-point readiness scorecard.**

The through-line: **access control lowers the chance of disaster; tiered targets, an immutable backup, and rehearsed runbooks lower the cost of every disaster — including the ones access control can't prevent.**

## Publish (GitHub Pages)

Push to `dr-case-study`, then **Settings → Pages → Source: `main` / root**.

---

Part of the [Backend Engineer's Field Library](https://baluraut.github.io/field-library/) · companion to the [PostgreSQL Disaster Recovery playbook](https://baluraut.github.io/postgres-dr-playbook/).
