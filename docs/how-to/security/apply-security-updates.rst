.. _how-to-apply-security-updates:

Apply security updates
======================

Security fixes for Charmed Airflow are released on Charmhub as new charm
revisions and new revisions of the charms' OCI image resources (the Airflow and
``git-sync`` rocks). ``juju refresh`` applies both the charm and the resource
revisions released on the channel, which updates the Airflow, Python, and
Ubuntu packages in each container. Delivery is described in
:ref:`lifecycle-update-delivery`.

.. warning::

   Juju never refreshes charms automatically. Until you refresh, your
   deployment keeps running the vulnerable revision. Delaying security updates
   leaves known, publicly documented vulnerabilities exploitable in your
   deployment, and exposes the credentials and data that Airflow can access.
   Apply security updates as soon as your change process allows, and treat
   critical advisories as emergencies.

Prerequisites
-------------

* Juju ``admin`` access to the Airflow model.
* ``kubectl`` access to the cluster, to verify image digests.
* For Terraform-managed deployments, access to the Terraform configuration and
  state of the deployment.

Check for available updates
---------------------------

List the deployed channel and revision of each application:

.. code-block:: bash

   juju status --relations

Compare them with the revisions published on the channel:

.. code-block:: bash

   juju info airflow-coordinator-k8s

Subscribe to the sources in :ref:`lifecycle-known-vulnerabilities` to be notified
of new security fixes.

Apply updates manually
----------------------

Refresh the coordinator first, because it runs the database migrations and
distributes the configuration, then the other Airflow charms:

.. code-block:: bash

   juju refresh airflow-coordinator-k8s
   juju refresh airflow-api-server-k8s
   juju refresh airflow-scheduler-k8s
   juju refresh airflow-dag-processor-k8s
   juju refresh airflow-triggerer-k8s
   juju refresh airflow-kubernetes-executor-k8s
   juju refresh airflow-provider-configurator

Wait for every unit to return to ``active`` / ``idle`` in ``juju status`` before
refreshing the next application. To move to a specific revision instead of the
latest revision on the channel, add ``--revision <rev>``.

Refresh the dependent charms (``postgresql-k8s``, ``traefik-k8s``, the
integrators, and the Identity Platform) by following their own documentation.

With Terraform, update the ``revision`` (or ``channel``) of each application in
your module and run:

.. code-block:: bash

   terraform plan
   terraform apply

Schedule updates
----------------

Because Juju has no built-in update schedule, plan updates with your own tooling:

* Run the refresh commands, or ``terraform apply`` with updated revisions, from
  a CI/CD pipeline in a recurring maintenance window.
* Test new revisions in a staging model first, then promote the same revisions
  to production.
* Keep the ``revision`` pinned in production so that updates only happen when
  your pipeline changes it.

Postpone an update
------------------

To postpone an update, keep the application on its current revision: do not run
``juju refresh``, and keep the ``revision`` pinned in Terraform. If a new
revision causes a problem, return to the previous revision:

.. code-block:: bash

   juju refresh airflow-api-server-k8s --revision <previous-rev>

Rolling back re-introduces the vulnerabilities fixed by the newer revision.
Record the decision and the compensating controls (for example restricting
network access) and re-apply the update as soon as possible.

Verify that an update has been applied
--------------------------------------

#. Check that each application reports the new revision and that its units are
   ``active``:

   .. code-block:: bash

      juju status

#. Check that the Pod runs the new image digest:

   .. code-block:: bash

      kubectl -n <model> get pod airflow-api-server-k8s-0 \
        -o jsonpath='{range .status.containerStatuses[*]}{.name}{"\t"}{.imageID}{"\n"}{end}'

#. Check the Airflow version and the rock build information:

   .. code-block:: bash

      juju ssh --container airflow-api-server airflow-api-server-k8s/0 \
        cat /opt/airflow/rock-signature
      juju ssh --container airflow-api-server airflow-api-server-k8s/0 \
        bash -c 'AIRFLOW_HOME=/opt/airflow airflow version'

#. Check the version of a specific Ubuntu package fixed by a security notice in
   the rock's package manifest:

   .. code-block:: bash

      juju ssh --container airflow-api-server airflow-api-server-k8s/0 \
        grep libssl3 /usr/share/rocks/dpkg.query

#. Check that each service restarted with the new configuration: look for
   ``sys_startup`` events from each component in the security log. See
   :doc:`/reference/security/logging`.
