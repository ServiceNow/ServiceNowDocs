---
title: Duplicate and configure a benefit summary flow
description: Duplicate the default benefit summary flow as a starting point, then configure it to your agency-specific needs. Create an expense flow variable to set and retrieve expense values throughout the flow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-benefit-summary-flow.html
release: brazil
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 1
breadcrumb: [Configure benefit summary, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Duplicate and configure a benefit summary flow

Duplicate the default benefit summary flow as a starting point, then configure it to your agency-specific needs. Create an expense flow variable to set and retrieve expense values throughout the flow.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Workflow Studio**, and select **Flows**.

2.  Under **Application**, select the vertical ellipsis to filter.

3.  Select and open the **Social Benefits – Benefit Summary Calculation – TEMPLATE** flow.

4.  Select the More actions icon \(**...**\), and then select **Copy flow**.

5.  In the **New flow name** field, enter a name that reflects the calculation for the product model or benefit.

    For example, for a nutrition assistance program, enter **Nutrition Assistance – Benefit Summary Calculation**.

6.  Select **Social Benefits Playbook** in the application dropdown.

7.  Select **Copy**.

    The flow is now copied. Next, create an expense flow variable to set and retrieve expense values throughout the flow.

8.  Select the **More actions** icon, then select **Flow Variables**.

9.  Select the plus icon.

10. On the **Flow Variables** form, fill in the fields.

    |Flow Variables form fields|Description|
    |--------------------------|-----------|
    |Label|expenseTotal|
    |Name|expensetotal|
    |Type|Floating Point Number|

11. Select **Save**.


## Result

The flow has been duplicated and configured.

## What to do next

Use the duplicated flow to develop the benefit summary for a social benefits program that will be shown to applicants and agents. For more information, see [Build a benefit summary for a social benefits program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-build-benefit-summary.md).

