---
title: Set up AI Enhanced Recommended Actions for Operational Technology Service Management \(OTSM\)
description: Set up AI Enhanced Recommended Actions for Operational Technology Service Management \(OTSM\) so that you can contextualize external sources related to an Operational Technology \(OT\) incident.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/operational-technology/recommended-actions-for-otsm/set-up-ai-enhanced-ra-otsm.html
release: australia
product: Recommended Actions for OTSM
classification: recommended-actions-for-otsm
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure, Recommended Actions for OTSM, Operational Technology]
---

# Set up AI Enhanced Recommended Actions for Operational Technology Service Management \(OTSM\)

Set up AI Enhanced Recommended Actions for Operational Technology Service Management \(OTSM\) so that you can contextualize external sources related to an Operational Technology \(OT\) incident.

## Before you begin

Ensure you have Recommended Actions for OTSM installed and configured. For more information, see [Set up Recommended Actions for OTSM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/recommended-actions-for-otsm/set-up-recommended-actions-for-otsm.md).

Role required: admin

## Procedure

1.  [Create a Microsoft SharePoint Online external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/create-ext-cont-connector-mspo.md).

2.  [Configure crawl settings for a Microsoft SharePoint Online external content connector](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/configure-crawl-settings-spo-ext-cont-connector.md).

3.  Set up the search source.

    1.  Navigate to **All** &gt; **AI Search** &gt; **Search Experience** &gt; **Search Profiles**.
    2.  Find and select the **\[RA-OTSM AI\] Search Profile** record
    3.  In the search profile record, select the **Search Sources** tab.
    4.  Select **Create and link**.
    5.  In the **Indexed source** field, select **SharePoint Online**.

        For more information about the additional form fields, see [Search Source form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/search-source-form-ais.md).

    6.  Select **Submit**.
4.  If needed, add or remove the OT incident record fields that are later used to produce search results.

    **Note:** If you edit the fields later, the search process restarts so you can view the updated search results.

    1.  Navigate to **All** &gt; **Recommended Actions** &gt; **Context**.
    2.  Select the **OT incident context** record.
    3.  In the context record, select the **Rules** tab.
    4.  Select the **OT incident being active** rule.
    5.  In the rule record next to **Fields affecting this rule**, select the **Unlock fields affecting this rule** \[Omitted image "unlock-affecting-fields.png"\] Alt text: icon.
    6.  Using the Add item and Remove item icons, add or remove fields as needed.
    7.  Select **Save**.

## What to do next

After you set up AI Enhanced Recommended Actions for OTSM, you can use the feature in the Industrial Workspace. For more information see, [Contextualize an external document](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/recommended-actions-for-otsm/use-ai-enhanced-ra-otsm.md).

**Parent Topic:**[Configuring Recommended Actions for Operational Technology Service Management \(OTSM\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/operational-technology/recommended-actions-for-otsm/configuring-recommended-actions-otsm.md)

