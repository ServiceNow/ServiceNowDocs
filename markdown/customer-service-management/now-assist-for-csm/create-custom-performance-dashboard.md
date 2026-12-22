---
title: Create custom performance dashboard
description: A custom performance dashboard is a Platform Analytics dashboard that reads the analytics rows of a CRM Case Management AI specialist and appears on that specialist's Performance tab.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/create-custom-performance-dashboard.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Configure, CRM Case Management AI Specialist, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create custom performance dashboard

A custom performance dashboard is a Platform Analytics dashboard that reads the analytics rows of a CRM Case Management AI specialist and appears on that specialist's Performance tab.

## Before you begin

Before you begin, confirm the following:

-   You know the sys\_id of your AI specialist. Every analytics card filters on it \(`worker=<specialist sys_id>`\).
-   The Zero Touch Service Desk app is installed. It owns the sn\_ztsd\_dashboard\_analytics table, which holds one row per AI specialist run.

Role required: admin.

## About this task

The base system CRM AI Specialist Dashboard is the default dashboard for the Performance tab. Edit it directly rather than duplicating it. A duplicate gets a different sys\_id and does not appear on the Performance tab, and you can't change the dashboard template to make it appear.

## Procedure

1.  Navigate to **All** &gt; **Platform Analytics** &gt; **Library** &gt; **Dashboards**.

2.  Select **CRM AI Specialist Dashboard** from the list.

3.  Select **Edit**.

    The dashboard opens in editing mode.

4.  Select a card.

    The configuration panel opens on the right. You can change the data source, the metrics, and the data display settings.

5.  To add a visualization, select **Add a new element**, and then configure the new card.

6.  To change the date range that appears when the dashboard opens, select the date range component and set a different default value, such as **Last 7 days**.

    The default is last month. Users can still select a different range when they view the dashboard.

7.  Select **Save**.

    The **Save** button is available only after you make a change.

8.  Select **Exit editing mode**.


## Result

The dashboard returns to preview and displays your updates.

## What to do next

To view the dashboard on the Performance tab, select **Preview**. The dashboard can take a moment to load. When you select a card, the system opens the data source table \(the dashboard analytics table\) with the filter applied that returns the card's data.

**Related topics**  


[View the performance for AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/now-assist-for-csm/view-the-performance-for-the-crm-case-management-ai-specialist.md)

