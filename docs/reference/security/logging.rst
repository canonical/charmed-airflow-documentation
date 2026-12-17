Logging and monitoring
======================

Charmed Airflow emits structured JSON security events from its Juju charms, following
the `OWASP Application Logging Vocabulary
<https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html>`_.
Events are written to the normal charm log stream and cover administrative changes to
security-relevant configuration and credentials, and the lifecycle of the Airflow
services managed by the charms.

User authentication, token lifecycle, request-level authorization, and user account
events are handled by Airflow and the Canonical Identity Platform, not by the charms.
They are described in :ref:`logging-airflow-events`.

Log schema
----------

Each security event is a single-line JSON object:

.. _logging-schema-example:

.. code-block:: json

   {
     "owasp_event": {
       "datetime": "2026-11-13T16:04:45.317+00:00",
       "type": "security",
       "appid": "airflow.api-server",
       "event": "sys_restart:juju-charm",
       "level": "WARN",
       "actor": "juju-charm",
       "target": "airflow-api-server",
       "description": "Service restarted by the charm.",
       "data": {"trigger": "configuration_changed"}
     }
   }

Key fields
~~~~~~~~~~

* **datetime**: UTC timestamp with an explicit offset.
* **type**: always ``security``.
* **appid**: the component that emitted the event (see :ref:`logging-components`).
* **event**: the event type and its parameters, in the form
  ``<event_type>:<param>[,<param>]``. The action is encoded here; there is no
  separate outcome field.
* **level**: event severity. All events on this page are emitted at ``WARN``.
* **actor**: who or what caused the event. Charm hooks cannot identify the human
  who ran a Juju command or committed a change, so administrative and input
  validation events use ``unattributed``. The coordinator's ``authz_admin`` events
  set ``data.actor_attribution`` to ``juju_audit_log``, and
  ``input_validation_discrete_fail`` events set it to ``repository_audit_log``.
  The Provider Configurator's ``authz_admin`` events do not set it; check the Juju
  audit log or the provider configuration repository history.
* **target**: the application or service affected.
* **description**: a human-readable summary.
* **data**: supplementary, event-specific metadata.

Events identify settings and secrets by name or ID. Secret values, API
keys, JWT signing keys, Fernet keys, OAuth client secrets, and bearer tokens are not
logged.

.. _logging-components:

Emitting components
~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - ``appid``
     - Emitted events
   * - ``airflow.coordinator``
     - ``authz_admin``
   * - ``airflow.provider-configurator``
     - ``authz_admin``, ``input_validation_discrete_fail``, ``sys_*`` (for ``git-sync``)
   * - ``airflow.api-server``
     - ``sys_*``
   * - ``airflow.scheduler``
     - ``sys_*``
   * - ``airflow.dag-processor``
     - ``sys_*``
   * - ``airflow.triggerer``
     - ``sys_*``

Security event types
--------------------

.. list-table:: Event overview
   :header-rows: 1
   :widths: 15 30 55

   * - Category
     - Event
     - When it is logged
   * - [AUTHZ]
     - Administrative Activity
     - A security-relevant configuration or credential changes.
   * - [INPUT]
     - Input Validation Failure
     - A prohibited provider configuration key is dropped by the denylist.
   * - [SYS]
     - System Startup
     - A Pebble-managed service transitions from stopped to running.
   * - [SYS]
     - System Shutdown
     - A charm stops a running service.
   * - [SYS]
     - System Restart
     - A charm restarts a service after a configuration change.
   * - [SYS]
     - System Crash
     - A Pebble operation fails and Pebble reports the service as ``ERROR``.

Authorization events [AUTHZ]
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

authz_admin
^^^^^^^^^^^

Logged when a security-relevant configuration or credential change is observed.

**Format**: ``authz_admin:unattributed,<action>``

The coordinator (``airflow.coordinator``) emits these actions:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Action
     - Meaning
   * - ``update_security_config``
     - A security-related setting changed: user registration, an IdP group-to-role
       mapping for the admin, op, user, viewer, or public role, or whether OAuth is
       active. Only the names of the changed settings are logged, in
       ``data.changed_settings``.
   * - ``rotate_signing_key``
     - The revision of the coordinator-owned Airflow API signing-key secret changed.
   * - ``rotate_fernet_key``
     - The Fernet key changed: the ``fernet_key_secret`` option now points to a
       different secret (``observed_via: charm_config``), or a new revision of the
       configured secret was received (``observed_via: juju_secret_changed``).
   * - ``update_client_secret``
     - The Hydra OAuth client ID or client secret on the ``oauth`` relation changed
       (``observed_via: oauth_relation_data``), or a new revision of that secret was
       received (``observed_via: juju_secret_changed``).

The Provider Configurator (``airflow.provider-configurator``) emits these actions:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Action
     - Meaning
   * - ``create_provider_configuration``
     - Provider configuration was published for the first time.
   * - ``update_provider_configuration``
     - Changed provider configuration was published. The names of the configured
       fields are logged in ``data.configuration_fields``.
   * - ``rotate_sensitive_provider_secret``
     - A new revision of the sensitive provider secret was received and published to
       the coordinator relation.
   * - ``withdraw_provider_configuration``
     - Previously published provider configuration was withdrawn.

**Example**:

.. code-block:: json

   {
     "owasp_event": {
       "datetime": "2026-11-13T16:10:02.118+00:00",
       "type": "security",
       "appid": "airflow.coordinator",
       "event": "authz_admin:unattributed,rotate_fernet_key",
       "level": "WARN",
       "actor": "unattributed",
       "target": "airflow-coordinator",
       "description": "Airflow fernet key secret changed.",
       "data": {
         "credential_set": "airflow_fernet_key",
         "observed_via": "juju_secret_changed",
         "actor_attribution": "juju_audit_log"
       }
     }
   }

.. note::

   These events mean the charm observed the change. They do not confirm that every
   Airflow component is using the new value; that is shown by each component's
   ``sys_restart`` event. Because the Fernet key and Hydra client secret are owned by
   the user and by Hydra, the coordinator records only their secret IDs, not their
   revision numbers.

Input validation events [INPUT]
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

input_validation_discrete_fail
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Logged by the Provider Configurator when its Layer 2 denylist drops a prohibited
provider configuration key, whether the key is committed to the git repository or
supplied in the sensitive-configuration Juju secret. One event is logged per dropped
key; repeated identical sets of denied keys are deduplicated.

**Format**: ``input_validation_discrete_fail:<config-key>,unattributed``

**Example**:

.. code-block:: json

   {
     "owasp_event": {
       "datetime": "2026-11-13T16:12:40.551+00:00",
       "type": "security",
       "appid": "airflow.provider-configurator",
       "event": "input_validation_discrete_fail:core.executor,unattributed",
       "level": "WARN",
       "actor": "unattributed",
       "target": "airflow-provider-configurator",
       "description": "Provider configuration key rejected by the denylist.",
       "data": {
         "config_key": "core.executor",
         "actor_attribution": "repository_audit_log"
       }
     }
   }

System events [SYS]
~~~~~~~~~~~~~~~~~~~

The API server, scheduler, DAG processor, and triggerer charms emit these events for
their Airflow service. The Provider Configurator emits them for its ``git-sync``
service.

sys_startup
^^^^^^^^^^^

Logged when reconciliation observes a Pebble service transition from stopped to
running after Pebble applies the charm's service plan.

**Format**: ``sys_startup:pebble``

**Example**:

.. code-block:: json

   {
     "owasp_event": {
       "datetime": "2026-11-13T16:01:12.004+00:00",
       "type": "security",
       "appid": "airflow.scheduler",
       "event": "sys_startup:pebble",
       "level": "WARN",
       "actor": "pebble",
       "target": "airflow-scheduler",
       "description": "Service started by Pebble after charm reconciliation.",
       "data": {"trigger": "pebble_replan"}
     }
   }

sys_shutdown
^^^^^^^^^^^^

Logged when a charm successfully stops a previously running service. The reason is
recorded in ``data.trigger``:

* ``required_relation_missing``: an Airflow service charm lost its coordinator
  relation.
* ``configuration_source_removed``: the Provider Configurator's configuration file
  setting or git relation was removed.
* ``git_prerequisites_not_met``: another requirement for running ``git-sync`` is not
  met.

**Format**: ``sys_shutdown:juju-charm``

**Example**:

.. code-block:: json

   {
     "owasp_event": {
       "datetime": "2026-11-13T16:20:31.870+00:00",
       "type": "security",
       "appid": "airflow.api-server",
       "event": "sys_shutdown:juju-charm",
       "level": "WARN",
       "actor": "juju-charm",
       "target": "airflow-api-server",
       "description": "Service stopped by the charm.",
       "data": {"trigger": "required_relation_missing"}
     }
   }

sys_restart
^^^^^^^^^^^

Logged after a charm successfully restarts its service because its configuration
changed. The cause is recorded in ``data.trigger``, for example
``configuration_changed`` or, for ``git-sync``, ``git_sync_service_plan_changed``.

**Format**: ``sys_restart:juju-charm``

**Example**: see :ref:`the log schema example <logging-schema-example>` above.

sys_crash
^^^^^^^^^

Logged only when a failed Pebble operation is followed by Pebble reporting the service
as ``ERROR``.

**Format**: ``sys_crash:PebbleServiceError``

**Example**:

.. code-block:: json

   {
     "owasp_event": {
       "datetime": "2026-11-13T16:25:09.442+00:00",
       "type": "security",
       "appid": "airflow.triggerer",
       "event": "sys_crash:PebbleServiceError",
       "level": "WARN",
       "actor": "pebble",
       "target": "airflow-triggerer",
       "description": "Pebble reports the service in an error state.",
       "data": {"status": "error"}
     }
   }

Operational boundaries
----------------------

``[SYS]`` events describe transitions observed or initiated by a charm through Pebble.
They are not a complete record of Kubernetes pod eviction, node failure, OOM
termination, or every process restart.

.. _logging-airflow-events:

Airflow application security events
-----------------------------------

Events that concern end users and API clients are recorded by Airflow itself and by
the Canonical Identity Platform. They do not use the ``owasp_event`` format.

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Event
     - Where it is recorded
     - How to read it
   * - Successful and failed logins (OAuth)
     - Hydra and Kratos logs in the Identity Platform model record the
       authentication outcome. Airflow logs OAuth errors (for example a
       missing ``sub`` claim or an invalid state) in the API server log.
     - ``juju debug-log`` on the Identity Platform model; API server Pebble log.
   * - Failed logins (simple auth manager, without OAuth)
     - API server log.
     - API server Pebble log.
   * - Unauthorized access and denied API calls
     - API server access log: every HTTP request is logged with its method,
       path, and status code. ``401`` means unauthenticated, ``403`` means the
       user's role does not permit the action.
     - API server Pebble log.
   * - Administrative and user actions in Airflow (triggering, pausing, or
       clearing DAGs; creating, editing, or deleting connections, variables,
       pools, and users)
     - Airflow audit log (``log`` table in the metadata database), with the
       user name, event, DAG, and timestamp.
     - **Browse > Audit Logs** in the UI, or ``GET /api/v2/eventLogs`` in the
       `Airflow REST API`_.
   * - Role changes from the identity provider
     - Roles are synchronized from IdP groups at each login
       (``AUTH_ROLES_SYNC_AT_LOGIN``); group membership changes are logged by
       the identity provider.
     - Identity provider logs.

Read the Airflow service log of a unit with Pebble, for example for the API
server:

.. code-block:: bash

   juju ssh --container airflow-api-server airflow-api-server-k8s/0 \
     /charm/bin/pebble logs airflow-api-server -n all

Filter for denied requests:

.. code-block:: bash

   juju ssh --container airflow-api-server airflow-api-server-k8s/0 \
     /charm/bin/pebble logs airflow-api-server -n all | grep -E '" (401|403) '

Task logs are written by the workers under ``/opt/airflow/logs``. With the
Kubernetes executor these are stored on an ephemeral volume and are lost when the
worker Pod is deleted. To retain them, configure Airflow remote logging (the
``[logging]`` section) through the
:doc:`Provider Configurator </how-to/integrate/provider-configurator>`.

Log locations and retention
---------------------------

.. list-table::
   :header-rows: 1
   :widths: 25 40 35

   * - Stream
     - Default location
     - Default retention
   * - Charm logs and ``owasp_event`` security events
     - Juju controller log store (``juju debug-log``), and Loki when the
       ``logging`` relation is integrated (see :ref:`logging-charm-logs`).
     - In Juju: limited by the controller settings ``model-logs-size`` (log
       store size per model) and ``model-logfile-max-size`` /
       ``model-logfile-max-backups`` (per-model log files); older entries are
       discarded. In Loki: the retention configured on the Loki instance.
   * - Airflow service logs
     - Pebble log buffer in each workload container, and container stdout.
     - Pebble keeps a bounded in-memory buffer; container logs follow the
       Kubernetes node log rotation policy. Lost when the Pod is replaced.
   * - Airflow audit log
     - ``log`` table in the PostgreSQL metadata database.
     - Kept until purged, for example with ``airflow db clean``.
   * - Task logs
     - ``/opt/airflow/logs`` in the worker.
     - Lost with the worker Pod unless remote logging is configured.
   * - Juju audit log
     - ``/var/log/juju/audit.log`` on the Juju controller.
     - Controller ``audit-log-max-size`` and ``audit-log-max-backups``.

None of these default stores is durable or tamper resistant. Forward logs to an
external store for any production deployment.

Querying security logs
----------------------

Security events are read from the charm log stream with ``juju debug-log``. Each record
is a single line containing the ``owasp_event`` JSON object, so you can strip the Juju
log prefix with ``grep -o`` and pretty-print the result with ``jq``.

Show all security events:

.. code-block:: bash

   juju debug-log --replay --no-tail | grep -o '{"owasp_event".*}' | jq .

Filter by component and event type, for example API server restarts:

.. code-block:: bash

   juju debug-log --replay --no-tail \
     | grep -o '{"owasp_event".*}' \
     | jq 'select(.owasp_event.appid == "airflow.api-server"
                  and (.owasp_event.event | startswith("sys_restart")))'

Show all administrative activity:

.. code-block:: bash

   juju debug-log --replay --no-tail \
     | grep -o '{"owasp_event".*}' \
     | jq 'select(.owasp_event.event | startswith("authz_admin"))'

Omit ``--replay --no-tail`` to follow new events as they are emitted. These commands
verify that events are being produced; they are not a substitute for forwarding the
logs to a durable, searchable store.

.. _logging-monitoring-recommendations:

Monitoring recommendations
--------------------------

Consider alerting on:

* ``authz_admin`` events outside expected maintenance windows, especially credential
  rotations (``rotate_signing_key``, ``rotate_fernet_key``, ``update_client_secret``).
* ``authz_admin`` events with no matching ``sys_restart`` from the workload charms,
  which can indicate a credential change that has not been applied.
* Any ``input_validation_discrete_fail`` event, which indicates a prohibited setting
  was supplied through the provider configuration repository or the
  sensitive-configuration Juju secret.
* ``sys_crash`` events, or repeated ``sys_startup`` events for the same service.
* Unexpected ``sys_shutdown`` events.

SIEM integration
----------------

The charm log stream is not automatically a SIEM destination. Forward the security
events to Loki with the ``logging`` relation (see :ref:`logging-charm-logs`), and
from there, or from the Juju controller, to your SIEM. Configure JSON field
extraction for the ``owasp_event`` object in your environment. The implementation
repository contains experimental `Sigma <https://sigmahq.io/>`_ rules; validate and
tune converted rules for the target SIEM before enabling alerts. See the `Sigma
consumer guide
<https://github.com/canonical/airflow-core-operators/tree/track/3.1/docs/security/sigma>`_.

.. _logging-cos:

.. _logging-charm-logs:

Forwarding security events to COS
---------------------------------

To deploy the OpenTelemetry Collector and connect Charmed Airflow to the
Canonical Observability Stack (COS), follow :doc:`/how-to/integrate/cos`. For
security monitoring, note the following:

* Charm logs, including the ``owasp_event`` security events, travel over the
  ``logging`` relation (``loki_push_api``), not over ``send-otlp``. Integrate
  ``airflow-coordinator-k8s:logging`` with the collector, or the security events
  stay only in the Juju log stream with its limited retention.
* The coordinator shares the Loki endpoint with the API server, scheduler, DAG
  processor, and triggerer over the ``airflow-coordinator`` relation, so they
  forward their security events without a relation of their own. The Provider
  Configurator is not related to the coordinator that way, so integrate
  ``airflow-provider-configurator-k8s:logging`` as well. Earlier releases
  published as ``airflow-provider-configurator`` have no ``logging`` endpoint.
* Security events carry the label ``job="charm-logs"`` and the ``juju_*``
  topology labels. Select them in Loki with:

  .. code-block:: text

     {job="charm-logs"} |= "owasp_event"

* Traffic between the Airflow charms and an OpenTelemetry Collector in the same
  model uses plain HTTP. Restrict it with network policies, and enable TLS
  between the collector and COS.
* Removing the ``logging`` relation stops the forwarding; the events are still
  written to the Juju log stream.

.. _logging-audit-trails:

Audit trails
------------

The following mechanisms act as primary security controls. Keep them enabled
and forward their output to durable storage.

.. list-table::
   :header-rows: 1
   :widths: 30 40 30

   * - Audit trail
     - What it records
     - How to keep it enabled
   * - Juju audit log
     - Every Juju API call that changes the model: ``juju config``,
       ``juju integrate``, ``juju add-secret``, ``juju refresh``, and so on, with
       the Juju user who made it.
     - Controller configuration ``auditing-enabled=true`` (the default). Do not
       exclude methods with ``audit-log-exclude-methods`` unless needed.
   * - Charm security events (``owasp_event``)
     - Security-relevant configuration and credential changes, denylist
       rejections, and service lifecycle (this page).
     - Always emitted at ``WARNING``. Keep the Juju ``logging-config`` for the
       Airflow units at ``WARNING`` or lower.
   * - Airflow audit log
     - User actions in the UI and REST API.
     - Always enabled by Airflow. There is no charm option to disable it.
   * - Identity Platform logs
     - Authentication attempts and outcomes.
     - See the `Canonical Identity Platform`_ documentation.
   * - Git history of DAG and provider configuration repositories
     - Who changed which DAG or provider setting, and when.
     - Enable branch protection and signed commits on the repositories.
   * - Kubernetes audit log
     - Changes to Pods, Secrets, and RBAC objects in the cluster.
     - Configure through your Kubernetes distribution.

Correlate a charm ``authz_admin`` event with the Juju audit log, using its
timestamp and ``data.actor_attribution``, to identify the person who made the
change.

.. _logging-alerts:

Setting up alerts
-----------------

When the coordinator is integrated over ``send-otlp`` with COS, these alert
rules are installed automatically:

* **Loki** ``HighErrorLogRate``: more than five error-level log lines in five
  minutes from an Airflow core unit.
* **Prometheus**: scheduler, DAG processor, and triggerer heartbeat loss; DAG
  schedule delay; starving pool tasks; DAG run failures.

To add a security alert, add a rule to your Loki instance or rule repository
(for example with the ``cos-configuration-k8s`` charm). The following LogQL rule
fires on denied requests to the API server, assuming the Airflow service log is
forwarded over ``send-otlp``:

.. code-block:: yaml

   groups:
     - name: AirflowSecurityAlerts
       rules:
         - alert: AirflowApiDeniedRequests
           expr: >-
             sum by (juju_model, juju_unit) (
               count_over_time({juju_charm="airflow-api-server-k8s"} |~ `" (401|403) ` [5m])
             ) > 20
           for: 5m
           labels:
             severity: warning
           annotations:
             summary: "Many denied requests on {{ $labels.juju_unit }}."

Alert on security events in the same way once charm logs are forwarded through
the ``logging`` relation (see :ref:`logging-charm-logs`), for example:

.. code-block:: text

   {job="charm-logs"} |= "owasp_event"
     |~ "authz_admin|input_validation_discrete_fail|sys_crash"

See :ref:`the monitoring recommendations <logging-monitoring-recommendations>` above
for which events to alert on.

.. _logging-opt-out:

Opting out of log streams
-------------------------

.. list-table::
   :header-rows: 1
   :widths: 30 45 25

   * - Stream
     - How to opt out
     - Security impact
   * - Airflow logs, metrics, and traces to COS
     - ``juju remove-relation airflow-coordinator-k8s:send-otlp <otlp-app>``.
       The core charms remove their Pebble log targets and disable OpenTelemetry.
     - Loss of central visibility and alerting.
   * - Grafana dashboards
     - ``juju remove-relation airflow-coordinator-k8s:grafana-dashboards <grafana-app>``.
     - None on its own.
   * - Charm logs and security events to Loki
     - ``juju remove-relation airflow-coordinator-k8s:logging <collector-app>``
       (and the same for ``airflow-provider-configurator-k8s``). The core charms
       stop forwarding when the coordinator no longer shares the endpoint.
     - Security events remain only in the Juju log stream, with its limited
       retention.
   * - Charm debug logs
     - Raise the level, for example
       ``juju model-config logging-config="<root>=INFO;unit=WARNING"``.
     - Do **not** set the level above ``WARNING`` for the Airflow units, or the
       ``owasp_event`` security events are dropped.
   * - Airflow service log verbosity
     - Set ``[logging] logging_level`` through the Provider Configurator.
     - Levels above ``INFO`` hide the API server access log (denied requests).

The Airflow audit log and the Juju audit log are primary security controls;
disabling them is not recommended.

.. _logging-masking:

Masking sensitive data
----------------------

* **Charm logs and security events** identify settings and secrets by name or
  ID only. Secret values, keys, and tokens are never logged. Provider
  configuration events log option names, not values.
* **Airflow** masks, in task logs and in the UI, all connection passwords, all
  values of variables and connection extras whose names contain a sensitive
  keyword (``access_token``, ``api_key``, ``apikey``, ``authorization``,
  ``passphrase``, ``passwd``, ``password``, ``private_key``, ``secret``, or
  ``token``). This is controlled by ``[core] hide_sensitive_var_conn_fields``,
  which is ``True`` by default and cannot be disabled through the Provider
  Configurator.
* **Custom values** can be masked from DAG code before they are logged:

  .. code-block:: python

     from airflow.sdk.log import mask_secret

     mask_secret(api_response["session_token"])

* **Personal data.** The Airflow audit log and the Identity Platform logs record
  user names and, for OIDC users, email addresses. Restrict access to those logs
  and apply the retention period required by your data protection policy. Ask DAG
  authors not to log personal data from processed datasets.

Secrets passed to tasks through environment variables, XComs, or other
side channels are not masked automatically. See the `Airflow masking
documentation
<https://airflow.apache.org/docs/apache-airflow/stable/security/secrets/mask-sensitive-values.html>`_.
