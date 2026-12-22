---
title: Log Export Service guided setup
description: Guided setup walks you through publishing logs to the Hermes Messaging Service and delivering them to your log analytics tool.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/les-guided-setup.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 2
breadcrumb: [Configure, Log Export Service \(LES\), Platform Security]
---

# Log Export Service guided setup

Guided setup walks you through publishing logs to the Hermes Messaging Service and delivering them to your log analytics tool.

## How logs travel

Log Export Service copies your instance log events to the Hermes Messaging Service as they are generated, and your log analytics tool reads them from there.

## The two parts of setup

<table id="table_les_gs_parts"><thead><tr><th>

Part

</th><th>

Steps

</th><th>

What you do

</th></tr></thead><tbody><tr><td>

1. [Publish logs to the Hermes Messaging Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-publish-logs.md)

</td><td>

3

</td><td>

-   Check that Hermes is ready.
-   Create a source for each log that you want to export.
-   Confirm that the logs arrive in Hermes.

</td></tr><tr><td>

2. [Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md)

</td><td>

6 with a MID Server, 2 with Kafka

</td><td>

-   Choose how your tool reads the logs.
-   Set up a secure connection to Hermes.
-   Configure the consumer that delivers the logs: [Deliver logs with a MID Server consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-mid-server.md) or [Deliver logs with a Kafka consumer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-kafka.md).

</td></tr></tbody>
</table>Complete part 1 before part 2. Logs reach your tool only when both parts are complete.

## Track your progress

Guided setup records your progress, so you can exit and return later. If you switch consumers in part 2, your progress for the previous consumer is retained. This lets you configure both consumers without losing your progress.

## Before you begin

-   Involve your log analytics administrator early. The way your tool connects to Hermes determines how you configure log delivery.
-   To generate the keystore and truststore, you need the hermes\_admin, sn\_kmf.cryptographic\_manager, or admin role, the Key Management Framework plugin \(com.glide.kmf.global\), and an instance that doesn't use a custom URL.

To get started, open guided setup from the Log Export Service application menu. Navigate to **All** &gt; **Log Export Service \(LES\)** &gt; **Log Export Service Setup**.

Review the details and Select **Continue setup** to begin the setup.

## What to do next

Next: [Publish logs to the Hermes Messaging Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-publish-logs.md).

1.  [Publish logs to the Hermes Messaging Service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-publish-logs.md)  
Check that Hermes is ready, create a source for each log that you want to export, and confirm that the logs arrive in Hermes.
2.  [Deliver logs to your log analytics tool](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-gs-deliver-logs.md)  
Choose how your tool reads the logs, and then configure the consumer that delivers the logs.

**Parent Topic:**[Configuring Log Export Service \(LES\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/les-configure.md)

**Related topics**  


[Kafka consumer]()

[MID server consumer]()

[Set up a secure connection to the Hermes Messaging Service for LES]()

