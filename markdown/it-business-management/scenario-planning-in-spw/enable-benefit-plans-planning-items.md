---
title: Add monetary and non-monetary benefit plans related lists
description: Enable the monetary benefit plans and non-monetary benefit plans related lists for your planning item types such as Epics, Features, and Capabilities.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/scenario-planning-in-spw/enable-benefit-plans-planning-items.html
release: brazil
product: Scenario Planning in SPW
classification: scenario-planning-in-spw
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure financials for planning items Strategic Planning, Configure, Portfolio Planning in Strategic Planning Workspace, Strategic Planning, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add monetary and non-monetary benefit plans related lists

Enable the monetary benefit plans and non-monetary benefit plans related lists for your planning item types such as Epics, Features, and Capabilities.

## Before you begin

-   This is a one time activity to enable and view the monetary benefit plans and non-monetary benefit plans related list for all the planning items.
-   Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Tables**.

2.  Filter the Label field to locate a planning item type.

    -   If you want to enable the benefit plans for Feature, filter the Label field to locate and open **Feature** \[sn\_align\_core\_feature\] table.
    -   If you want to enable the benefit plans for Capability, filter the Label field to locate and open **Capability** \[sn\_align\_core\_capability\] table.
3.  Select the **Show List** related link.

4.  Open a record from the list of Features or Capabilities.

5.  Change the scope of the application if you don’t see the editable form of the record page.

6.  Change the record page view to **EAP Default**.

    To change the view, select **Additional actions** menu \(\[Omitted image "hamburger-icon.png"\] Alt text: Three small black horizontal parallel lines.\), select **View**, and select the **EAP Default** view.

    \[Omitted image "fin-select-eap-default-view.png"\] Alt text: Additional options menu to select the EAP Default view to enable benefit plans.

7.  Select **Additional actions** menu \(\[Omitted image "hamburger-icon.png"\] Alt text: Three small black horizontal parallel lines.\), select **Configure**, and select the **Related Lists** option.

    \[Omitted image "fin-config-related-lists.png"\] Alt text: Additional options menu to configure related lists for your planning items.

8.  Select **Monetary Benefit Plans** and **Non-monetary Benefit Plans** from the Available list and add them to Selected list.

9.  Select **Save**.

10. Select **Update** on the planning item record page.


## What to do next

Create and manage monetary and non-monetary benefits plans for your planning items.

-   [Create monetary benefit plans for your planning items in Strategic Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/fin-manage-monetary-benefit-plans-spw.md)
-   [Manage non-monetary benefit plans for your planning items in Strategic Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/scenario-planning-in-spw/fin-manage-non-monetary-benefit-plans-spw.md)

