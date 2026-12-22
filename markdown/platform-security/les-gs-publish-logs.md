---
title: Publish logs to the Hermes Messaging Service
description: Check that Hermes is ready, create a source for each log that you want to export, and confirm that the logs arrive in Hermes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/les-gs-publish-logs.html
release: brazil
topic_type: task
last_updated: "2026-12-13"
reading_time_minutes: 5
breadcrumb: [Guided setup, Configure, Log Export Service \(LES\), Platform Security]
---

# Publish logs to the Hermes Messaging Service

Check that Hermes is ready, create a source for each log that you want to export, and confirm that the logs arrive in Hermes.

## Before you begin

Role required: admin or sn\_logstoanalytics.admin

To get started, open guided setup from the Log Export Service application menu. Navigate to **All** &gt; **Log Export Service \(LES\)** &gt; **Log Export Service Setup**.

**Note:** During the Log Export Service application installation, ServiceNow provisions the underlying Hermes Messaging Service infrastructure. This process can take up to a couple of hours, so the readiness checks in step 1 can fail on a new installation.

## About this task

This part has three steps. Log Export Service publishes logs to Hermes Messaging Service topics, so Hermes must be configured on your instance before you can export logs. For more information, see [Exploring Hermes Messaging Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/exploring-hermes-messaging-service.md).

## Procedure

1.  Check Hermes readiness.

    \[Omitted image "check-hermes-readiness.png"\] Alt text: Check Hermes readiness step with the three readiness checks

    1.  Review the three readiness checks:

        -   Log Export Service is registered with Hermes.
        -   At least two active Hermes clusters are paired.
        -   Default Namespace exists.
    2.  If a check fails, apply the fix that the check reports, and then select the refresh icon to run the checks again.

        To see the clusters and their state, select **Open Hermes Diagnostics**. For more information, see [Check the status of and connection to the Hermes Kafka cluster](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/run-hermes-messaging-service-diagnostics.md).

    3.  When the page confirms that Hermes is ready for Log Export Service, select **Continue**.

    **Note:** Hermes runs as a pair of Kafka clusters for failover, so Log Export Service needs at least two active clusters. Your consumers connect to both.

2.  Configure log sources.

    Create one source for each log that you want to export.

    \[Omitted image "configure-log-sources.png"\] Alt text: Configure log sources step in guided setup

    A source identifies a log, such as the syslog table or the node logs, and publishes it to a Hermes topic. Your consumer reads that topic and delivers the logs to your tool. To create a new source, perform the following:

    1.  Select **New source**.

        \[Omitted image "configure-log-sources-new-record.png"\] Alt text: New log source form

    2.  In the **Source type** field, select **Table** or **Node Log**.

    3.  If you selected **Table**, in the **Table** field, select the log table that you want to export, such as syslog or sys\_audit.

        For the log sources supported by Log Export Service, see [Log sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-log-sources-export.md).

<table id="table_les_gs_source_fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Source type

</td><td>

The type of log source:-   **Node Log**
-   **Table**
For more information, see [Log sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-log-sources-export.md).

</td></tr><tr><td>

Table

</td><td>

The log table that the source exports, such as syslog or sys\_audit. For the supported tables, see [Log sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-log-sources-export.md).

</td></tr><tr><td>

Log level

</td><td>

A set of standard logging levels that control logging output. Each level forwards logs of equal or greater severity.**Note:** This field appears only when one of the following conditions is met:

-   You select **Node Log** as the source type.
-   You select **Table** as the source type, and the table is syslog.


</td></tr><tr><td>

Accepts

</td><td>

The format in which the source forwards logs to Hermes, either JSON or plain text.

</td></tr><tr><td>

Active

</td><td>

Indicates whether the source log is active.

</td></tr><tr><td>

Topic

</td><td>

The Hermes topic that the source publishes to. Guided setup fills in the table topic, or creates a topic named after the table. Your consumer reads this topic. To create a new topic, add a new topic name or modify the topic name that the instance created.

</td></tr></tbody>
</table>    4.  For a syslog or sys\_audit source, select **Add filter**, and then in the **Filter type** list, select how to filter the logs that the source exports:

        -   **All**
        -   **Application family**
        -   **Package**
        -   **Scope**
        Without a filter, these sources export nothing. For the filter options for each table, see [Create a log source configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-create-source-configuration.md).

    5.  In the **Topic** field, choose the Hermes topic that the source publishes to:

        -   To keep the suggested topic, leave the field as it is. Guided setup fills in the table topic, or creates a topic named after the table.
        -   To send logs to the same place as another source, select that source's topic.
        -   To create a new topic, select the plus icon and name the topic.
        For more information on creating topics, see [Create source type and multi topics in the LES source table](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-multi-topics-v2.md).

        **Note:** A new topic needs its own consumer before its logs are delivered. Guided setup deletes the topics that it created and that you don't use.

    6.  Confirm that the source appears in the list with the status **Active**.

        \[Omitted image "configure-log-sources-list.png"\] Alt text: List of log sources with an active source

    7.  Note the name of the Hermes topic.

        You need it when you configure your consumer.

    8.  Select **Continue**.

3.  Validate the log producer.

    Verify that log messages are reaching your Log Export Service topics. This step displays the number of log records your instance has exported over the last 7 days.

    \[Omitted image "validate-log-producer.png"\] Alt text: Validate the log producer step with the 7-day export count

    1.  Select **Open Topic Inspector**.

    2.  In the **Select Service** list, select **hermes-internal**, and then set the topic type to **External**.

        \[Omitted image "hermes-topic-inspector.png"\] Alt text: Hermes Topic Inspector page

    3.  Select **List Topics**.

        \[Omitted image "hermes-topic-inspector-list.png"\] Alt text: List of external topics in Hermes Topic Inspector

    4.  Locate your topic and select **Load Partition**.

        If the end offset keeps increasing, your logs are reaching Hermes.

    5.  Return to guided setup and select **I confirmed that log messages reach the topics**, and then select **Continue**.

        \[Omitted image "validate-log-producer-confirm.png"\] Alt text: Confirmation that log messages reach the topics

    **Note:** Exports are counted once a day, the morning after, so new exports appear in the count the next day. Until then, check the topic in the Topic Inspector. If no messages arrive, confirm that the source is active and, for a syslog source, that it has a filter.


## Result

Your instance publishes logs to Hermes. The logs stay in the Hermes topics until a consumer delivers them to your log analytics tool.

## What to do next

Next: [Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md).

**Parent Topic:**[Log Export Service guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-guided-setup.md)

**Previous topic:**[Log Export Service guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-guided-setup.md)

**Next topic:**[Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md)

