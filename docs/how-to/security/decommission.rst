.. _how-to-decommission:

Decommission Charmed Airflow securely
=====================================

Decommissioning Charmed Airflow securely means exporting the data you need,
removing the product from its environment, and disposing of the configuration,
logs, and credentials it used.

.. warning::

   Decommissioning permanently deletes the metadata database, including DAG run
   history, connections, variables, and the Airflow audit log. Export anything
   you need to keep first.

Prerequisites
-------------

* Juju ``admin`` access to the Airflow model and ``kubectl`` access to the
  cluster.
* The PostgreSQL ``pg_dump`` client, or S3 backup storage configured on
  ``postgresql-k8s``, to export the metadata database.
* Access to the external systems Airflow used (S3, Git hosting, identity
  provider, certificate authority), to revoke credentials.

Plan the decommissioning
------------------------

Before you start, list:

* the Juju model (and controller) that hosts Charmed Airflow,
* the Kubernetes namespace used by the Kubernetes executor for worker Pods, if
  it is different from the model namespace,
* all Juju secrets you created (Fernet key, provider configuration secret),
* external systems Airflow had credentials for: S3 buckets, Git repositories,
  the Identity Platform, and every system referenced by an Airflow connection,
* where backups, remote task logs, and forwarded logs are stored,
* parts of the deployment operated by third parties (see
  :ref:`decommission-third-parties`).

Export user data
----------------

DAGs
~~~~

DAGs are read from Git repositories or S3 buckets, which remain the source of
truth and are not modified by Charmed Airflow. No export is needed. If DAGs are
baked into a custom worker image, keep a copy of that image or its source.

Metadata database
~~~~~~~~~~~~~~~~~

Create a full backup with the PostgreSQL charm, after configuring its S3
backup storage as described in the `PostgreSQL`_ charm documentation:

.. code-block:: bash

   juju run postgresql-k8s/leader create-backup

Alternatively, create a logical dump of the Airflow database. Its name is
``<coordinator-application>_<model-uuid>`` with dashes replaced by underscores:

.. code-block:: bash

   kubectl -n <model> port-forward pod/postgresql-k8s-0 5432:5432 &
   pg_dump -h 127.0.0.1 -U <admin-user> -Fc -f airflow-metadata.dump <database>

Connection passwords and variables in the dump stay encrypted with the Fernet
key. Keep the Fernet key with the dump, in a separate protected location, if you
need to restore it.

Connections, variables, and pools
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

To export them in Airflow's portable format:

.. code-block:: bash

   juju ssh --container airflow-scheduler airflow-scheduler-k8s/0 bash -c '
     export AIRFLOW_HOME=/opt/airflow
     airflow connections export /tmp/connections.json
     airflow variables export /tmp/variables.json
     airflow pools export /tmp/pools.json'
   juju scp --container airflow-scheduler airflow-scheduler-k8s/0:/tmp/connections.json .
   juju scp --container airflow-scheduler airflow-scheduler-k8s/0:/tmp/variables.json .
   juju scp --container airflow-scheduler airflow-scheduler-k8s/0:/tmp/pools.json .

.. caution::

   ``connections.json`` and ``variables.json`` contain **decrypted** credentials.
   Store them encrypted, restrict access, and delete them securely when no
   longer needed. Remove the files from the container afterwards, or let them be
   deleted with the Pod.

Audit records and logs
~~~~~~~~~~~~~~~~~~~~~~

Export the Airflow audit log (``log`` table) as part of the database export,
or through ``GET /api/v2/eventLogs``. Export charm security events and the Juju
audit log if your retention policy requires it:

.. code-block:: bash

   juju debug-log -m <model> --replay --no-tail > airflow-juju-debug.log

Remove Charmed Airflow
----------------------

1. Remove integrations with shared services
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Remove the integrations with services that outlive the deployment, so that they
withdraw the credentials and resources they created for Airflow:

.. code-block:: bash

   juju remove-relation airflow-coordinator-k8s:oauth hydra
   juju remove-relation airflow-coordinator-k8s:send-otlp <otlp-app>
   juju remove-relation airflow-coordinator-k8s:logging <collector-app>
   juju remove-relation airflow-provider-configurator-k8s:logging <collector-app>
   juju remove-relation airflow-coordinator-k8s:grafana-dashboards <grafana-app>
   juju remove-relation airflow-kubernetes-executor-k8s:airflow-config airflow-coordinator-k8s

When the executor charm loses its coordinator relation, it deletes the
ConfigMap, Secret, and any Role and RoleBinding it created in the executor
namespace.

2. Remove the Airflow model
~~~~~~~~~~~~~~~~~~~~~~~~~~~

If the model contains only Charmed Airflow, destroy it with its storage:

.. code-block:: bash

   juju destroy-model <model> --destroy-storage

Otherwise, remove each application with its storage:

.. code-block:: bash

   for app in airflow-api-server-k8s airflow-scheduler-k8s airflow-dag-processor-k8s \
              airflow-triggerer-k8s airflow-kubernetes-executor-k8s \
              airflow-provider-configurator airflow-coordinator-k8s \
              postgresql-k8s; do
     juju remove-application "$app" --destroy-storage
   done

3. Remove Juju secrets
~~~~~~~~~~~~~~~~~~~~~~

User secrets belong to the model and are deleted with it. If you removed only
the applications, delete them explicitly:

.. code-block:: bash

   juju remove-secret fernet-key-secret
   juju remove-secret airflow-provider-secret

If you use an external secret backend such as Vault, confirm that the secrets
were removed from it.

4. Clean up the executor namespace
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Worker Pods that were running at removal time are not owned by Juju. Delete
them, and the namespace if it was dedicated to Airflow:

.. code-block:: bash

   kubectl -n <executor-namespace> delete pods -l kubernetes_executor=True
   kubectl -n <executor-namespace> get configmap,secret,role,rolebinding
   kubectl delete namespace <executor-namespace>

5. Delete retained volumes
~~~~~~~~~~~~~~~~~~~~~~~~~~

If your ``StorageClass`` uses the ``Retain`` reclaim policy, the PostgreSQL and
Provider Configurator volumes survive removal. Find and delete them:

.. code-block:: bash

   kubectl get pv | grep <model>
   kubectl delete pv <volume-name>

Then delete the underlying disks in your storage system according to its
secure deletion procedure.

6. Revoke and destroy cybersecurity assets
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Asset
     - Action
   * - Fernet key
     - Delete every copy once all database backups and dumps that depend on it
       have been deleted. Destroying the key makes any remaining copy of the
       encrypted connections and variables unreadable.
   * - API secret key and JWT secret
     - Deleted with the coordinator's Juju application secret. No action needed.
   * - TLS certificates
     - Remove the integration with the certificate provider. Revoke certificates
       issued by a public or corporate CA (for example through ACME for
       ``lego``) and delete their private keys.
   * - OAuth client
     - Removing the ``oauth`` integration withdraws the client from Hydra.
       Verify in the Identity Platform that the client no longer exists, and
       remove the Airflow group mappings from your identity provider if they
       are no longer used.
   * - S3 and Git credentials
     - Revoke the access keys, tokens, or deploy keys configured on
       ``s3-integrator`` and ``git-integrator``, then remove those charms.
   * - Credentials in Airflow connections and provider configuration
     - Rotate or revoke every credential that was stored in Airflow, on the
       system it belongs to. Assume they may have been exposed to DAG code.
   * - PostgreSQL credentials
     - Deleted with the PostgreSQL application. If you use a shared database,
       drop the Airflow database and its user.

7. Remove environment references and remaining data
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

* Delete DNS records, load balancer and Traefik routes, and firewall rules that
  pointed to Airflow.
* Delete database backups, remote task logs, and forwarded logs once their
  retention period has ended.
* Delete Terraform state for the deployment; it contains secret IDs and
  configuration. Remove CI/CD pipelines and credentials used to deploy Airflow.
* Delete exported files and Fernet key copies from workstations when no
  longer needed.

.. _decommission-automatic-deletion:

What is deleted automatically
-----------------------------

.. list-table::
   :header-rows: 1
   :widths: 35 30 35

   * - Data
     - Deleted when
     - Not deleted automatically
   * - Airflow containers, rendered ``airflow.cfg`` and ``webserver_config.py``,
       CA bundles, Pebble logs, local task logs
     - The application's Pods are removed.
     - —
   * - Coordinator signing-key secret and inter-charm secrets
     - The owning application is removed.
     - —
   * - User secrets (Fernet key, provider secret)
     - The model is destroyed.
     - Copies kept outside Juju.
   * - Executor ConfigMap, Secret, Role, RoleBinding
     - The coordinator relation is removed.
     - Worker Pods still running; the executor namespace.
   * - PostgreSQL data and Provider Configurator Git checkout
     - The application is removed with ``--destroy-storage``, or the model is
       destroyed with ``--destroy-storage``.
     - Volumes with a ``Retain`` reclaim policy; backups in S3.
   * - Charm logs
     - Rotated out of the Juju log store as it fills.
     - Logs forwarded to COS or a SIEM.
   * - Juju audit log entries
     - Rotated according to the controller audit log settings.
     - —
   * - DAG repositories and buckets, external credentials, TLS certificates
       issued by external CAs
     - Never.
     - All of them.

.. _decommission-third-parties:

Parts operated by third parties
-------------------------------

If a third party operates part of your deployment, deletion requires action on
their side:

* **Managed Kubernetes or storage provider:** request deletion of volumes,
  snapshots, and node disks according to the provider's data deletion process.
* **Object storage provider (S3):** delete DAG buckets, database backups, and
  remote logs, and confirm deletion of versioned objects and replicas.
* **Git hosting provider:** archive or delete DAG and provider configuration
  repositories, and revoke deploy keys and tokens.
* **Identity provider:** remove the OAuth client and Airflow-specific groups.
* **Observability or SIEM service:** apply their retention and deletion process
  to Airflow logs, metrics, and traces.

Keep a record of each request and its confirmation for audit purposes.

End of support
--------------

When the Charmed Airflow track you use reaches End of Life, it no longer
receives security updates. Either upgrade to a supported track or decommission
the deployment using this guide. See :doc:`/reference/security/lifecycle`.
