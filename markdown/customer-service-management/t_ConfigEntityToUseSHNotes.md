---
title: Configure a table to use special handling notes
description: Configure a table, such as the Case table, to use special handling notes and bring important information to the agent's attention.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/t\_ConfigEntityToUseSHNotes.html
release: brazil
topic_type: task
last_updated: "2026-12-11"
reading_time_minutes: 1
breadcrumb: [Configure special handling notes, Configure case management, Case management, Organize agent workspaces, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a table to use special handling notes

Configure a table, such as the Case table, to use special handling notes and bring important information to the agent's attention.

## Before you begin

Role required: csm\_guided\_setup\_user, sn\_shn.admin, or admin

## About this task

Configuring an entity to use special handling notes adds the following actions to the records in that table:

-   CRM Workspace: Adds the **Special Handling Notes** to the More Actions menu in the action bar.
-   UI16: Adds the **Create Special Handling Notes** link in the Related Links section.

## Procedure

1.  Navigate to **All** &gt; **Special Handling Notes** &gt; **Configuration**.

2.  Select **New**.

3.  Select a table in the **Table name** field.

4.  If desired, select one or more **Related Fields**.

    You can also display notes from related entities by including those fields in the configuration. For example, you can display notes for the account and contact associated with a customer service case by selecting the **Account** and **Contact** fields on the Case form.

5.  Select **Submit**.

    The configuration is added to the Special Handling Configuration list.


