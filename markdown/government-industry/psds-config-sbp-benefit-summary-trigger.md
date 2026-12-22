---
title: Create the benefit summary trigger
description: Use reusable actions and flow variables to implement the benefit summary calculation. Configure the flow trigger conditions to match the eligibility criteria of the target social benefit program, and create an activity that initiates the flow when those conditions are met.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-benefit-summary-trigger.html
release: brazil
topic_type: task
last_updated: "2026-03-28"
reading_time_minutes: 1
breadcrumb: [Build benefit summary, Configure benefit summary, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create the benefit summary trigger

Use reusable actions and flow variables to implement the benefit summary calculation. Configure the flow trigger conditions to match the eligibility criteria of the target social benefit program, and create an activity that initiates the flow when those conditions are met.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **Workflow Studio** &gt; **Flows**, and select the newly-created benefit flow.

2.  Under **TRIGGER**, select **Social Benefit Case Updated where**.

3.  Change the condition for the **Product** field from **empty** to **is**.

4.  In the **Product** field, select the benefit program.

5.  Select **Done**.


