---
title: Select channels for an agentic workflow
description: In the guided setup for an agentic workflow, configure where users can engage with the agentic workflow.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/channels-access-aw-new.html
release: australia
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 1
breadcrumb: [Create an agentic workflow, AI Agent Studio, Enable AI experiences]
---

# Select channels for an agentic workflow

In the guided setup for an agentic workflow, configure where users can engage with the agentic workflow.

## Before you begin

Role required: sn\_aia.admin

## About this task

In this section of the agentic workflow guided setup, you configure where the agentic workflow can be invoked.

After access channels are selected, agentic workflow executions are available in the AI Workflows panel. See [In-product experience for agentic workflows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/in-product-agentic-ai.md).

## Procedure

1.  Choose whether to make the agentic workflow available in the **Otto panel** by turning the toggle on or off.

2.  To add UI actions, select **Create new** under **UI actions invoking this workflow**.

    A modal opens where you can configure the UI action.

3.  Configure the UI action in the modal.

    1.  Turn on **Active** to make the UI action available to users.

    2.  Enter a label for the UI action in the **UI action label** field.

    3.  Select the table from the **Table** dropdown where the UI action will appear.

    4.  Add conditions to filter under **Add conditions to filter**.

        You can build a filter by adding conditions that contain a field, operator, and value\(s\).

4.  Select **Save**.

    \[Omitted image "aw-setup-channels.png"\] Alt text: Agentic workflow setup channels and display configuration with the Otto panel and UI actions


## Result

You have completed the channels section of the guided setup for creating an agentic workflow.

If you added a UI action for your agentic workflow, but the UI action is not appearing on forms, ensure that the property **com.glide.agentic\_processes\_view.enabled** is set to `true`. For more information, see [Enable the in-product experience for agentic AI processes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/enable-inproduct-aia.md).

## What to do next

You can save the agentic workflow by selecting **Save**, and you can [test your agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/test-ai-asset-new.md) by selecting **Run test**.

