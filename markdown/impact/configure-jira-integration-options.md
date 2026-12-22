---
title: Configure Jira integration
description: Configure Jira integration to create work items in a Jira space directly from Scan Engine finding records.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/configure-jira-integration-options.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 4
breadcrumb: [User story integration, Scan Engine integrations, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Configure Jira integration

Configure Jira integration to create work items in a Jira space directly from Scan Engine finding records.

## Before you begin

Role required: sn\_se.scan\_engine\_admin to configure the integration, sn\_se.scan\_engine\_user to create work items

## Procedure

1.  Configure the integration
2.  Gather the following required values from Atlassian.

    A Jira administrator must create a Jira service account, give it access to the space, and create an API token for it. All work items are created by this one shared service account, so users don't need their own Jira credentials.

<table id="table-jira-values"><thead><tr><th>

Jira

</th><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td rowspan="5">

[Service account](https://support.atlassian.com/user-management/docs/understand-service-accounts/)

</td><td>

Organization name

</td><td>

The first part of your Jira site address, without `.atlassian.net`. For example, `acme-team` for `acme-team.atlassian.net`.

 -   Use letters, numbers, and hyphens only.
-   To let users choose between several sites, separate them with commas.


</td></tr><tr><td>

Service account email

</td><td>

The auto-generated `@serviceaccount.atlassian.com` email address of the service account. To find it:

 1.  Go to [Atlassian Administration](https://admin.atlassian.com/) and select your organization.
2.  Select **Directory** from the left sidebar.
3.  Select **Service accounts**.
4.  Select the service account from the list to view its details.


</td></tr><tr><td>

API token

</td><td>

An API token for the service account. For details, see Manage API tokens for service accounts in Atlassian Administration.

 -   Tokens expire after 1 to 365 days.
-   Scan Engine accepts tokens up to 1469 characters.


</td></tr><tr><td>

API token expiration date

</td><td>

The date the API token expires, as shown when you create the token. Scan Engine warns 30 days before this date and stops creating work items after it.

</td></tr><tr><td>

Cloud ID

</td><td>

The cloud ID of your Jira site. Service account tokens work only through the Atlassian API gateway, `api.atlassian.com`, which needs the cloud ID.

 -   Open `https://<your-site>.atlassian.net/_edge/tenant_info` and copy the `cloudId` value.
-   Or see [Retrieve my Atlassian site's cloud ID](https://support.atlassian.com/jira/kb/retrieve-my-atlassian-sites-cloud-id/).


</td></tr><tr><td rowspan="2">

[Space](https://support.atlassian.com/jira-software-cloud/docs/what-is-a-jira-software-project/)

</td><td>

Space key

</td><td>

Unique key that identifies a space, formerly known as a project, for example, `SCRUM`. To let users choose between several spaces, separate the keys with commas.

</td></tr><tr><td>

Work item types

</td><td>

The Jira work item type to create, such as Epic, Bug, Feature, Story, or Task, or a custom work type created in Jira. Enter each name exactly as it appears in Jira. To let users choose between several types, separate them with commas.

</td></tr></tbody>
</table>3.  Navigate to **All** &gt; **Impact** &gt; **Configuration** &gt; **Scan Engine Properties** and select the **User Story Integration** properties tab.

    Use the instance where Scan Engine runs and the findings are generated. You enter the Jira service account credentials on this form. Jira integration does not use per-user basic auth profiles or My SN Instances records.

4.  Set **Integration** to `Jira`.

5.  Populate the following fields with the Jira values you gathered.

<table id="table-jira-field-mapping"><thead><tr><th>

Jira value

</th><th>

Scan Engine Properties field

</th><th>

Notes

</th><th>

Example

</th></tr></thead><tbody><tr><td>

Organization name

</td><td>

**Organization name**

</td><td>

Letters, numbers, and hyphens only. Separate several with commas.

</td><td>

`acme-team-1tghjqi`

</td></tr><tr><td>

Service account email

</td><td>

**Username**

</td><td>

The service account email, not the service account name.

</td><td>

`abraham-lincoln-leaf-asd-0wax@serviceaccount.atlassian.com`

</td></tr><tr><td>

API token

</td><td>

**API token**

</td><td>

Stored encrypted. Maximum 1469 characters. Visible only to users with `sn_se.scan_engine_admin`. The admin role alone can't enter or change the API token.

</td><td>

 

</td></tr><tr><td>

API token expiration date

</td><td>

**API token expires on**

</td><td>

Scan Engine warns 30 days before this date. After it, **Create Task** stops working until you enter a new token and date.

</td><td>

`2027-12-07`

</td></tr><tr><td>

Cloud ID

</td><td>

**Jira Cloud ID**

</td><td>

 

</td><td>

`8486883a-dc1d-bd33-2f69-b1b08b2e8073`

</td></tr><tr><td>

Space key

</td><td>

**Space key**

</td><td>

Separate several with commas.

</td><td>

`SCRUM`

</td></tr><tr><td>

Work item types

</td><td>

**Work type**

</td><td>

Separate several with commas. Spaces after commas are ignored.

</td><td>

-   `Story`
-   `Story,Bug,Feature`


</td></tr></tbody>
</table>    \[Omitted image "scan-engine-jira-properties-example.png"\] Alt text: User Story Integration tab of the Scan Engine Properties form with the Jira fields populated

6.  Select **Save** or **Update**.

    **Important:**

    If **Integration** was already set to `Jira` prior to Impact v 13.0.2, the service account fields start empty because per-user credentials can't be migrated. Until every mandatory Jira field has a value, the Properties form can't be saved, including changes to unrelated properties. Fill in all Jira fields first, or set **Integration** to another value until you're ready.

    The `SE migrate API token to encrypted field` fix script moves an old plaintext API token into the encrypted field. Rotate the token afterward.

7.  Create work items from the list view
8.  Navigate to **Scan Engine** &gt; **Findings** &gt; **Open Findings**.

9.  Select one or more findings and select **Create Task\(s\)**.

    If a mandatory property is empty or the API token has expired, a message names what to fix and the dialog does not open.

10. In the dialog, choose the site, space, and work type, and confirm.

    Each value appears as a choice when you configure several values for that property.

    The request is queued. After a short delay, each finding shows a **User story URL** that links to the new Jira work item, for example, `https://acme-team-1tghjqi.atlassian.net/browse/SCRUM-12`.

    \[Omitted image "scan-engine-findings-create-tasks.png"\] Alt text: Findings list view with the Create Task\(s\) button and User story URL links to Jira work items

11. Create a work item from a single finding
12. Navigate to **Scan Engine** &gt; **Findings** &gt; **Open Findings**.

13. Open a finding that has no **User story URL**.

    The **Create Task** button appears on the form only until a **User story URL** exists.

14. Select **Create Task** and complete the dialog as you would from the list view.

    \[Omitted image "scan-engine-finding-create-task.png"\] Alt text: Finding form with the Create Task button


-   **[Jira integration script leading practices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/jira-integration-script-best-practices.md)**  
The following leading practices are guidelines for creating Jira integration scripts.

**Parent Topic:**[User story integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/user-story-integration-properties.md)

