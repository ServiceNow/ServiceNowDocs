---
title: Security Incident Playbook
description: Invoke the security incident playbook flow automatically or manually.Use this section to add playbook manually.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/security-incident-playbook.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Use, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Security Incident Playbook

Invoke the security incident playbook flow automatically or manually.

A Playbook is visible only if at least one playbook is associated with a security incident. The playbook component works only for the Process Automation Designer \(PAD\) built processes and not for the flow designer-built flows. For the existing flow designer enabled flows, it will continue to work, and the activities will be continuing to be rendered as response tasks.

There are two ways of associating playbook with the security incident:

-   Automatically invoke playbook
-   Manually add playbook

## Invoke playbook automatically

For a Playbook to be invoked automatically, a process needs to be defined using **Process Automation Designer \(PAD\)**. When the trigger condition is met then automatically the playbook tab is rendered with the playbook activities being displayed.

## Add playbook manually

For a Playbook to be invoked manually, select **Add Playbook** in the security incident header. For more information, see [Add Playbook](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/security-incident-playbook.md)

**Note:** If there is already a playbook available then the new playbooks added will run in parallel to the existing playbooks.

-   Within the playbook, the analyst can filter the playbook cards by status.
-   The analyst can cancel a playbook by selecting it from the ellipse icon.
-   Within each activity, the analyst will be able to perform the actions defined within the activity cards such as Skip, Mark as complete, Cancel, or Orchestration actions such as Submit to sandbox, Search Emails and so on.
-   Each of these actions are defined within the activity definition, and the complete card visible is customizable at the time of building the activity definition itself.

**Note:** All the future activity definitions and the next steps to be performed are displayed with a lock icon and are in read-only mode to the user. The playbook display mode is controlled by a configuration as explained below.

1.  Navigate to **All** &gt; **Playbook Experiences**.
2.  In the Playbook Experiences page, select an **SIR Playbook Experience**.

    \[Omitted image "playbook-experience.png"\] Alt text: The Security Incident Playbook experience

    The **Playbook Experience SIR Playbook Experience** page is displayed.

    \[Omitted image "playbook-expereince-record.png"\] Alt text: Editing the SIR Playbook Experience record

3.  Select the **Configuration** record.
4.  In the Configuration tab, select the SIR Playbook Experience Configuration.

    \[Omitted image "playbook-config-record.png"\] Alt text: Edit the Playbook Configuration

5.  Navigate to the **Pending Item Visibility** field's drop down list, select the desired option and save the record. Choose from the following options:
    -   **Hide pending activities**: Select this option to hide the pending activities that you would like to see on the playbook section of the workspace.

        \[Omitted image "playbook-hide-pending-activities.png"\] Alt text: Hide pending activities in Phishing Manual playbook.

    -   **Show pending stages and activities**: Select this option to show pending stages and activities that you would like to see on the playbook section of the workspace.

        \[Omitted image "playbook-show-pending-stages.png"\] Alt text: Show pending stages and activities in Phishing Manual playbook

    -   **Hide pending activities and stages**: Select this option to hide pending activities and stages,that you would like to see on the playbook section of the workspace.

        \[Omitted image "playbook-hide-pending-activities-stages.png"\] Alt text: Hide pending activities and stages in Phishing Manual playbook

6.  On the Playbook section, use the filter option to filter the activities by Playbook card status \(activity definition\).

    \[Omitted image "playbook-card-status-filters.png"\] Alt text: Playbook card status


**Parent Topic:**[Using SIR Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/using-sir-workspace.md)

**Related topics**  


[Using ServiceNow Otto for Security Incident Response \(SIR\) generative AI skills]()

[Using agentic AI workflows]()

[Working with Security Incident Records]()

[Prerequisites for the Playbooks]()

[Rebuilding existing playbooks in Workflow Studio]()

[Activity Definitions]()

[Sample Playbooks for SIR Workspace]()

[Working with MSI Records]()

[Working with Form UI actions]()

[Security Incident Closure workflow]()

[Handle security incidents using Advanced Work Assignment]()

## Add Playbook

Use this section to add playbook manually.

### Before you begin

Role required: sn\_si.analyst

### Procedure

1.  Navigate to **Workspaces** &gt; **Security Incident Response Workspace**.

2.  Open an incident record.

3.  In the header, select **Add Playbook**.

    \[Omitted image "manually-invoke-playbook.png"\] Alt text: Add a playbook manually

    The **Add Playbook** dialogue box is displayed.

    \[Omitted image "manually-invoke-playbook1.png"\] Alt text: Add playbook

4.  Select the playbook template.

5.  Select **Add Playbook**.

    A confirmation message dialogue box is displayed for you to confirm.

6.  Select **Add Anyway**.

    \[Omitted image "addanyway-button.png"\] Alt text: Confirmation message

7.  The **Playbook** gets added next to the **Details** tab.

    \[Omitted image "playbook-attached.png"\] Alt text: Playbook confirmation message

8.  Select the **Playbook** tab.

    \[Omitted image "playbook-tasks.png"\] Alt text: Playbook activities

9.  Perform the series of activities as listed to move to the next level.

    **Note:** If a Security incident is associated with a playbook, until the associated playbook gets closed or cancelled the user can't again associate the same playbook to the same security incident.


