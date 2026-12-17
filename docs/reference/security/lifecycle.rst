.. _reference-security-lifecycle:

Security lifecycle
==================

Each Charmed Airflow track has a support lifecycle that determines which
security updates it receives, how those updates are delivered, and where
vulnerabilities are published and reported. Instructions for applying updates
are in :doc:`/how-to/security/apply-security-updates`.

.. _lifecycle-support-phases:

Support phases
--------------

Each Charmed Airflow track (for example ``3.1``) follows the corresponding Apache
Airflow minor release and moves through these phases:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Phase
     - What you receive
   * - Pre-release
     - Track available on the ``edge`` or ``beta`` risk levels only. Not intended
       for production. Fixes are delivered on a best-effort basis.
   * - Standard Support
     - New charm and rock revisions with bug fixes, security patches, and
       features on the ``stable`` risk level.
   * - Security Maintenance
     - Security patches only (charms, rock, and Ubuntu packages in the rock). No
       new features or non-critical bug fixes.
   * - End of Life (EOL)
     - No further revisions of any kind. The track remains downloadable from
       Charmhub but receives no security maintenance.

.. _lifecycle-dates:

Planned dates
-------------

.. list-table::
   :header-rows: 1
   :widths: 12 18 22 16 16 16

   * - Track
     - Apache Airflow
     - Ubuntu base
     - Current phase
     - End of Standard Support
     - End of Life
   * - ``3.1``
     - 3.1.x
     - Ubuntu 24.04 LTS (Noble)
     - Pre-release
     - |eos-3-1|
     - |eol-3-1|

.. |eos-3-1| replace:: To be announced (TODO: set before stable release)
.. |eol-3-1| replace:: To be announced (TODO: set before stable release)

Dates are announced on this page, in the ``SECURITY.md`` file of each Charmed
Airflow repository, and in the release notes on Charmhub when a track is
promoted to ``stable``.

.. _lifecycle-eos-notification:

End-of-support notification
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Canonical communicates upcoming End of Standard Support and End of Life
milestones through:

* this page and the ``SECURITY.md`` file in each repository,
* release notes and the track description on Charmhub,
* the `Charmhub Discourse forum <https://discourse.charmhub.io>`_.

.. warning::

   After a track reaches End of Life, no security updates are published for its
   charms, its rock, or the Ubuntu packages and Python libraries inside the
   rock. Newly discovered vulnerabilities, including critical ones, will remain
   unfixed. Continuing to run an EOL track exposes your deployment and the data
   and credentials it holds to known, unpatched vulnerabilities. Upgrade to a
   supported track before the End of Life date, or decommission the deployment
   as described in :doc:`/how-to/security/decommission`.

.. _lifecycle-update-delivery:

How security updates are delivered
----------------------------------

Charmed Airflow consists of charms and the OCI images (rocks) they run. On
Charmhub, each rock is an ``oci-image`` resource of the charm, published as a
resource revision and released to a channel together with a charm revision.
Security fixes reach a deployment through the following channels:

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Artifact
     - How fixes are delivered
     - Applied automatically?
   * - Charms (coordinator, API server, scheduler, DAG processor, triggerer,
       executor, Provider Configurator)
     - New charm revisions released to the track's channels on Charmhub.
     - No. Juju never refreshes a charm without an operator action.
   * - Airflow rock (``ubuntu/airflow``)
     - Rebuilt to pick up Apache Airflow patch releases, Python dependency fixes,
       and Ubuntu security updates, then released as a new resource revision
       on the charm's channel.
     - No. ``juju refresh`` applies the charm and resource revisions released
       on the channel.
   * - ``git-sync`` rock (Provider Configurator)
     - Same as the Airflow rock.
     - No. Applied by ``juju refresh``.
   * - Dependent charms (``postgresql-k8s``, ``traefik-k8s``, ``hydra``,
       integrators)
     - Published by their own teams on Charmhub.
     - No. Refresh them separately.
   * - Kubernetes and the Juju controller
     - Through your Kubernetes distribution and Juju release channels.
     - Depends on your platform.

Because no update is applied automatically, keeping a deployment patched is
the operator's responsibility; the procedure is in
:doc:`/how-to/security/apply-security-updates`.

.. _lifecycle-known-vulnerabilities:

Known vulnerabilities
---------------------

Known vulnerabilities affecting Charmed Airflow are published in the following
places:

* **GitHub Security Advisories** published for each repository:

  * `airflow-core-operators advisories <https://github.com/canonical/airflow-core-operators/security/advisories>`_
  * `airflow-coordinator-k8s-operator advisories <https://github.com/canonical/airflow-coordinator-k8s-operator/security/advisories>`_
  * `airflow-kubernetes-executor-k8s-operator advisories <https://github.com/canonical/airflow-kubernetes-executor-k8s-operator/security/advisories>`_
  * `airflow-provider-configurator-k8s-operator advisories <https://github.com/canonical/airflow-provider-configurator-k8s-operator/security/advisories>`_
  * `airflow-rocks advisories <https://github.com/canonical/airflow-rocks/security/advisories>`_

* **Ubuntu Security Notices and CVE tracker** for Ubuntu packages in the rocks:
  `Ubuntu Security Notices <https://ubuntu.com/security/notices>`_ and
  `Ubuntu CVE reports <https://ubuntu.com/security/cves>`_.
* **Apache Airflow security advisories** for the upstream application:
  `Apache Airflow security <https://airflow.apache.org/docs/apache-airflow/stable/security/index.html>`_
  and the `Apache Airflow GitHub advisories <https://github.com/apache/airflow/security/advisories>`_.
* **Release notes** on Charmhub for each charm revision, which list the
  security fixes it contains.

The Airflow rock contains a security manifest of its Ubuntu packages at
``/usr/share/rocks/dpkg.query``, which vulnerability scanners use to match the
image against these sources.

.. _lifecycle-reporting:

Reporting a vulnerability
-------------------------

Vulnerabilities are reported privately, not through public issues, using
either of these channels:

* a GitHub private security report on the affected repository, for example
  `airflow-core-operators
  <https://github.com/canonical/airflow-core-operators/security/advisories/new>`_;
* email to `security@ubuntu.com <mailto:security@ubuntu.com>`_.

A report includes a description, steps to reproduce, affected versions, and any
known mitigations. The `Ubuntu Security disclosure and embargo policy
<https://ubuntu.com/security/disclosure-policy>`_ describes the process that
follows a report. In summary:

* the Ubuntu Security Team aims to give an initial response within two business
  days;
* the team can assign CVE numbers for issues in Canonical software;
* embargoes are honored, but fixes can be released before an embargo ends if
  the issue is disclosed by others or exploited;
* CVE details are published within about one week after fixes or update
  notifications, and reporters are asked to hold exploits and proofs of concept
  for at least one week after fixes are published;
* CVEs and fixes are not issued for versions that are no longer supported.

Email reports can optionally be encrypted with the OpenPGP key published in the
policy.
