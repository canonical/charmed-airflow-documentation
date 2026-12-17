.. _how-to-enable-encryption:

Enable encryption in transit and at rest
========================================

Charmed Airflow can encrypt the data it sends over the network and the data it
stores on disk. The algorithms and packages involved are described in
:doc:`/reference/security/cryptography`.

Prerequisites
-------------

* A Charmed Airflow deployment. See the :doc:`tutorial </tutorial>`.
* A TLS certificate provider charm suited to your environment, for example
  ``self-signed-certificates`` for testing, or ``lego`` or
  ``manual-tls-certificates`` for production. See
  `Security with X.509 TLS certificates`_.

Encrypt data in transit
-----------------------

Airflow UI and REST API
~~~~~~~~~~~~~~~~~~~~~~~

The API server serves plain HTTP inside the cluster. Expose it only through
``traefik-k8s`` and terminate TLS there:

.. code-block:: bash

   juju deploy <tls-certificate-provider>
   juju integrate traefik-k8s <tls-certificate-provider>
   juju integrate traefik-k8s airflow-api-server-k8s:ingress

Verify that the endpoint presents the expected certificate:

.. code-block:: bash

   curl -sv https://<airflow-hostname>/ 2>&1 | grep -E "subject:|issuer:|SSL connection"

See :doc:`/how-to/integrate/traefik` for details. To keep traffic between
Traefik and the API server private, apply the network policies in
:ref:`hardening-network-policies`.

.. _how-to-enable-encryption-oidc:

Identity Platform (OIDC)
~~~~~~~~~~~~~~~~~~~~~~~~

The ``oauth`` integration with Hydra is formed on ``airflow-coordinator-k8s``,
which passes the generated OIDC configuration to the API server. At runtime,
the API server calls Hydra's token, userinfo, and JWKS endpoints over HTTPS. If
those endpoints use a certificate signed by a private CA, give the API server
that CA through the ``receive-ca-cert`` integration:

.. code-block:: bash

   juju integrate airflow-api-server-k8s:receive-ca-cert <ca-provider>

The API server combines the public root CAs with the received CAs into
``/opt/airflow/ca-bundle.pem`` and uses this bundle for outgoing HTTPS requests.

PostgreSQL metadata database
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Enable TLS on the database charm by integrating its client TLS endpoint with a
certificate provider. The endpoint name depends on the PostgreSQL charm track:

.. tabs::

   .. tab:: PostgreSQL 14

      .. code-block:: bash

         juju integrate postgresql-k8s:certificates <tls-certificate-provider>

   .. tab:: PostgreSQL 16

      .. code-block:: bash

         juju integrate postgresql-k8s:client-certificates <tls-certificate-provider>

See the `PostgreSQL`_ charm documentation for the full TLS options of each
track, including encryption between PostgreSQL units.

Airflow connects with the ``libpq`` default ``sslmode=prefer``. It uses TLS when
the server offers it, but it silently falls back to an unencrypted connection
when the server does not, and it never verifies the server certificate. The
connection string is managed by the coordinator, so ``sslmode`` cannot be
raised to ``require`` or ``verify-full``. To reduce the risk:

* always enable TLS on ``postgresql-k8s`` before Airflow connects;
* restrict network access to PostgreSQL to the Airflow Pods with network
  policies, so that no other workload can intercept or redirect the traffic;
* check regularly that the Airflow connections are actually encrypted, with the
  query below.

To verify that Airflow connections are encrypted, run this query in a
``psql`` session on the database as a privileged user:

.. code-block:: sql

   SELECT a.usename, a.application_name, s.ssl, s.version
   FROM pg_stat_ssl s JOIN pg_stat_activity a USING (pid)
   WHERE a.datname LIKE '%airflow%';

S3 DAG bundles
~~~~~~~~~~~~~~

Use an HTTPS endpoint on ``s3-integrator``. For a private CA, set its
``tls-ca-chain`` option; the CA chain is written to the Airflow workloads and
used to verify the S3 endpoint:

.. code-block:: bash

   juju config s3-integrator endpoint=https://<s3-endpoint> \
     tls-ca-chain="$(base64 -w0 ca-chain.pem)"

Git repositories
~~~~~~~~~~~~~~~~

Configure ``git-integrator`` with an ``https://`` or SSH repository URL. Do not
use ``http://`` or ``git://`` URLs, which are not encrypted. See
:doc:`/how-to/integrate/git-integrator`.

Observability
~~~~~~~~~~~~~

In the setup described in :doc:`/how-to/integrate/cos`, the Airflow charms send
metrics, traces, workload logs, and charm logs (including security events) to an
OpenTelemetry Collector in the same model over plain HTTP. Keep that traffic
inside the model:

* restrict which Pods can reach the collector with network policies;
* enable TLS on the cross-model connection between the collector and COS.

If you point ``send-otlp`` at an OTLP receiver that advertises an ``https``
endpoint, Airflow exports metrics and traces with TLS. See
:ref:`logging-cos`.

Encrypt data at rest
--------------------

Connections and variables
~~~~~~~~~~~~~~~~~~~~~~~~~

Airflow encrypts connection passwords, connection extras, and variables with
the Fernet key before writing them to PostgreSQL. The coordinator does not
start Airflow until a Fernet key is configured, so this encryption is always
active. See :ref:`configure-the-fernet-key`.

Fernet encryption covers only these fields. Everything else in the metadata
database (DAG runs, task instances, XComs, users, the audit log), and all other
data at rest, is stored in plain text by Airflow. Protect it with the storage
encryption described in the following sections.

.. _how-to-rotate-fernet-key:

Rotate the Fernet key
^^^^^^^^^^^^^^^^^^^^^

#. Generate a new key and add it **in front of** the current key in a new
   revision of the secret:

   .. code-block:: bash

      NEW_KEY=$(python3 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')
      OLD_KEY=<current-key>
      juju update-secret fernet-key-secret fernet-key="${NEW_KEY},${OLD_KEY}"

#. Wait for the core charms to restart (``sys_restart`` events), then re-encrypt
   the stored values with the new key:

   .. code-block:: bash

      juju ssh --container airflow-scheduler airflow-scheduler-k8s/0 \
        bash -c 'AIRFLOW_HOME=/opt/airflow airflow rotate-fernet-key'

#. Remove the old key:

   .. code-block:: bash

      juju update-secret fernet-key-secret fernet-key="${NEW_KEY}"

The coordinator emits a ``rotate_fernet_key`` security event for each new
revision. Store the new key securely outside the cluster; without it, encrypted
connections and variables cannot be recovered from a database backup.

Juju secrets
~~~~~~~~~~~~

Juju stores secrets in its secret backend. On Kubernetes models the default
backend is Kubernetes Secrets in the model namespace. For stronger protection,
use a HashiCorp Vault backend:

.. code-block:: bash

   juju add-secret-backend myvault vault --config vault.yaml
   juju model-config secret-backend=myvault

See `Juju user secret`_ for details.

Kubernetes Secrets and volumes
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Enable encryption at rest for Kubernetes Secrets in the cluster datastore.
  This protects Juju secrets on the default backend and the Secret created by the
  Kubernetes executor charm.
* Use an encrypted ``StorageClass`` for persistent volumes, in particular the
  PostgreSQL data volume and the Provider Configurator ``content-from-git``
  storage.

Database backups and logs
~~~~~~~~~~~~~~~~~~~~~~~~~

* Configure ``postgresql-k8s`` backups to an S3 bucket with server-side
  encryption enabled.
* Store forwarded logs and Airflow remote task logs in encrypted storage.
