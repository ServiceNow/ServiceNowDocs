---
title: Nurture a lead using the agentic workflow
description: Configure and test the Help nurture new leads agentic workflow in AI Agent Studio so that AI agents can engage with leads on behalf of sales agents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/nurture-lead-help-nurture-new-leads.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Help nurture new leads, Lead Management, Sales automation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Nurture a lead using the agentic workflow

Configure and test the Help nurture new leads agentic workflow in AI Agent Studio so that AI agents can engage with leads on behalf of sales agents.

## Before you begin

The Help nurture new leads agentic workflow must be activated before you complete this task. For more information, see [Activate the Help nurture new leads agentic workflow](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/activate-help-nurture-new-leads-workflow.md).

Role required: sn\_sales\_ai.admin

## Procedure

1.  Navigate to **All** &gt; **AI Agent Studio**.

2.  In the Describe and connect screen, review the information, make the necessary updates to adapt the use case to your requirements, and then select **Save and Continue**.

3.  In the Define trigger screen, activate the triggers that adapt to your requirements or create your own triggers, and then select **Save and Continue**.

4.  In the Select display screen, configure the display settings.

    1.  Select where you want the use case output to be displayed.

    2.  Use the arrow next to the display option to add roles that can access the use case.

        The sales\_agent role is the default role for the use case.

    3.  Select **Save and test**.


## Result

The agent executes the testing in AI Agent Studio for the use case. In the ServiceNow Otto panel, the agent receives a notification as soon as the interaction is generated, which enables them to follow the on-screen instructions and complete the task. For more information, see [Request the generative AI capabilities in Customer Service Management by using the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/request-gen-ai-capabilities-csm-now-assist-panel.md).

