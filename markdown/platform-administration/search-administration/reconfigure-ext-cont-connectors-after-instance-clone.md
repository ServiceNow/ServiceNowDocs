---
title: Reconfigure external content connectors after cloning an instance
description: Restore external content connectors that require authentication on a cloned instance by reconfiguring their connection settings and credentials.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/platform-administration/search-administration/reconfigure-ext-cont-connectors-after-instance-clone.html
release: australia
product: Search Administration
classification: search-administration
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 2
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Cloning considerations for External Content Connectors, Configure, External Content Connectors, Search administration, Configure core features, Administer the ServiceNow AI Platform]
---

# Reconfigure external content connectors after cloning an instance

Restore external content connectors that require authentication on a cloned instance by reconfiguring their connection settings and credentials.

## Before you begin

Role required: sn\_ext\_conn.xcc\_admin

## About this task

Cloning an instance doesn't copy credential records for external content connectors. An external content connector that requires authentication doesn't run on the clone target instance until you reconfigure its credentials.

When you open the External Content Connectors user interface after cloning, it informs you if credential records are missing for any of your connectors. Reconfigure credentials for the affected connectors to get them running.

For details on how cloning affects external content connectors, see [Cloning considerations for External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/cloning-considerations-external-content-connectors.md).

## Procedure

1.  Navigate to **All** &gt; **External Content Connectors** &gt; **External Content Admin Home**.

2.  If prompted to switch scope, select **Switch scope** and select the application scope specified in the prompt.

3.  Review the warning message above the Connectors list.

    The warning appears when connectors have missing credential records. Connectors that need reconfiguration show **Action required** status in the Connectors list.

    If no warning message appears, no connectors need reconfiguration. Skip the remainder of this procedure.

4.  In the Connectors list, select the record for an external content connector that requires reconfiguration.

5.  On the connector dashboard, review the warning message about the incomplete configuration.

6.  Select the **Source connection** tile.

    The system opens the connector's connection settings.

7.  Enter the connection settings and credentials for the source system, and then save your changes.

    For details on editing connection settings, see [Edit connection or crawl settings for an external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/edit-connection-crawl-settings-external-content-connector.md).

8.  Repeat the process of selecting the connector and reconfiguring its connection settings for each connector that requires reconfiguration.


## Result

The reconfigured external content connectors no longer show a warning about missing credential records.

## What to do next

To check that the new connection settings and source system permissions for the modified external content connectors are valid, run a test crawl for each connector. For details on running test crawls to verify these settings, see [Verify your connection settings and source system permissions for an external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/verify-connection-settings-ext-cont-connector.md).

**Parent Topic:**[Cloning considerations for External Content Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/platform-administration/search-administration/cloning-considerations-external-content-connectors.md)

