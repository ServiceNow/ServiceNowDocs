---
title: Configure Advanced Work Assignment for the CRM AI Specialist
description: Activate the assignment rules that route cases to CRM Case Management AI Specialist automatically, and the trigger flow that makes them start working.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/configure-advanced-work-assignment-for-the-crm-case-management-ai-specialist.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
keywords: [CRM Case Management AI Specialist, AI Specialist, agentic AI]
breadcrumb: [Configure, CRM Case Management AI Specialist, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Advanced Work Assignment for the CRM AI Specialist

Activate the assignment rules that route cases to CRM Case Management AI Specialist automatically, and the trigger flow that makes them start working.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Advanced Work Assignment** &gt; **Service Channels** &gt; **Case**.

2.  Select the **Active** check box if the channel is not active.

3.  In the related list, navigate to **Agent Capacity Override** &gt; **AI Specialists for Customer Service Management** and set **Capacity** to `1000`.

4.  Select the **Queues** tab.

5.  Select **CSM Priority 3 and 4 Cases Specialist Queue**.

6.  Select the **Active** check box.

7.  Adjust the values in **Work item routing condition** as needed.

8.  Select **Update**.

9.  Configure the trigger flow for the AI Specialist.

    **Warning:** Advanced Work Assignment assigns the case to the AI Specialist, but the trigger flow is what makes it start working. If you skip this step, the AI Specialist holds the assignment and never executes.


## What to do next

For information about creating assignment rules, see [Advanced Work Assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/awa-application-landing-page.md).

