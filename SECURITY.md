# Security Policy — Charmed Airflow Documentation

## Reporting a Vulnerability

The easiest way to report a security issue is through a [GitHub Private Security Report](https://github.com/canonical/charmed-airflow-documentation/security/advisories/new) with a description of the issue, the steps you took to create the issue, affected versions, and, if known, mitigations for the issue.

Alternatively, to report a security issue via email, please email [security@ubuntu.com](mailto:security@ubuntu.com) with a description of the issue, the steps you took to create the issue, affected versions, and, if known, mitigations for the issue.

The [Ubuntu Security disclosure and embargo policy](https://ubuntu.com/security/disclosure-policy) contains more information about what you can expect when you contact us and what we expect from you.

## Supported Versions

This repository contains documentation for Charmed Airflow. It follows the same support lifecycle as the underlying Charmed Airflow product. The product currently ships interim releases; no LTS commitment is made at this time.

| Docs Version | Charmed Airflow Track | Ubuntu Base              | Status          | End of Standard Support                          | End of Life                                      |
| ------------ | --------------------- | ------------------------ | --------------- | ------------------------------------------------ | ------------------------------------------------ |
| 3.1          | 3.1/edge              | Ubuntu 24.04 LTS (Noble) | **Pre-release** | To be announced (TODO: set before stable release) | To be announced (TODO: set before stable release) |

Documentation for older tracks receives no further updates. Users are encouraged to refer to documentation for a supported track.

Planned dates are also published on the [Security lifecycle](docs/reference/security/lifecycle.rst) page of the documentation and in the Charmhub release notes when a track is promoted to `stable`.

## Known Vulnerabilities

Known vulnerabilities affecting Charmed Airflow are published in:

- GitHub Security Advisories for each repository:
  [airflow-core-operators](https://github.com/canonical/airflow-core-operators/security/advisories),
  [airflow-coordinator-k8s-operator](https://github.com/canonical/airflow-coordinator-k8s-operator/security/advisories),
  [airflow-kubernetes-executor-k8s-operator](https://github.com/canonical/airflow-kubernetes-executor-k8s-operator/security/advisories),
  [airflow-provider-configurator-k8s-operator](https://github.com/canonical/airflow-provider-configurator-k8s-operator/security/advisories),
  [airflow-rocks](https://github.com/canonical/airflow-rocks/security/advisories), and
  [charmed-airflow-documentation](https://github.com/canonical/charmed-airflow-documentation/security/advisories).
- [Ubuntu Security Notices](https://ubuntu.com/security/notices) and the [Ubuntu CVE tracker](https://ubuntu.com/security/cves) for Ubuntu packages in the rocks.
- [Apache Airflow security advisories](https://github.com/apache/airflow/security/advisories) for the upstream application.
- Charmhub release notes for each charm revision.

## Security Updates

Security fixes are released on Charmhub as new charm revisions and new revisions of the charms' OCI image (rock) resources. Juju never refreshes charms automatically, so operators must apply updates with `juju refresh` (or Terraform), which applies both. See [Apply security updates](docs/how-to/security/apply-security-updates.rst) for how to apply, schedule, postpone, and verify updates.

## End of Support

After a track reaches End of Life, no further security updates are published for its charms, rocks, or the packages they contain. Continued use after End of Life exposes deployments to known, unpatched vulnerabilities. Upgrade to a supported track or decommission the deployment following [Decommission Charmed Airflow securely](docs/how-to/security/decommission.rst).

## Security Documentation

- [Security overview](docs/explanation/security.rst): architecture, trust boundaries, and security by design.
- [Cryptography](docs/reference/security/cryptography.rst)
- [Logging and monitoring](docs/reference/security/logging.rst)
- [Configure and operate securely](docs/how-to/security/harden-deployment.rst)
- [Enable encryption](docs/how-to/security/enable-encryption.rst)

## Product Lifetime and Support Phases

| Phase                    | Description                                                                  |
| ------------------------ | ---------------------------------------------------------------------------- |
| **Standard Support**     | Active documentation updates, including new features and security guidance.  |
| **Security Maintenance** | Security-related documentation updates only.                                 |
| **End of Life (EOL)**    | No further updates. Users must refer to documentation for a supported track. |

Support periods are defined in the Workflows team support policy. The current `3.1/edge` track is in **Pre-release** and will transition to Standard Support upon stable promotion, followed by Security Maintenance prior to its End of Standard Support date.
