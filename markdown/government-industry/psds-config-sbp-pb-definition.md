---
title: Duplicate and configure Social Benefits Playbook
description: Set up an end-to-end playbook, from intake on portal all the way to decision stage, using the default Social Benefits Playbook playbook as a template.Duplicate the out-of-the-box \(OOTB\) Social Benefits Playbook process to create a new instance of the playbook.Create a playbook record generator for the social benefit program so that the required records are created to trigger the playbook.Create a playbook content catalog item so that users can navigate to the social benefit program application from the service catalog on the Government Service Portal \(GSP\).Associate the service definition with the playbook record generator. Users can then navigate to the social benefit program application from the Government Service Portal \(GSP\) service catalog.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-sbp-pb-definition.html
release: brazil
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 5
breadcrumb: [Social Benefits Playbook, Playbooks and Solutions, Configure agent workspaces, Configure, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Duplicate and configure Social Benefits Playbook

Set up an end-to-end playbook, from intake on portal all the way to decision stage, using the default Social Benefits Playbook playbook as a template.

Social benefit applications often involve complex eligibility criteria and extensive documentation requirements, which can cause applicant errors and lengthen processing time. Agencies can use Playbooks and Playbooks-on-Portal to deliver a guided, end-to-end application process for the social benefit program that your agency offers.

As an admin, you have the option to duplicate the default \(OOTB\) Social Benefits Playbook process and reconfigure it to match your agency's needs. You may also use the default playbook without duplicating it. After duplicating the default playbook, you must:

-   Create a playbook record generator that creates the records required to trigger the playbook.
-   Create a playbook content item so that constituents can launch the playbook process from the Service Catalog on the Government Service Portal \(GSP\).

## Configure the Playbook Process for a social benefit program in Social Benefits Playbook

Duplicate the out-of-the-box \(OOTB\) Social Benefits Playbook process to create a new instance of the playbook.

### About this task

Create variant\(s\) of the default Social Benefits Playbook process, tailoring the default playbook flow to meet constituent needs. The first step is to duplicate the default playbook flow to create a new instance of the playbook.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **Process Automation** &gt; **Workflow Studio**.

    Workflow Studio opens in a new window.

2.  In the **Processes** list, select **Social Benefits Playbook**.

3.  Select the **More actions** menu \(**...**\), then select **Duplicate**.

4.  Update the Label field to the name of the Social Benefit program you are duplicating the playbook for.

    For example, for a Nutrition Assistance benefit program, enter **Nutrition Assistance**.

5.  In the **Description** field, enter a brief description of the benefit program to a brief description of the benefit program.

    For example, for a Nutrition Assistance benefit program, you may enter `Manage applications for the nutrition assistance benefit program`.

6.  Select **Duplicate**.

    A pop-up modal should confirm that the playbook was duplicated successfully.

7.  After the playbook has been created, select **Board view** to open a view of the Playbook’s stages and activities.

8.  Review the playbook’s stages and activities and make changes as needed.

    **Note:** By default, the Social Benefits Playbook packaged application has four stages: Intake, Review, Process, and Decision. All of the Intake activities are available for constituents to complete on the Government Service Portal.

9.  Select the More Actions icon next to each activity, then select **Configure subflow in Flow Designer**.

10. Review the subflows that power each activity, and make changes as needed.

    A subflow is a sequence of reusable actions and data inputs. Each default playbook activity in the Social Benefits Playbook Packaged Application has a default corresponding subflow.

11. Select **Activate** when you have made changes.


### Result

The duplicated playbook is now active.

## Configure the playbook record generator for a social benefit program in Social Benefits Playbook

Create a playbook record generator for the social benefit program so that the required records are created to trigger the playbook.

### About this task

Playbooks require a record to be created or updated before a process can start.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **Record Generators**.

2.  Select **New**.

3.  On the form, fill in the fields.

<table id="table_vjx_kcg_t3c"><thead><tr><th>

Record Generator form field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Table

</td><td>

Social Benefit Case

</td></tr><tr><td>

Process Definition

</td><td>

Enter the name of the social benefit program.For example, for a Nutrition Assistance benefit program, enter **Nutrition Assistance**.

</td></tr><tr><td>

Create Record Activity Name

</td><td>

Enter the desired name for the record activity.For example, to create a record generator for the eligibility questions that applicants will answer, enter `Answer Eligibility Questions`.

</td></tr><tr><td>

Create Record Form View

</td><td>

Enter `recordgenerator`.

</td></tr><tr><td>

Template Fields

</td><td>

Select **Product** in the first dropdown menu, then enter the name of the social benefit program in the second field.For example, for a Nutrition Assistance benefit program, enter **Nutrition Assistance**.

</td></tr><tr><td>

Template Fields: Service

</td><td>

Select **Service** in the first dropdown menu, then enter the service being provided for the social benefit program in the second field. For example, for a Nutrition Assistance benefit program, enter **Apply for Nutrition Assistance**.

</td></tr></tbody>
</table>4.  Select **Submit**.


### Result

A new record generator has been created and should appear in the Record Generators list.

## Create a catalog item for a social benefit program

Create a playbook content catalog item so that users can navigate to the social benefit program application from the service catalog on the Government Service Portal \(GSP\).

### About this task

Playbooks require a record to be created or updated before a process can start.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **Playbook Experience** &gt; **Playbook Content Items**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Playbook Content Item form field|Description|
    |--------------------------------|-----------|
    |Name| |
    |Catalogs| |
    |Category| |
    |Short Description| |
    |Table|Social Benefit Case|
    |Playbook Experience| |
    |Playbook Experience Record Generator|Enter `sn_gsm_social_benefits_case`.|
    |Portal Page| |
    |Title| |

4.  Select **Submit**.

5.  Select the newly created catalog content item.

6.  In the **Collection** section, search for and select **SNC External**, select **&gt;** to add it to the **Available For List**, then select **Save**.

7.  In the **Not Available For** related list, select **Edit**.

8.  In the **Not Available For List**, select **SNC External**, then select **&lt;**.

9.  Select **Save**.

10. Select **Update**.

11. Verify the content item on the portal:

    -   While logged in as System Administrator, add `/gsp` to the end of your instance URL to open the GSP portal.
    -   Select **Services**.
    -   Select **Social Benefits**.
    -   Verify that the playbook content item displays.

### Result

A catalog item has been created and can now be accessed by constituents using the Government Service Portal once it is published. To verify that the content item was created, navigate to the Government Service Portal and select **Services** &gt; **Social Benefits** and verify the playbook content item displays in the catalog.

### What to do next

Update the service definition for this playbook duplicate to include the record generator for this social benefit program by navigating to **All** &gt; **Customer Service** &gt; **Administration** &gt; **Service Definitions**, and entering `sn_gsm_social_benefits_case` in the record generator field. Select **Update**. For more information on how to create and update service definitions for social benefits, see [Configure a service definition for a Social Benefits service](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-sbp-service-definitions.md).

## Associate the record generator with the service definition

Associate the service definition with the playbook record generator. Users can then navigate to the social benefit program application from the Government Service Portal \(GSP\) service catalog.

### About this task

Playbooks require a record to be created or updated before a process can start.

### Before you begin

Role required: admin

### Procedure

1.  Navigate to **All** &gt; **Service Definitions**.

2.  Search for the associated service definition and select it.

3.  Select the search icon next to **Playbook record generator**.

4.  Select **sn\_gsm\_social\_benefits\_case**.

5.  Select **Update**.


### Result

The service definition uses the playbook record generator.

