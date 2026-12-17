.. _how-to-harden-deployment:

Configure and operate Charmed Airflow securely
==============================================

Charmed Airflow is deployed with secure defaults, which you can opt out of
where needed. The steps below harden a deployment further during installation
and maintenance. The reasoning behind these controls, and the risks that are
inherent to Airflow features, are in :doc:`/explanation/security`.

Prerequisites
-------------

* Juju ``admin`` access to the model that hosts, or will host, Charmed Airflow.
* ``kubectl`` access to the Kubernetes cluster, for the network policy and
  namespace steps.
* A Charmed Airflow deployment, or the deployment plan for one. See the
  :doc:`tutorial </tutorial>` or :doc:`/how-to/deploy-with-terraform`.

.. _hardening-secure-defaults:

Security by default
-------------------

A new deployment has the following settings without any operator action.

.. list-table::
   :header-rows: 1
   :widths: 30 40 30

   * - Default
     - Security effect
     - How to opt out
   * - The API server has no external endpoint.
     - The UI and REST API are reachable only from inside the cluster.
     - Add the ``ingress`` integration with ``traefik-k8s``.
   * - Airflow cannot start without a Fernet key.
     - Connection passwords, connection extras, and variables are always
       encrypted in the metadata database. Other metadata and data at rest are
       not; see :doc:`enable-encryption`.
     - Not possible.
   * - API secret key and JWT secret are generated per deployment (256-bit
       random values) and stored in a Juju secret.
     - No shared or well-known signing keys.
     - Not possible.
   * - Example DAGs are not loaded (``core.load_examples = False``).
     - No unreviewed code runs in the deployment.
     - Not possible; ``core`` is a reserved section.
   * - The Swagger UI is disabled (``api.enable_swagger_ui = False``).
     - Smaller unauthenticated attack surface.
     - Not possible; ``api`` is a reserved section.
   * - DAG import error tracebacks are hidden in the UI
       (``core.dagbag_import_error_tracebacks = False``).
     - Source code and paths are not disclosed to UI users.
     - Not possible.
   * - User self-registration is disabled (``enable_user_registration=false``).
     - Only identity provider users mapped to a role can access Airflow.
     - ``juju config airflow-coordinator-k8s enable_user_registration=true``.
   * - The default role for OAuth users is ``Public``
       (``idp_default_role=Public``). It is given to self-registered users and,
       because roles are synchronized at login, added to every OAuth user.
     - ``Public`` grants no access to DAGs.
     - ``juju config airflow-coordinator-k8s idp_default_role=<Op|User|Viewer>``.
       ``Op`` and ``User`` give significant access to everyone who can sign in;
       grant ``Admin`` only through ``idp_groups_for_admin``.
   * - No identity provider groups are mapped to Airflow roles
       (``idp_groups_for_*`` are empty).
     - OIDC users have no privileges until an operator grants them.
     - Set the ``idp_groups_for_*`` options.
   * - Reserved Airflow sections cannot be set through provider configuration.
     - Provider configuration cannot change the executor, authentication,
       database, or API settings.
     - Not possible.
   * - Secrets are masked in task logs and the UI
       (``core.hide_sensitive_var_conn_fields = True``).
     - Credentials do not leak into logs.
     - Not possible.
   * - The API server, scheduler, DAG processor, and triggerer services run as
       the non-root ``ubuntu`` user.
     - A compromised Airflow service has no root privileges in its container.
     - Not possible.
   * - Optional integrations (S3, Git, OAuth, OTLP, executor, provider
       configuration) are inactive.
     - Nothing connects to external systems until an operator adds it.
     - Add the integration.

.. important::

   Without the ``oauth`` integration, Airflow uses its built-in simple
   authentication manager, which is meant for development and prints the
   generated user passwords to the API server log. Integrate with the
   Canonical Identity Platform before giving anyone access to the deployment.
   See :doc:`/how-to/integrate/hydra`.

.. warning::

   Task containers in worker Pods launched by the Kubernetes executor have no
   user set and run as ``root`` in the Airflow rock. Some Airflow features,
   such as running arbitrary DAG code, carry risks that no default can remove.
   Review :ref:`security-inherent-risks` and apply
   :ref:`hardening-isolate-tasks` before running untrusted or shared workloads.

.. _hardening-installation:

Harden the installation
-----------------------

Apply the following steps when you deploy Charmed Airflow. Each step states its
security impact.

1. Use a dedicated Juju model and restrict access
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** limits who can read secrets, change configuration, or run commands
in Airflow containers.

.. code-block:: bash

   juju add-model airflow
   juju grant <operator> admin airflow
   juju grant <auditor> read airflow

Replace ``<operator>`` and ``<auditor>`` with existing Juju usernames: the
person who deploys and maintains Airflow, and a person who only needs to view
the deployment. Create users with ``juju add-user <name>`` if they do not exist
yet. The user who creates the model already has full access to it.

Give ``admin`` access only to people who operate Airflow. Users with ``read``
access cannot read secret content or run ``juju ssh``.

2. Pin charm channels and revisions
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** prevents untested revisions from being deployed and makes the
deployed software auditable.

.. code-block:: bash

   juju deploy airflow-coordinator-k8s --channel 3.1/stable --revision <rev>

With Terraform, set ``channel`` and ``revision`` in the module. Use only the
``stable`` risk level in production.

Keep the supported topology when you scale: the API server, scheduler, and
triggerer can run several units, but run exactly one unit of
``airflow-dag-processor-k8s`` and of ``airflow-kubernetes-executor-k8s``. The
charms do not block extra units, so check unit counts in ``juju status`` and in
your Terraform ``units`` values.

.. _hardening-trust:

3. Grant Juju trust only where required
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** limits the Kubernetes API permissions given to charms and their
workloads.

.. list-table::
   :header-rows: 1
   :widths: 35 30 35

   * - Application
     - Trust
     - Reason
   * - ``airflow-kubernetes-executor-k8s``
     - ``--trust``
     - Creates the ConfigMap, Secret, and RBAC objects used by worker Pods.
   * - ``airflow-scheduler-k8s``
     - ``juju trust --scope=cluster``, only with the Kubernetes executor
     - The Airflow scheduler process creates, watches, and deletes worker Pods
       through the Kubernetes API.
   * - ``postgresql-k8s``, ``pgbouncer-k8s``, ``traefik-k8s``
     - ``--trust``
     - Required by those charms; see their documentation.
   * - Coordinator, API server, DAG processor, triggerer, Provider Configurator
     - None
     - These charms do not call the Kubernetes API.

The scheduler holds the broadest privilege in the deployment. Reduce the risk
it carries:

* Do not grant scheduler trust unless the Kubernetes executor is integrated.
  The Terraform module in the Charmed Airflow solution sets it only when
  ``executor = "kubernetes"``.
* Restrict Juju ``admin`` access to the model, because ``juju ssh`` into the
  scheduler container gives access to its Kubernetes credentials.
* Run worker Pods in a dedicated namespace (see
  :ref:`hardening-isolate-tasks`) and audit the scheduler's API calls with the
  Kubernetes audit log.

To remove trust from an application, for example after removing the Kubernetes
executor:

.. code-block:: bash

   juju trust airflow-scheduler-k8s --remove

4. Protect the Fernet key
~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** the Fernet key decrypts every stored connection and variable.

* Generate a new key per deployment; never reuse keys across environments.
* Grant the secret only to ``airflow-coordinator-k8s``.
* Keep an offline copy in your organization's secret management system so you
  can restore database backups.
* Rotate the key periodically. See :ref:`how-to-rotate-fernet-key`.

5. Enable authentication and least-privilege roles
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** only authenticated users can access Airflow, with the minimum role
they need.

.. code-block:: bash

   juju integrate hydra:oauth airflow-coordinator-k8s:oauth
   juju config airflow-coordinator-k8s \
     idp_groups_for_admin="airflow-admins" \
     idp_groups_for_viewer="airflow-viewers"

Map as few groups as possible to ``Admin`` and ``Op``. Keep
``enable_user_registration=false`` unless self-service access is required, and
keep ``idp_default_role=Public`` unless every user who can sign in should have
more access.
Roles are synchronized from the identity provider at every login, so removing a
user from a group revokes the role at their next login.

6. Enable TLS
~~~~~~~~~~~~~

**Impact:** protects credentials and session tokens on the network.

Follow :doc:`enable-encryption` to enable TLS at the ingress, on PostgreSQL, and
for S3, Git, OIDC, and OTLP connections.

.. _hardening-network-policies:

7. Restrict network access
~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** prevents other workloads in the cluster from reaching the API
server and database directly.

Juju labels each Pod with ``app.kubernetes.io/name: <application-name>``.

Besides user traffic from Traefik, the API server serves the Airflow Execution
API, which the scheduler, DAG processor, triggerer, and worker Pods call at
the ``api.base_url`` the coordinator configures. When the API server has an
``ingress`` integration, that URL is the Traefik URL; without one, these
components connect to the API server directly. The following policy allows
both paths: Traefik, the Airflow core Pods, and worker Pods in the executor
namespace (``airflow-workers`` in this example) can reach the API server port;
everything else is denied.

.. code-block:: yaml

   apiVersion: networking.k8s.io/v1
   kind: NetworkPolicy
   metadata:
     name: airflow-api-server-ingress
     namespace: airflow
   spec:
     podSelector:
       matchLabels:
         app.kubernetes.io/name: airflow-api-server-k8s
     policyTypes: [Ingress]
     ingress:
       - from:
           - podSelector:
               matchExpressions:
                 - key: app.kubernetes.io/name
                   operator: In
                   values:
                     - traefik-k8s
                     - airflow-scheduler-k8s
                     - airflow-dag-processor-k8s
                     - airflow-triggerer-k8s
                     - airflow-coordinator-k8s
           - namespaceSelector:
               matchLabels:
                 kubernetes.io/metadata.name: airflow-workers
         ports:
           - port: 8080
             protocol: TCP

Adjust the application names if you deployed the charms under other names. If
the worker Pods run in the model namespace, replace the ``namespaceSelector``
entry with a ``podSelector`` that matches the ``kubernetes_executor: "True"``
label that Airflow sets on worker Pods.

Network policies require a CNI that enforces them. Test policies in a staging
environment and confirm that a DAG run completes: the Juju charm containers
must keep access to the Juju controller, and Airflow components must keep
access to PostgreSQL, the API server, and each other.

.. _hardening-isolate-tasks:

8. Isolate task execution
~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** limits what a malicious or faulty task can reach.

* Set the executor ``namespace`` option to a dedicated namespace that runs no
  other workloads.
* Enforce Pod Security Admission on that namespace. The ``baseline`` level
  blocks privileged containers and host access:

  .. code-block:: bash

     kubectl label namespace airflow-workers \
       pod-security.kubernetes.io/enforce=baseline

* The task container in worker Pods runs as ``root`` because neither the pod
  template nor the Airflow rock sets a user. To run tasks as a non-root user,
  use a ``base_image`` that sets a non-root default user, and verify that your
  tasks still work. The ``restricted`` Pod Security level rejects worker Pods
  that do not explicitly set ``runAsNonRoot``, so test it in staging before
  enforcing it.

* Apply a ``ResourceQuota`` and default-deny ``NetworkPolicy`` to the namespace,
  then allow only the egress your tasks need.
* Set ``base_image`` to a trusted image referenced by digest.

9. Secure DAG and provider configuration sources
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** DAG code runs in the DAG processor, the triggerer, and the worker
Pods, all of which hold the database credentials, the Fernet key, and the
signing keys. Write access to DAGs is effectively administrator access to
Airflow. Provider configuration connects Airflow to external systems.

* Treat DAG authors as administrators: limit write access to DAG repositories
  and buckets to the people who would also be trusted with Juju ``admin``.
* Enable branch protection, mandatory review, and signed commits on DAG and
  provider configuration repositories.
* Give ``git-integrator`` read-only credentials (for example a read-only deploy
  key) and ``s3-integrator`` an access key limited to reading the DAG bucket.
* Keep all sensitive provider values in the Provider Configurator Juju secret,
  never in Git.
* Alert on ``input_validation_discrete_fail`` events. See
  :doc:`/reference/security/logging`.

10. Forward logs and enable monitoring
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Impact:** detects attacks and misconfiguration, and preserves evidence.

Integrate with Canonical Observability Stack (COS) as described in :doc:`/how-to/integrate/cos`: send Airflow
logs, metrics, and traces over ``send-otlp``, and forward charm logs and
security events to Loki over the ``logging`` relations of the coordinator and
the Provider Configurator. Keep the Juju audit log on durable storage. See
:ref:`logging-cos` and :ref:`logging-audit-trails`.

.. _hardening-responsibilities:

Controls you must implement
---------------------------

Charmed Airflow cannot enforce the following controls itself. They are the
responsibility of the operator:

* Secure the Kubernetes cluster, its nodes, and the control plane, including
  physical and cloud-account access.
* Control access to the Juju controller and the Airflow model with
  ``juju grant``, and protect Juju credentials.
* Generate, protect, back up, and rotate the Fernet key.
* Deploy a TLS certificate provider and manage the certificate lifecycle
  (issuance, renewal, and revocation).
* Integrate with an identity provider, enforce strong authentication and
  multi-factor authentication there, and map groups to Airflow roles.
* Configure network policies and external firewalls, and use a CNI that
  enforces them.
* Restrict write access to DAG and provider configuration repositories and
  buckets, and review DAG code, because DAG authors have administrator-level
  access.
* Apply charm, rock, Juju, Kubernetes, and node operating system updates; Juju
  never refreshes charms automatically.
* Forward logs to durable storage, configure alerts, and set retention periods.
* Encrypt Kubernetes Secrets, volumes, and backups at rest.
* Revoke credentials and delete data on third-party systems when you
  decommission the deployment.

.. _hardening-maintenance:

Maintain a secure deployment
----------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 20 45

   * - Task
     - Frequency
     - Instructions
   * - Apply charm and rock updates
     - At least monthly, and immediately for critical advisories.
     - :doc:`apply-security-updates`
   * - Review Airflow role mappings and Juju model access
     - Quarterly.
     - ``juju show-model airflow``; ``juju config airflow-coordinator-k8s``
   * - Review security events and the Airflow audit log
     - Continuously, through alerts.
     - :doc:`/reference/security/logging`
   * - Rotate the Fernet key and external credentials (S3, Git, provider
       secrets)
     - According to your credential policy.
     - :ref:`how-to-rotate-fernet-key`; ``juju update-secret``
   * - Purge old metadata and audit records
     - According to your retention policy.
     - ``airflow db clean --clean-before-timestamp <date>``
   * - Check the support status of your track
     - Every release.
     - :doc:`/reference/security/lifecycle`

To remove a hardening setting, reverse the corresponding command, for example
``juju remove-relation`` for an integration, ``juju config <app> --reset <option>``
for a charm option, or ``kubectl delete networkpolicy <name>`` for a network
policy. Reverting a setting restores the security risk it addressed.

.. _hardening-benchmarks:

Hardening benchmarks
--------------------

* **CIS Kubernetes Benchmark.** Charmed Airflow does not change cluster-level
  settings. Harden the underlying cluster following your distribution's
  guidance, for example the Canonical Kubernetes CIS hardening guide.
* **CIS Ubuntu Benchmark.** Not applicable to the Airflow rock, which is a
  container image rather than a full Ubuntu system (it has no init system, SSH
  server, or kernel of its own). Apply the benchmark to the cluster nodes.
* **FIPS 140-3.** Not supported. See :doc:`/reference/security/cryptography`.

Charmed Airflow does not map its own settings to a published benchmark. To
audit the platform it runs on, use the standard tools for each layer:

* `kube-bench <https://github.com/aquasecurity/kube-bench>`_ to check the
  cluster against the CIS Kubernetes Benchmark.
* The `Ubuntu Security Guide <https://documentation.ubuntu.com/security/compliance/usg/>`_
  (USG) or `OpenSCAP <https://www.open-scap.org/>`_ to audit the cluster nodes
  against CIS or DISA STIG profiles.
* A container vulnerability scanner for the rocks, which list their Ubuntu
  packages in ``/usr/share/rocks/dpkg.query``.
