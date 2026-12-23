---
title: Legacy - Create and manage funnels
description: Use funnels to review the performance of your conversation flows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/create-manage-funnels.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-01-30"
reading_time_minutes: 1
keywords: [Legacy, Virtual Agent, create, manage, funnels, review, conversation, flows, filter, options]
breadcrumb: [Funnels tab, Legacy - Using the Conversational Analytics Dashboard, Legacy - Conversational Analytics Dashboard, Analyzing Virtual Agent performance, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Legacy - Create and manage funnels

Use funnels to review the performance of your conversation flows.

## Before you begin

Role required: chat\_analytics\_viewer, virtual\_agent\_admin, chat\_analytics\_admin, or admin

## About this task

You can create, edit, and delete funnels.

## Procedure

1.  Navigate to **All** &gt; **Conversational Analytics** &gt; **Dashboard**.

2.  Select the **Funnels** tab.

3.  Select **New funnel**.

    The Create a new funnel page appears.

4.  In the **Give this funnel a name** field, provide a meaningful and short name for the funnel.

    **Note:** Funnel names must be unique, so provide a different name for each funnel.

5.  To create steps for filtering the conversation flow, select **Add new step**.

    A funnel can contain up to 10 filtering steps. Each subsequent step further refines the results from the previous step. This type of cumulative filtering helps you easily narrow down on the data of interest in the conversation flow. For more information about the filtering options, see [Legacy - Filter options in funnels](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/filter-options-funnels.md).

6.  To define a step, select **or** and add an OR condition.

    If needed, you can do any of the following with your steps:

    -   To remove an OR condition, select the delete icon \[Omitted image "delete-icon.png"\] Alt text: Delete icon. next to it.
    -   To reset a step, select the delete icon next to it.
    -   To remove the step, select the delete icon again.
7.  Select **Create funnel**.

    The metrics for the conversation flow appear. You can select a date range in the **Start** and **End** fields for reviewing the metrics.

8.  To edit a funnel, select the funnel name on the Funnels page, and then select **Edit funnel**.

9.  To remove a funnel, select the funnel name on the Funnels page, and then select **Delete**.


**Parent Topic:**[Funnels tab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/funnels-tab.md)

