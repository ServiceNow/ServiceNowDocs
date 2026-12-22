---
title: Configure L1 IT Service Desk AI Specialist tasks
description: Select tasks that the L1 IT Service Desk AI Specialist is capable of.Settings that control how the L1 IT Service Desk AI Specialist classifies, triages, investigates, responds to, and reassigns incidents.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.html
release: australia
topic_type: task
last_updated: "2026-10-01"
reading_time_minutes: 10
breadcrumb: [Configure, L1 IT Service Desk AI Specialist, IT Service Management]
---

# Configure L1 IT Service Desk AI Specialist tasks

Select tasks that the L1 IT Service Desk AI Specialist is capable of.

## Before you begin

Role required: sn\_sow\_itsm\_common.sn\_service\_desk\_manager or admin

Some settings in the Data sources, Skills, Fallback, and Advanced sections require the admin role. See the step 3 note.

## Procedure

1.  Navigate to **All** &gt; **Service Operations Workspace**.

2.  On the Homepage, in the **L1 Service Desk AI Specialist** card, select **View details**.

    The L1 IT Service Desk AI Specialist setup page displays sections that you can select to review and configure the details: Profile, Settings, Test, Performance, and Activity.

3.  Select **Settings** to review or configure how the L1 IT Service Desk AI Specialist makes decisions, acts, and interacts with workflow.

    **Note:** The following settings require the admin role:

    -   **Classification search source**
    -   **Research search source**
    -   **Share self-service instructions**
    -   **Replies before reassigning**
    -   **Default routing decision**
    -   **Map AI specialist states to record states**
    -   **Requester reference portal**
    1.  Configure the Data sources section, which changes the information the L1 IT Service Desk AI Specialist uses to analyze incidents and to find similar records and solutions.

        See [Data sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md) to learn more about the fields in this section.

    2.  Configure the Skills section, which changes the actions the L1 IT Service Desk AI Specialist takes, such as predicting fields, reassigning across groups, creating knowledge feedback tasks, and submitting catalog requests.

        See [Skills](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md) to learn more about the fields in this section.

    3.  Configure the Fallback section, which changes where the L1 IT Service Desk AI Specialist sends unresolved incidents and when it falls back to a human.

        See [Fallback](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md) to learn more about the fields in this section.

    4.  Configure the Communication style section, which changes how the L1 IT Service Desk AI Specialist communicates with requesters.

        See [Communication style](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md) to learn more about the fields in this section.

    5.  Configure the Advanced section, which changes routing defaults, state mappings, and other behavior that most admins don't need to adjust.

        See [Advanced](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md) to learn more about the fields in this section.

4.  Select **Save** to save your changes.

    You can make additional changes to your L1 IT Service Desk AI Specialist before selecting save. Changing tabs in the L1 IT Service Desk AI Specialist guided setup won't lose your changes.

    However, if you don't select **Save** before navigating to a new page or closing the browser, your changes are lost.


## L1 IT Service Desk AI Specialist task setting fields

Settings that control how the L1 IT Service Desk AI Specialist classifies, triages, investigates, responds to, and reassigns incidents.

### Data sources

Configure the information the L1 IT Service Desk AI Specialist uses to analyze incidents and to find similar records and solutions.

<table id="table_ds_ep1223352"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Input fields**

</td><td>

Selects the record fields the L1 IT Service Desk AI Specialist uses to analyze next steps.

</td></tr><tr><td>

**Classification search source**

</td><td>

Selects the AI Search profile used to fetch similar records.Only users with the admin role can change this setting.

</td></tr><tr><td>

**Research search source**

</td><td>

Selects a search profile that defines how the L1 IT Service Desk AI Specialist retrieves knowledge articles for investigation and resolution. AI search profiles can include sources such as knowledge articles, ServiceNow documentation, or specific tables. Select at least one search profile.**Note:** To ensure that the L1 IT Service Desk AI Specialist can search a table from your instance, grant read access to the sn\_itsm\_l1\_ais.l1\_worker role. Without access, it can't search that table.

Only users with the admin role can change this setting.

</td></tr></tbody>
</table>[Return to top](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md)

### Skills

Configure the actions the L1 IT Service Desk AI Specialist takes on an incident.

<table id="table_sk_ep1223352"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Fields to predict**

</td><td>

Selects the fields the L1 IT Service Desk AI Specialist classifies when they are empty.Available fields are Category, Subcategory, Service, Service offering, and Configuration item. You can also select custom choice and reference fields on the Incident and Task tables. The list doesn't include these fields: `assignment_group`, `assigned_to`, `state`, `incident_state`, `hold_reason`, `close_code`, `caller_id`, `opened_by`, `resolved_by`, `closed_by`, `parent`, `rfc`, `reopened_by`, and fields with `sys_` in the name.

For custom choice fields, the L1 IT Service Desk AI Specialist selects from the field's active choices in the session language, or in English if the choices aren't available in that language. It skips a dependent field unless its parent field is selected or already has a value. It doesn't write to fields that the incident doesn't allow it to update. It saves built-in and custom field values in one update with one work note.

For more information, see [Incident service and category prediction](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/inc-prediction-l1-sd-ai-spec.md).

</td></tr><tr><td>

**Override existing field values with predictions**

</td><td>

Controls whether AI predictions from similar records can override existing field values on the incident.When on, predictions can override existing values.

When off, predictions only fill empty fields. This setting also applies to custom fields that you select in **Fields to predict**.

</td></tr><tr><td>

**Cross-group reassignment**

</td><td>

Controls how the L1 IT Service Desk AI Specialist handles an incident when a different assignment group consistently resolves similar resolved incidents. Service desk managers can edit this setting.-   **Off**: No action. This is the default.
-   **Supervised**: Posts a recommendation and unassigns the L1 IT Service Desk AI Specialist. The assignment group is never changed.
-   **Autonomous**: Reassigns the incident autonomously. It sets the assignment group to the recommended group, adds a work note that explains why, and unassigns the L1 IT Service Desk AI Specialist. It doesn't use the **Fall back to** setting.

For more information, see [Cross-group reassignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/cross-group-reassignment-l1-sd-ai-spec.md).

</td></tr><tr><td>

**Cross-group confidence threshold**

</td><td>

Sets the confidence the L1 IT Service Desk AI Specialist must reach before it acts on a cross-group recommendation. The default is 0.6.

</td></tr><tr><td>

**Create knowledge feedback tasks**

</td><td>

Controls whether the L1 IT Service Desk AI Specialist creates a KB Feedback Task \(KFT\) for `solution_proposed` resolutions that reference no existing KB article.When on, it creates the KFT automatically, which surfaces knowledge gaps for content authors to address.

</td></tr><tr><td>

**Submit catalog requests**

</td><td>

Controls whether the L1 IT Service Desk AI Specialist submits the catalog request on the employee's behalf when it has filled all required variables.When on: If there are no required variables, it submits the catalog request automatically. If there are required variables and the L1 IT Service Desk AI Specialist can fetch the information, it fills in those variables. If it can't fetch the information, it contacts the employee, for as many replies as the **Replies before reassigning** setting allows. If it still doesn't have enough information, it creates a draft and routes it to the employee to complete.

When off: the L1 IT Service Desk AI Specialist sends the employee a link to the catalog item to create a request manually.

If the requester portal is an AIUX experience, the L1 IT Service Desk AI Specialist doesn't create a draft or ask follow-up questions on the incident. When auto-submit is on, it fills the variables once and submits the request if it filled every required variable. Otherwise, and when auto-submit is off, it sends the employee a link to the catalog item.

</td></tr><tr><td>

**Share self-service instructions**

</td><td>

Determines how autonomously the L1 IT Service Desk AI Specialist acts. -   **Autonomous**: Marks a ticket as resolved after it sends the resolution steps.
-   **Supervised**: Requires a human to accept its resolution proposal.

Only users with the admin role can change this setting.

</td></tr><tr><td>

**Routing criteria**

</td><td>

Adds criteria that determine which records the L1 IT Service Desk AI Specialist handles. Attempt resolution: When an incident matches one of these criteria, the L1 IT Service Desk AI Specialist attempts resolution. Reassign: When an incident matches one of these criteria, the incident is reassigned.For information about adding, editing, and deleting routing criteria, see [Configure routing criteria](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-routing-criteria-l1-sd-ai-spec-sow.md).

</td></tr></tbody>
</table>[Return to top](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md)

### Fallback

Configure where the L1 IT Service Desk AI Specialist sends unresolved incidents and when it falls back to a human.

|Field|Description|
|-----|-----------|
|**Fall back to**|Selects the assignment group or specific person to reassign the ticket to after the L1 IT Service Desk AI Specialist reviews it and chooses to reassign it.|

<table id="table_fb2_ep1223352"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Reassign on requester reply to a proposed solution**

</td><td>

Controls whether the ticket goes to a human agent when the requester replies to a proposed solution. When on, the reply sends the ticket to a human. When off, the L1 IT Service Desk AI Specialist keeps replying, up to the limit. If you select Dynamic mode for Reassign to human, the L1 IT Service Desk AI Specialist uses your instruction to write the reassignment message instead of posting a generic template.

</td></tr><tr><td>

**Replies before reassigning**

</td><td>

Sets how many requester replies the L1 IT Service Desk AI Specialist answers before reassigning the incident to a human fulfiller. This setting appears only when **Reassign on requester reply to a proposed solution** is on. The default is 10. Catalog questions use this setting too. Enter a number greater than zero.Only users with the admin role can change this setting.

</td></tr></tbody>
</table>A run that has not progressed for three times the `sn_ztsd.stuck_case_threshold` system property \(60 minutes by default, so 180 minutes\) is treated as stuck.

[Return to top](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md)

### Communication style

Configure how the L1 IT Service Desk AI Specialist communicates to keep requesters informed through communication channels.

<table id="table_cs_ep1223352"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Inbound channels** and **Outbound channels**

</td><td>

The L1 IT Service Desk AI Specialist receives and sends messages through incident comments \(activity stream\). These settings are fixed and you can't change them.

</td></tr><tr><td>

**Response templates**

</td><td>

Sets how the L1 IT Service Desk AI Specialist writes its message for each of three states: Follow up, Propose a solution, and Reassign to human. For each state, select **Dynamic** or **Template** authoring mode. The selector is independent per response type, and switching modes doesn't delete content saved in the other mode. **Template**: Defines the message the L1 IT Service Desk AI Specialist sends to the requester. Use the editor to add formatting such as bold text, tables, links, and bullets. **Dynamic**: The L1 IT Service Desk AI Specialist composes the full customer-facing message, using the instruction as additional grounding alongside its existing prompting. No placeholder substitution occurs in this mode. The three default response templates start in Dynamic mode, and you can switch any of them to Template.Catalog question messages aren't configured here. See [Catalog auto submission](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/catalog-variable-collection-slot-fill-l1-sd-ai-spec.md).

</td></tr></tbody>
</table>[Return to top](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md)

### Advanced

Review settings that change default behavior. Change these settings only when you need to.

<table id="table_adv_ep1223352"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

**Default routing decision**

</td><td>

Defines the routing decision the L1 IT Service Desk AI Specialist falls back to when no routing decision criteria match.-   Attempt resolution: it will attempt to resolve the incident.
-   Reassign: it will reassign the incident.

Attempt resolution is the default.

Only users with the admin role can change this setting.

</td></tr><tr><td>

**Map AI specialist states to record states**

</td><td>

Maps the states of the L1 IT Service Desk AI Specialist execution to the states of the incident record.For example, you can map the L1 IT Service Desk AI Specialist **Awaiting info** state to the incident **On Hold** state.

If you customized state values for your Incident table, you can map them to the L1 IT Service Desk AI Specialist states here.

Only users with the admin role can change this setting.

</td></tr><tr><td>

**Requester reference portal**

</td><td>

Selects the portal that opens when a requester selects a knowledge article or catalog item link in the L1 IT Service Desk AI Specialist responses. The L1 IT Service Desk AI Specialist uses your instance's default portal unless you select another. You can select a Service Portal or an AIUX experience. Only users with the admin role can view and change this setting. If the portal you select is inactive or deleted, it uses the default portal. If the instance also has no active default portal, links open in the platform view. This setting also applies to links to requests and requested items. Links in work notes aren't affected and open in the platform view.

</td></tr><tr><td>

**Internal communication when confidence is low**

</td><td>

Controls whether the L1 IT Service Desk AI Specialist also adds its response as a work note, so fulfillers can see its reasoning.When on, it adds the work note. This setting is on by default.

In Supervised mode, this work note is how the fulfiller sees the proposed solution in the incident journal.

</td></tr></tbody>
</table>[Return to top](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-service-management/config-tasks-l1-sd-ai-spec-sow.md)

