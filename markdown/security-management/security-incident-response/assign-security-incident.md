---
title: Assign Security Incidents
description: You can assign security incidents to another user or group. You can also assign security incidents to yourself from the list or from the security incident form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/assign-security-incident.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [List view in SIR Workspace, Explore, Security Incident Response Workspace, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Assign Security Incidents

You can assign security incidents to another user or group. You can also assign security incidents to yourself from the list or from the security incident form.

## Before you begin

Role required: sn\_si.basic

## Procedure

1.  Navigate to **Workspaces** &gt; **Security Incident Response Workspace**.

2.  Select the list \(\[Omitted image "listview-icon.png"\] Alt text: list icon\) icon.

3.  Select **Lists**.

4.  For example, go to **Security Incidents** &gt; **All Open**.

5.  Select one or more security incidents.

6.  Open the **Assign** menu and select **Assign**.

    To assign the security incidents to yourself, select the arrow next to **Assign**, and then select **Assign to me**.

    **Note:**

    When you assign a security incident to yourself:

    -   The security incident is reassigned to you if it is already assigned to another user.
    -   If the security incident has no assignment group and you belong to one security group, the assignment group is set to that group.
    -   If the security incident has no assignment group and you belong to more than one security group, a dialog box lists your security groups. Select a group, and then select **Assign**.
    -   If the security incident already has an assignment group, you must be a member of that group.
    -   If you don't belong to any security group, or you're not a member of the assignment group of the security incident, an error message appears.
7.  Fill the details such as Assignment group, Assigned to, and add Work notes if required.

    The incident will then be assigned to the user.

8.  Select **Save**.

    \[Omitted image "assign-security-incident.png"\] Alt text: Security incident- Assign


**Parent Topic:**[List view in SIR Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/setting-up-list-view-in-analyst-workspace.md)

**Related topics**  


[Personalize a list]()

[Apply quick filters on Security Incidents and Response Tasks lists]()

[Close multiple security incidents]()

[Assign Response Tasks]()

[Report Phish Email]()

[Working with quick filters]()

[Export Security Incidents or Response Tasks]()

[Manage Shift Handover records]()

