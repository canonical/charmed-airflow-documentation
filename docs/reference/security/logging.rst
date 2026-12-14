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

The charm log stream is not automatically a SIEM destination. Operators must configure
log forwarding and JSON field extraction for their environment. The implementation
repository contains experimental `Sigma <https://sigmahq.io/>`_ rules; validate and
tune converted rules for the target SIEM before enabling alerts. See the `Sigma
consumer guide
<https://github.com/canonical/airflow-core-operators/tree/track/3.1/docs/security/sigma>`_.
