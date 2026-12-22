---
title: Migrate from v1 to v2 APIs
description: Update your IBM License Metric Tool \(ILMT\) or BigFix Inventory connection from version 1 to version 2 APIs so that IBM license data continues to import into Software Asset Management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/migrateILMTV1ToV2.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-11-23"
reading_time_minutes: 3
keywords: [ILMT, BigFix Inventory, v1 to v2 migration, IBM License Compliance for Software Asset Management]
breadcrumb: [ILMT and BigFix Inventory integrations, Software Asset Management publisher pack for IBM, Supported software publisher licenses, Software Asset Management, IT Asset Management, Asset Management]
---

# Migrate from v1 to v2 APIs

Update your IBM License Metric Tool \(ILMT\) or BigFix Inventory connection from version 1 to version 2 APIs so that IBM license data continues to import into Software Asset Management.

## Before you begin

Before you begin, verify that your existing v1 integration has a working connection. You can reuse the connection URL, credentials, and MID Server without changes.

Role required: sam\_admin

## About this task

Version 1 of the ILMT and BigFix Inventory integration APIs is deprecated by IBM. Migrate to version 2 to continue the integration. For more details on migration, refer to [Migrating from ServiceNow ILMT V1 Integration to ILMT V2 Integration \[KB1650625\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB1650625).

## Procedure

1.  Upgrade your ILMT server to version 9.2.24 or later.

    Version 2 requires ILMT 9.2.24 or later. Skip this step if your server already meets this requirement.

2.  [Request the IBM License Compliance for Software Asset Management application for IBM License Metric Tool \(ILMT\) and BigFix Inventory integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/request-ibm-license-compliance-sam-application-ilmt-bigfix.md).

    The application is listed as installed under **All** &gt; **System Applications** &gt; **All Available Applications** &gt; **All**.

3.  Navigate to the properties section.

<table id="choicetable_tll_qln_3lc"><thead><tr><th align="left" id="d228649e152">

Interface

</th><th align="left" id="d228649e155">

Action

</th></tr></thead><tbody><tr><td id="d228649e161">

**Core UI**

</td><td>

Navigate to **Software Asset** &gt; **Administration** &gt; **Properties**.

</td></tr><tr><td id="d228649e182">

**Software Asset Workspace**

</td><td>

1.  Navigate to **Admin** &gt; **Admin Home**.
2.  In the **Manage your products** section, select the Software Asset Management tile.
3.  In the **Configure your product** section, select **Configure**.
4.  Select **Properties**.


</td></tr></tbody>
</table>4.  On the **Properties** page, in the **Connect to ILMT using** field, select the **v2 API**.

5.  Select **Save**.

    Set this property to v2 before you run the next import. If the property remains set to v1, the import continues to use the v1 APIs.

6.  Set the connection timeout to 30 seconds.

    1.  Navigate to **All** &gt; **Integration - ILMT / BigFix Inventory** &gt; **Setup**.

    2.  Select your connection and enter 30 in the **Connection timeout** field.

        This value is used only if the **glide.http.outbound.max\_timeout.enabled** system property is set to `false`.

7.  Navigate to **All** &gt; **Integration - ILMT / BigFix Inventory** &gt; **Scheduled Import** and select **Execute Now**.

    This import populates the version 2 target tables.

8.  Navigate to **All** &gt; **Integration - ILMT / BigFix Inventory** &gt; **Transform History** and verify that the import and transformation completed successfully.

9.  Verify that the version 2 data is available.

    In the Software Asset Workspace License operations view, open **IBM ILMT V2 Integration** and check **Peak Consumption By Product**, **Peak Consumption Breakdown By Device**, and **ILMT Discovered Computer**. In the **ILMT Discovered Computer** list, confirm that the **CMDB Device** column is populated for each record.


## Result

Your integration imports IBM license data using the version 2 APIs. Data that was imported using version 1 remains in the legacy target tables, such as the License Consumption \[samp\_ilmt\_sw\_install\] table, but the integration no longer updates it.

## What to do next

Validate the health of your connection. For more information, see [Validate your ILMT connection health](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/validate-ilmt-connection-health.md).

**Parent Topic:**[IBM License Metric Tool \(ILMT\) and BigFix Inventory integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/ibm-ilmt-bigfix-inventory-integration.md)

**Related topics**  


[Software Asset Management properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/sam-properties.md)

[Integrating with the IBM License Metric Tool \(ILMT\) or BigFix Inventory using v2 APIs](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/integrating-ilmt-bigfix-v2-apis.md)

