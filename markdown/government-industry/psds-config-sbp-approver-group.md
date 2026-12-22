---
title: Configure approver groups for benefit eligibility determination in Social Benefits Playbook
description: Configure an approval group for the Propose Decision activity to route the constituent’s eligibility determination to the designated approvers for final approval.Create a scripted extension point implementation so that benefit decisions made in the Propose Decision activity can be routed to an approver group.Add users to approval group for the Propose Decision Activity in the Social Benefits Playbook.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-approver-group.html
release: brazil
topic_type: concept
last_updated: "2026-03-28"
reading_time_minutes: 2
breadcrumb: [Assign personas, roles, responsibilities, and groups, Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure approver groups for benefit eligibility determination in Social Benefits Playbook

Configure an approval group for the Propose Decision activity to route the constituent’s eligibility determination to the designated approvers for final approval.

At the Propose Decision Activity of the Social Benefits Playbook, a case agent must decide whether to grant or deny benefits. After the case agent makes a benefit decision in the Propose Decision activity of the Social Benefits Playbook, the case must be routed to the individuals in the approver group for review and approval. To route the decision to the designated group for final review and approval, create a scripted extension point that defines the approver group for this activity, then configure the approver group. After the case agent submits the decision, the case is routed to the approver group members for approval.

## Create a scripted extension point for an approver group

Create a scripted extension point implementation so that benefit decisions made in the Propose Decision activity can be routed to an approver group.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **Scripted Extension Points**.

2.  In the **API Name** column, select `sn_gsm_soc_bnfts.SocialBenefitsConfig`.

3.  Select the **Create implementation** related link.

    An alert banner that reads **New script include created and registered as an extension point instance** should appear.

4.  Select **Update**.


## Add users to an approver group

Add users to approval group for the Propose Decision Activity in the Social Benefits Playbook.

### Before you begin

Role required: admin

### About this task

**Note:** A user record must have already been created for the user\(s\) you want to add to the approval group.

### Procedure

1.  Navigate to **All** &gt; **System Security** &gt; **Groups**.

2.  Select the **Social Benefits – Propose Decision** group.

3.  Select the **Group Members** tab, then select **Edit**.

4.  Add the desired users to the Group Members list and select **Save**.

    Make sure a user record has been created within the organization; navigate to **All** &gt; **User Administration** &gt; **Users** to create a user record.

5.  Select **Update**.


### Result

An approval group has been created and can be used in the Propose Decision activity of the Social Benefits Playbook. You can edit this group at any time by removing or adding new users to the **Group Users** list.

### What to do next

Create a scripted extension point implementation so that benefit decisions made in the **Propose Decision** activity can be routed to the newly-created approval group.

