---
title: "Logging and monitoring"
intent: "reference"
audience: "customers, users of airflow and juju"
targets:
  - "reference/security/logging.rst"
sources:
  - "docs/reference/security/logging.rst"
notes: "reader already knows about airflow, has used it and wants to understand deeper on security\nany distracting info, only focus on security event logging and whats relevant"
---
## Intent & scope

Give Airflow and Juju users a single page for looking up the security events Charmed
Airflow emits: their meaning, format, and where to find them. Cover only events the
charms actually emit. Events owned by Airflow or the Identity Platform get a one-line
pointer and no per-event detail. Structure follows the MAAS security-logging page
(https://github.com/canonical/maas/blob/master/docs/explanation/security-logging.md).

Facts are checked against the sibling charm repositories, which are outside this repository:

- airflow-coordinator-k8s-operator/src/security_events.py
- airflow-coordinator-k8s-operator/src/charm.py
- airflow-core-operators/charms/*/src/security_logging.py
- airflow-provider-configurator/src/security_logging.py
- airflow-provider-configurator/src/charm.py

## Outline / acceptance

1. What the events are and what they cover, plus the one-line boundary statement.
2. The shape of an event record and what each field tells the reader. No secrets are logged.
3. Which component emits which events.
4. Each event: when it appears, its format, and one realistic example.
5. The limits of what system events can tell the reader.
6. How to find the events in Juju logs.
7. What to watch for, and how to send events to a SIEM.

Acceptance:

- Every listed event and field matches the charm source.
- No Not Applicable events are described.
- The page builds with no warnings.
- Terms match the sibling pages, for example "Fernet".
