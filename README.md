# medera-docs

Documentation for Medera, an electronic medical records system based on OpenMRS 3 that runs on Kubernetes. All data is synthetic.

- [Architecture decisions](adr/). Start with [ADR-0015](adr/0015-repositories-and-environments.md): repositories, clusters, branches and releases.
- [Runbooks](runbooks/README.md), one per alert
- [Controls mapped to HIPAA and GDPR](compliance/hipaa-gdpr-controls.md), with gaps

| Repository | Holds |
|---|---|
| [medera](https://github.com/rsmrtk/medera) | application manifests, branding, browser test |
| [medera-infra](https://github.com/rsmrtk/medera-infra) | clusters, platform, monitoring, policies |
| [medera-envs](https://github.com/rsmrtk/medera-envs) | what runs in staging and prod |
| [medera-workflow](https://github.com/rsmrtk/medera-workflow) | shared CI, image mirror and signing |

Medera grew out of [dsogrowth-001](https://github.com/rsmrtk/dsogrowth-001), which keeps the original stage reports.
