# Technical controls mapped to the HIPAA Security Rule and GDPR

> [!WARNING]
> This is not a statement of compliance, a certification or legal advice. It shows which technical mechanisms relate to which requirements and where the gaps are. The system is local and holds only synthetic data. Administrative and physical safeguards, contracts with processors (BAA, DPA), a DPIA, records of processing and a DPO are out of scope.

States: **yes** means configured and tested; **partial** means present with a known gap; **no** means not implemented. "Simulated" means it works locally and is replaced in a cloud (ADR-0001).

## HIPAA Security Rule (45 CFR 164.312 and related)

| Requirement | Mechanism | State | Check | Gap |
|---|---|---|---|---|
| 164.312(a)(1) access control | Kubernetes RBAC, separate ServiceAccounts, Argo CD without admin, AppProject limits; upstream roles in OpenMRS | partial | `make test`, ADR-0010, ADR-0011 | No SSO or MFA; one shared `ops` account in Argo CD; OpenMRS roles are not adapted to an organisation |
| 164.312(a)(2)(i) unique user identification | OpenMRS accounts; separate DB users | partial | `deploy/base/db/sql.yaml` in `medera` | No user directory (LDAP, OIDC) |
| 164.312(a)(2)(iv) encryption at rest | SSE-C for DB backups, encrypted Kopia repository, sealed OpenBao | partial | ADR-0007, ADR-0008 | PVCs are not encrypted (simulated) |
| 164.312(b) audit controls | Pod logs in Loki for 7 days, Argo CD sync history | partial | ADR-0013 | No Kubernetes API audit log; 7 days is short; logs are not tamper-proof |
| 164.312(c)(1) integrity | Image signatures verified by Kyverno, restore test with row comparison, ROW binlog | yes | `scripts/test-supply-chain.sh`, `make backup-test` | No integrity control for patient records outside the DB |
| 164.312(d) authentication | Generated passwords instead of upstream defaults (a test proves the default does not work) | partial | `make test-app` | No MFA |
| 164.312(e)(1) transmission security | TLS at the entry with HSTS, TLS to MariaDB with verification, TLS to Garage and OpenBao | partial | `make test-app`, ADR-0006 | No mTLS between Envoy and pods |
| 164.308(a)(7) contingency plan | Full backups every 6 h, PITR, Velero, weekly restore test, DR drill | yes | `make backup-test`, `make dr-drill` | Backups are on the same Mac (simulated separate site) |
| 164.308(a)(1)(ii)(D) activity review | Alertmanager alerts with runbooks, Grafana dashboards | partial | `make test-alert` | No SIEM, no rules for suspicious activity |
| 164.308(a)(5)(ii)(B) malicious software | trivy in CI, only signed images from our registry | partial | `scan-gate-selftest` | No runtime detection (Falco is deferred, ADR-0014) |

## GDPR, Article 32 and related (health data is a special category, Article 9)

| Article | Mechanism | State | Gap |
|---|---|---|---|
| 5(1)(c), 25 minimisation, protection by default | Synthetic data only, no default passwords, PSA restricted, Kyverno, no frontend egress | partial | No retention policy for medical records |
| 5(1)(e) storage limitation | Backups and logs are kept for 7 days | partial | Periods are not aligned with medical law; no procedure to delete a patient from backups |
| 32(1)(a) pseudonymisation and encryption | Encryption in transit and of backups | partial | No pseudonymisation; volumes are not encrypted (simulated) |
| 32(1)(b) confidentiality, integrity, availability | NetworkPolicy, RBAC, image signatures, DB replica with failover | partial | One physical host |
| 32(1)(c) restoring access | PITR, Velero, restore runbook, measured RTO and RPO | yes | Measured only locally |
| 32(1)(d) regular testing | CI on every push, weekly restore test, weekly image rescan, a separate staging environment | yes | No penetration test |
| 30 records of processing | | no | Organisational measure |
| 33 breach notification within 72 h | Alerts in prod, runbooks | partial | No security incident process |
| 15-17 data subject rights | Upstream OpenMRS functions (void, purge) | not verified | Deletion from backups and logs is not solved |

## Minimum for real patient data
1. A cloud with a BAA or DPA, volumes and backups encrypted with KMS keys, backups in a separate region or account.
2. SSO with MFA for OpenMRS, Argo CD and Grafana; a user directory; Kubernetes API audit logs in immutable storage.
3. mTLS inside the cluster and limited egress for the DB.
4. Retention periods required by national law and a procedure to delete a person's data from backups.
5. A DPIA, records of processing, a security incident process and a penetration test.
