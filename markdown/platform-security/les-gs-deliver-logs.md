---
title: Deliver logs to your log analytics tool
description: Choose how your tool reads the logs, and then configure the consumer that delivers the logs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/les-gs-deliver-logs.html
release: brazil
topic_type: task
last_updated: "2026-12-13"
reading_time_minutes: 2
breadcrumb: [Guided setup, Configure, Log Export Service \(LES\), Platform Security]
---

# Deliver logs to your log analytics tool

Choose how your tool reads the logs, and then configure the consumer that delivers the logs.

## Before you begin

Role required: admin or sn\_logstoanalytics.admin

Your logs must be published to Hermes first. See [Publish logs to the Hermes Messaging Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-publish-logs.md).

## About this task

Your instance publishes logs to Hermes either way. What differs is how the logs get from Hermes to your tool. By default, a MID Server delivers them. Switch to Kafka if your tool reads the logs from Kafka.

<table id="table_les_gs_consumer_compare"><thead><tr><th>

 

</th><th>

MID Server consumer \(default\)

</th><th>

Kafka consumer

</th></tr></thead><tbody><tr><td>

Path

</td><td>

Hermes to MID Server to HTTPS to your tool

</td><td>

Hermes to Kafka to your tool

</td></tr><tr><td>

Choose it if

</td><td>

Your tool takes logs on a REST endpoint, for example the Splunk HTTP Event Collector.

</td><td>

You run Kafka, or your tool has a Kafka connector, for example Splunk Connect for Kafka.

</td></tr><tr><td>

You need

</td><td>

-   A dedicated MID Server on Vancouver or later.
-   The endpoint URL, and Basic authentication or OAuth credentials.

</td><td>

-   Ports 4100-4103 and 4200-4203 open to this instance.
-   A host for two consumer processes.

</td></tr><tr><td>

Steps

</td><td>

6

</td><td>

2

</td></tr></tbody>
</table>## Procedure

1.  Choose how your tool reads the logs.

    \[Omitted image "choose-how-your-tool-reads-logs.png"\] Alt text: Choose how your tool reads the logs page with the MID Server and Kafka consumer options

    If you aren't sure, answer the question about whether your log analytics tool can read from Kafka, either natively or with a Kafka connector. Guided setup displays the consumer that matches your answer.

    To change the consumer later, select **Change** in the steps panel. Your progress on both consumers is kept, so you can set up both.

    Select **Continue** after you make the choice.


## What to do next

Complete the remaining steps for the consumer that you chose:

-   [Deliver logs with a MID Server consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-mid-server.md)
-   [Deliver logs with a Kafka consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-kafka.md)

-   **[Deliver logs with a MID Server consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-mid-server.md)**  
The MID Server consumer reads the logs from Hermes and pushes them to your tool over HTTPS. Each Log Export Service consumer context runs on its own MID Server.
-   **[Deliver logs with a Kafka consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-kafka.md)**  
Set up the Kafka consumer so that your tool reads logs from Hermes, either natively or through a Kafka connector.

**Parent Topic:**[Log Export Service guided setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-guided-setup.md)

**Previous topic:**[Publish logs to the Hermes Messaging Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-publish-logs.md)

**Next topic:**[Deliver logs with a MID Server consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-mid-server.md)

