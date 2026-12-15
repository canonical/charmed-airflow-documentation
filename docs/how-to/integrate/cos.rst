.. _integrate-cos:

Integrate with COS
==================

`Canonical Observability Stack`_ (COS) provides metrics, logs, dashboards, and alerting for
Charmed Airflow via `OpenTelemetry Collector K8s`_.

The ``opentelemetry-collector-k8s`` charm is deployed in the **same Juju model** as Charmed
Airflow. The Airflow components stream OTLP metrics, traces, and Pebble logs over plain
in-cluster HTTP (port ``4318``) to the collector, which then forwards telemetry, alert rules,
and Grafana dashboards to your COS deployment (in-model or cross-model).

.. note::

   This integration assumes no TLS on the in-model OTLP HTTP endpoint between Charmed Airflow
   and ``opentelemetry-collector-k8s``. Cross-model traffic between ``opentelemetry-collector-k8s``
   and COS can still use TLS if configured in your COS model.

   Telemetry from user DAG task workloads is not included in this integration; only core
   Airflow components (API server, scheduler, DAG processor, and triggerer) are observed.

This guide covers:

* Deploying and integrating ``opentelemetry-collector-k8s`` with Charmed Airflow using the Juju CLI.
* Enabling COS integration with Terraform.
* Viewing dashboards, metrics, alert rules, logs, and traces in Grafana.

Prerequisites
-------------

* A running Charmed Airflow deployment. If you haven't deployed it yet, follow the
  :doc:`tutorial </tutorial>` or :doc:`Deploy with Terraform </how-to/deploy-with-terraform>` first.
* A Juju controller running Juju ``3.6.19`` or later (required by ``opentelemetry-collector-k8s``
  on ``ubuntu@26.04``).
* A deployed COS Lite (or COS) stack in a separate Juju model (for example, ``cos``) with
  cross-model offers exposed for:

  * ``prometheus-receive-remote-write``
  * ``loki-logging``
  * ``grafana-dashboards``
  * ``tempo-tracing`` (optional, if forwarding traces to Grafana Tempo)

Deploy and integrate with Juju CLI
----------------------------------

Switch to the Juju model where Charmed Airflow is deployed (for example, ``airflow``) and deploy
``opentelemetry-collector-k8s``:

.. code-block:: bash

   juju switch airflow
   juju deploy opentelemetry-collector-k8s otel-collector --channel=0.130/stable --trust

.. important::

   Use channel ``0.130/stable`` (or newer) for ``opentelemetry-collector-k8s``. Older tracks such
   as ``2/stable`` do not provide the ``receive-otlp`` relation required by
   ``airflow-coordinator-k8s``.

Integrate ``airflow-coordinator-k8s`` with the collector so it can distribute the OTLP endpoint,
forward charm logs (including structured security events), and publish alert rules and dashboards:

.. code-block:: bash

   juju integrate airflow-coordinator-k8s:send-otlp otel-collector:receive-otlp
   juju integrate airflow-coordinator-k8s:logging otel-collector:receive-loki-logs
   juju integrate airflow-coordinator-k8s:grafana-dashboards otel-collector:grafana-dashboards-consumer

If you also deploy ``airflow-provider-configurator-k8s``, integrate its ``logging`` endpoint with
the collector to forward its charm and security logs as well:

.. code-block:: bash

   juju integrate airflow-provider-configurator-k8s:logging otel-collector:receive-loki-logs

.. note::

   ``otel-collector`` remains in a ``blocked`` state until at least one outgoing backend
   (such as Prometheus, Loki, or Tempo) is integrated.

   ``airflow-coordinator-k8s`` forwards its Prometheus and Loki alert rules (including
   ``HighErrorLogRate``) over ``send-otlp`` rather than ``logging``; keep ``send-otlp``
   integrated if you need alert rules even when relating ``logging`` directly to ``loki-k8s``.

Consume the cross-model offers from your ``cos`` model and integrate them with
``otel-collector``:

.. code-block:: bash

   juju consume admin/cos.prometheus-receive-remote-write
   juju consume admin/cos.loki-logging
   juju consume admin/cos.grafana-dashboards

   juju integrate otel-collector:send-remote-write prometheus-receive-remote-write
   juju integrate otel-collector:send-loki-logs loki-logging
   juju integrate otel-collector:grafana-dashboards-provider grafana-dashboards

Wait for all units in ``juju status`` to settle to ``active/idle``.

Enable COS integration with Terraform
-------------------------------------

If you deploy with the `Charmed Airflow Solutions`_ Terraform module, you can deploy and wire
``opentelemetry-collector-k8s`` automatically by setting ``cos_configuration = true`` in your
``terraform.tfvars`` file:

.. code-block:: hcl

   model_uuid = "<your-model-uuid>"

   airflow_coordinator = {
     config = {
       fernet_key_secret = "secret:<secret-id>"
     }
   }

   cos_configuration = true

To reuse an existing ``opentelemetry-collector-k8s`` application already deployed in the same
model, also set ``existing_otel_collector_name``:

.. code-block:: hcl

   cos_configuration            = true
   existing_otel_collector_name = "my-otel-collector"

Apply the plan:

.. code-block:: bash

   terraform apply --var-file="terraform.tfvars"

Once applied, consume and integrate the cross-model COS offers with ``otel-collector`` (or your
existing collector) as shown in the Juju CLI section above.

Explore observability data in Grafana
-------------------------------------

Retrieve the Grafana URL and admin password from your ``cos`` model:

.. code-block:: bash

   juju run -m cos traefik/0 show-proxied-endpoints
   juju run -m cos grafana/0 get-admin-password

Log in to Grafana with username ``admin`` and the retrieved password.

Dashboards
~~~~~~~~~~

Navigate to **Dashboards** and open **Apache Airflow overview**. Use the ``juju_model`` and
``juju_application`` template variables at the top to filter by deployment. The dashboard
includes panels for:

* **Component heartbeats** (scheduler, DAG processor, triggerer)
* **DAG file parsing errors**, **DAG failures**, and **DAG schedule delay**
* **Scheduler details**, **Scheduler tasks**, **Executor tasks**, and **Pool task slots**
* **Airflow component logs**

Metrics
~~~~~~~

Open **Explore** and select the **Prometheus** data source to query Airflow OTLP metrics such as:

* ``airflow_scheduler_heartbeat``, ``airflow_dag_processor_heartbeat``, ``airflow_triggerer_heartbeat``
* ``airflow_pool_open_slots``, ``airflow_pool_queued_slots``, ``airflow_pool_running_slots``
* ``airflow_executor_open_slots``, ``airflow_executor_queued_tasks``, ``airflow_executor_running_tasks``

Logs
~~~~

Open **Explore** and select the **Loki** data source.

* **Workload logs** (forwarded by Pebble) use ``juju_*`` topology labels (excluding
  ``job="charm-logs"``):

  .. code-block:: text

     {juju_model="airflow", job!="charm-logs"}

  You can also filter by ``juju_application`` or ``juju_unit`` to inspect logs from a specific
  component.

* **Charm logs** (including Juju hook logs and structured OWASP security events) also carry the
  ``juju_*`` topology labels along with ``job="charm-logs"``:

  .. code-block:: text

     {juju_model="airflow", job="charm-logs"}

  To filter specifically for structured OWASP security events (see
  :doc:`/reference/security/logging`), add a line filter for ``owasp_event``:

  .. code-block:: text

     {juju_model="airflow", job="charm-logs"} |= "owasp_event"

  .. note::

     ``opentelemetry-collector-k8s`` only promotes ``juju_*`` and ``job`` attributes to Loki
     stream labels (stripping the unprefixed ``model``/``application``/``unit`` labels emitted by
     the upstream ``charm_logging`` library). The Charmed Airflow charms attach a logging filter
     so charm logs retain full ``juju_*`` topology in Loki and remain separated from workload
     logs via ``job="charm-logs"``.

Alert rules
~~~~~~~~~~~

Navigate to **Alerting** > **Alert rules** to view the bundled alert rules:

* **Prometheus rules** (``AirflowAlerts``):

  * ``ApacheAirflowStarvingPoolTasks``
  * ``ApacheAirflowDAGScheduleDelayCritical``
  * ``ApacheAirflowDAGFailures``
  * ``AirflowSchedulerUnhealthy``
  * ``AirflowDAGProcessorUnhealthy``
  * ``AirflowTriggererUnhealthy``

* **Loki rules** (``AirflowLogAlerts``):

  * ``HighErrorLogRate``

Traces
~~~~~~

Charmed Airflow automatically exports OTLP traces from core components to
``otel-collector`` on port ``4318``. If your COS deployment includes Grafana Tempo
(``tempo-coordinator-k8s``), expose its ``tracing`` endpoint from the ``cos`` model,
consume the offer in the Airflow model, and integrate it with
``otel-collector:send-traces``:

.. code-block:: bash

   # In the cos model (if not already offered), where 'tempo' is your tempo-coordinator-k8s app
   juju offer cos.tempo:tracing tempo-tracing

   # In the airflow model
   juju consume admin/cos.tempo-tracing
   juju integrate otel-collector:send-traces tempo-tracing

Once integrated, you can browse traces under **Explore** > **Tempo**.

Further reading
---------------

* `Canonical Observability Stack`_
* `OpenTelemetry Collector K8s`_
* `Charmed Airflow Solutions`_
