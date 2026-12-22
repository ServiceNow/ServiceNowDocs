---
title: Event Management configuration preferences
description: Preferred settings of properties and general configuration.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/event-management/r\_EMBestPractice.html
release: australia
product: Event Management
classification: event-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 11
breadcrumb: [Event Management setup, Configure, Event Management, ITOM AIOps, IT Operations Management]
---

# Event Management configuration preferences

Preferred settings of properties and general configuration.

Use the [Known Error Portal](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0597477) and the [Community](https://community.servicenow.com/community/operations-management) to further help you find information issues.

## General preferences

-   **[Self-health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/self-monitoring.md)**

    By default, the self-health monitoring feature is not enabled. To enable it, navigate to **Event Management** &gt; **Settings** &gt; **Properties** and select **Yes** for the **Enable Event Management self-health monitoring** \(**evt\_mgmt.self\_health\_active**\) property. Use this feature to monitor and track many Event Management features.

    **Note:** CIs used in the self-health service are created in the CMDB.

    Use the following settings to help with preventing performance degradation.

<table id="table_gdm_5mw_1cb"><thead><tr><th>

Topic

</th><th>

Details

</th></tr></thead><tbody><tr><td>

Business rules

</td><td>

-   Avoid writing business rules for event \[em\_event\] tables, because they do not run in the current default REST URL that is used for event injection.
-   Business rules that are written for alert \[em\_alert\] tables must be highly efficient or they may result in performance degradation. Instead of writing a business rule, consider whether it is more appropriate to write a job. An inefficient business rule can cause incident creation for an alert to fail and the alert impact calculation to fail.
-   Do not write async business rules for alert tables.
-   Business rules must not change the **Category** field on event \[em\_event\] tables.


</td></tr><tr><td>

Scaling up

</td><td>

Check the average event processing time before scaling up event throughput when first starting with Event Management. Do this check after an initial flow of events and all rules are in place. If processing time takes over a few milliseconds per event, determine the cause for the processing slowdown before continuing to scale. Performance duration can be checked in the Performance Statistics \[sa\_performance\_statistics\] table.

</td></tr><tr><td>

Configure for large-scale environments

</td><td>

-   Set the **Enable multi node event processing** \(**evt\_mgmt.event\_processor\_enable\_multi\_node**\) property to **Yes**.

Enable multi-node in production environments and set values based on the size of the deployment and expected event rate.

-   Set the **Number of scheduled jobs processing events** \(**evt\_mgmt.event\_processor\_job\_count**\) property to `4`.
-   If you are sending events from a custom source, verify that events have **Message Key** or **Source**, **Node**, **Type**, and **Resource** data.

</td></tr><tr><td>

Latency issues for receiving events

</td><td>

Check the following settings:-   Verify that the **Bucket** field in the event \[em\_event\] table is set to a value that is greater than zero \(0\).
-   Navigate to **System Scheduler** &gt; **Scheduled Jobs** and search for **- process events\***.

Check that all **- process events\*** jobs exist according to the **Number of scheduled jobs processing events** \(**event\_processor\_job\_count**\) property configuration. Verify that the **State** is **Running** or **Ready**. If the state is **Queued** or **Error**, set the job state to **Ready**.

</td></tr><tr><td>

Archive events

</td><td>

-   Avoid changing the default retention time for events. By default, events are retained for seven days \(seven rotation tables that rotate every seven days\).
-   Do not extend table rotation by adding more days or tables. The performance effect of a longer retention period depends on the volume of events and alerts. This volume can range from a few alerts to millions of alerts a day.
-   To log events for a longer time, create an archive table and a job that copies new events to it. Do this by scheduling a job to regularly back up events \[em\_event\] to a custom table.
-   To view older alerts, use the Alert History \[em\_alert\_history\] table.
If an event is missing, it might have rotated out of the event tables after the retention period. The alert that was created from the event remains, so you can still review the alert record.

</td></tr></tbody>
</table>
## Event integration

-   **SNMP traps**
    -   Use a monitoring tool to send SNMP traps, rather than sending them directly from devices.
    -   To avoid having to rewrite event rules, upload MIBs before defining the event rules.
-   **Web service API**
    -   Using a web service API for integration can reduce the number of event rules needed. This action avoids having to transform events \(prepared data is sent in an event to the instance\).
    -   Use dedicated credentials for integration. Optionally, designate credentials specific to each event source.
-   **CloudWatch**

    Use dedicated credentials for integrating CloudWatch with ServiceNow.

-   **Email**

    Use email only if the source has a low volume and other options are not available, such as running a script or forwarding an SNMP trap.

-   **Event rules**

    Configuration settings when creating event rules:

    -   Write event rules to apply to the broadest number of events possible. More specific rules can then be created as necessary and should use a lower-order value.
    -   If a more general rule can achieve the same outcome, avoid writing event rules that apply only to a certain subset of events.
    -   When event rules are applied to events, no changes are made to the original event. All processing occurs in memory, so use the **Processing Notes** field or the **Check Process of Event** UI action link to troubleshoot.
    -   If you change a rule/transform that has existing mapping rules, you should review and retest with events that are either actual or simulated.
    -   Ensure that the **From** field value exactly matches a string in the JSON in the **additional\_info** field of an event. This matching happens when a rule has been configured based on information in a MIB file. If the MIB file is not uploaded, the JSON for the SNMP trap shows varbinds \(variable binding\) with dotted names, instead of the translated name in the MIB. The event field mapping rule then fails to be applied.
    -   Establish a consistent naming convention. A common convention is: **&lt;customer acronym&gt;.&lt;Event Source&gt;.&lt;Description&gt;**. For example, **ACME.OEM.Normalize**
    -   If two event rules have similar conditions set, use the **Order** field to control which event rule runs.
    -   Use event rules to associate an alert with a CI.
    Additional settings for constructing event rules are in the following table.

<table id="table_q1w_jbw_fw"><thead><tr><th>

Desired result

</th><th>

Required activity

</th></tr></thead><tbody><tr><td>

Effective de-duplication and enabling efficient parallel event processing

</td><td>

Populate the **Source**, **Node**, **Type**, **Resource**, and **Metric Name** fields.

</td></tr><tr><td>

CI binding

</td><td>

-   Bind to host - by populating the **Node** field and optionally **CI identifiers**.
-   Bind to application or device – by populating the **CI Identifiers** field and the **Additional information** field.


</td></tr><tr><td>

Alert correlation, using alert aggregation

</td><td>

Populate the **Resource** and **Metric Name** fields. **Note:** If a CI is also bound, alert correlation is improved.

</td></tr></tbody>
</table>    -   **Custom event fields**

        Include additional fields in the **Additional information** field of the event only.

        Do not add additional fields to an event by adding a custom field to the event \[em\_event\] table.

        Do not add columns to the event \[em\_event\] table.

    For information about how to include additional fields in events, see [Custom alert fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/populate-custom-alert-fields.md).

    -   **De-duplication**

        Configuration settings for de-duplication.

    -   The **message\_key** field is used for de-duplication. If reliable message key values are not provided with the source event, it is important to have a well-defined plan for constructing these identifiers.
    -   If the message key is not defined, then the default message key is **&lt;Source + Node + Type + Resource + Metric Name&gt;** .
    -   The guideline is to have the event source populate the **&lt;Source + Node + Type + Resource + Metric Name&gt;** fields by default and populate the message key. This action enables a better distribution of event processing among instance workers and nodes.
    -   If the source event does not have values for these fields, make sure to populate them using transform rules. This action does not affect event processing, but is used for de-duplication. Populate as many of these fields as possible before they are sent to the instance. This action provides better distribution of events over the processor workers, and therefore better throughput and scale.
    -   **CI binding**
        -   Where possible, bind an alert to a CI.

            **Note:** Although event rules are defined on events, CIs are bound to alerts that result from those events, and are not bound to the event.

        -   To bind a host, machine or any device with an IP, populate the event **Node** field with a unique host name, FQDN, IP, or MAC address. If other identifiers are necessary to identify a host, then populate the ci\_identifiers field with a JSON format. The JSON format must contain the **CMDB** field name and value to perform the match.

            **Note:** The event **Node** field must be populated from an event rule or populated with a unique host name from the source before the event is inserted.

        -   The primary binding strategy is to use the **Node** field. If the **Node** field is not prepopulated in the event, it can be populated using event rules.

## Alert settings

-   **Alert lifecycle**

    General alert functionality:


-   An alert is opened when an event is not ignored or its threshold is exceeded by an event rule. De-duplication must not identify the event as belonging to an existing alert.
-   An alert is closed when a closing event is sent on the same message key, or the alert is closed manually.
-   An alert is reopened if an opening alert that has the same message key is sent within the timeframe defined in properties \(default is one hour\).
-   If an alert is opened and closed at a high rate, as defined in properties, it becomes flapping. When this opening and closing rate stops, the alert goes out of flapping state.
-   If an incident is opened from an alert, that alert remains open as long as the incident remains open. By default, when either the incident or the alert is closed the other is closed as well. This behavior can be configured using properties.
-   Do not close an alert when creating a corresponding incident.
-   Do not delete an open alert. Close an alert first and then delete it.
-   Use **Acknowledge** to denote that the alert is known, and can temporarily be ignored.
-   Do not use **Acknowledge** to mark an alert as needing attention.
-   Do not create alerts in any of these states:
    -   `Closed`
    -   `OK`
    -   `Open`
-   The `evt_mgmt.alert_auto_close_interval` property automatically closes alerts after the specified period. Do not specify 0, because this value turns off the feature and may lead to performance degradation.
-   Do not create alerts in `OK` state. In some monitoring systems `OK` denotes that an issue has been resolved, while in other monitoring systems `OK` is used to denote events that are not of operational significance. For the former case, use `Clear` instead of `OK` using a mapping rule. For the latter case, have an Ignore rule, unless the events are of specific value.

-   **Alert management rules**
    -   Use alert management rules to define automated responses to alerts, such as opening incidents, running subflows, and launching applications or URLs. For more information, see [Alert management rules for resolving alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-management-rule.md).
    -   Use alert filters to specify which alerts the rule applies to. For more information, see [Create an alert management rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/create-alert-management-rule.md).
    -   Use the **Order** field to control which alert management rule runs first when rules have similar conditions. For more information, see [Create an alert management rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/create-alert-management-rule.md).
    -   Use subflows to customize alert handling. For example, you can resolve alerts or notify teams. For more information, see [Create a custom subflow for alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/create-custom-create-incident-subflow.md).
    -   A scheduled job applies alert management rules to new or updated alerts every 11 seconds. If an alert management rule does not start immediately, allow 10–15 seconds before you start troubleshooting. For more information, see [Alert management rules for resolving alerts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/alert-management-rule.md).

## Business rules

-   Business rules created on alert tables should not take more than a few milliseconds. In place of using a business rule, consider if the same functionality can be achieved using a job.
-   Do not use business rules to associate an alert with a CI. Use event rules to do binding instead of using business rules.

## Planning

-   Organize event source configuration of filters, modules, and so on, into multiple parallel efforts, rather than in serial.
-   Validate processed event formats to ensure that data that is parsed is aligned with desired results.
-   Test production events in a non-production environment. Integrate with non-production element managers and ServiceNow instances. If non-production element managers are not available, send events from element managers to both production and non-production environments.

## Services and dashboard

-   Use Service Groups to group services into logical groups to reduce the number of services displayed on the Service Health dashboard.
-   Import manually built service maps.

## Metric Intelligence collector logs and files

Metric Intelligence collector logs and files are located under the path `$(MID_SERVER_DIR)/agent`. Use these logs and files for troubleshooting and monitoring purposes.

|Log or file|Path|
|-----------|----|
|PowerShell metric collector log file|Logs/retrieve\_metrics&lt;connector instance ID&gt;.log|
|PowerShell output file|work/metrics/metrics\_output\_&lt;connector instance ID&gt;.txt  |
|PowerShell input file|work/metrics/parameters\_&lt;connector instance ID&gt;.txt|

Metric Intelligence performance can be checked in the MID Server log file when the **mid.log.level** MID Server parameter is in debug mode.

Metric Intelligence performance numbers are available in the Performance Statistics \[sa\_performance\_statistics\] table. To view the performance numbers, filter the Performance Statistics list for **Metric Collector**.

**Related topics**  


[Event table rotation and alert table cleanup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/event-management/rotate-tables-purge-data.md)

