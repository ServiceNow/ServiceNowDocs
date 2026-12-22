---
title: Create an entity from a demand
description: Create an entity, such as a work item, from a demand so that you can track work on the demand.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/strategic-planning/create-artifact-from-demand-from-dw.html
release: australia
product: Strategic Planning
classification: strategic-planning
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 6
breadcrumb: [Manage demands, Use, Next Experience for Demand Management in Strategic Planning, Strategic Planning, Strategic Portfolio Management]
---

# Create an entity from a demand

Create an entity, such as a work item, from a demand so that you can track work on the demand.

## Before you begin

A demand must have been created. For more information, see [Create a demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/create-demand-from-dw.md).

The category and type of a demand and the applications you have installed determine the entity you can create from it. The following table lists the available entity types and the applications you must have installed to create them.

|Entity|Required application|
|------|--------------------|
|Project|Project Management \(com.snc.project\_management\_v3\)|
|Enhancement or defect|[Project Portfolio Suite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/ppm-collaboration/c_ProjectPortfolioSuite.md) and [Agile Development 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/agile-development/agile-landing-page.md)|
|Change|[Project Portfolio Suite](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/ppm-collaboration/c_ProjectPortfolioSuite.md)|
|Agile Development entities \(story or epic\)|[Agile Development 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/agile-development/agile-landing-page.md)|
|Enterprise Agile Planning \(EAP\) entities \(epic, feature, or capability\)|[Strategic Planning](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/alignment-planner-workspace-landing-page.md)|

Role required: it\_demand\_manager

**Note:**

-   The sn\_apw\_advanced.eap\_user role is required to convert a demand to EAP entities.
-   To convert a demand to an Agile Development story or epic, you must also have permission to create stories or epics.

## About this task

Conversion from a demand to a work item can happen at any state of the demand. To create an entity, you can also use the **Confirm details and convert to selected entity** Playbook activity. For more information, see [Use playbook for a demand](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/use-playbooks-in-dw.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Strategic Planning Workspace**.

2.  Select the Demands icon \[Omitted image "demands-icon.png"\].

3.  Open a demand from the **List** page.

4.  Select **Details** from the navigation menu.

5.  Verify that the values in the **Category** and **Type** fields are appropriate for the entity you want to create.

    The options in the Type list change according to the category that you select. For more information, see [Demand details form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/demand-form-dw.md).

    **Note:** The **Category** and **Type** fields are set to read only when an entity is created from a demand. If you delete the created entity, these fields are set to editable again.

6.  Select **Save**.

7.  Select the More Actions option.

8.  Select the appropriate option to create an entity.

    The work item can be created at any demand state, including Draft. This conversion is not restricted to support multiple types of governance processes.

    \[Omitted image "demand-create-entity.png"\] Alt text: Create Project selected in the More Actions menu.

    Options vary depending on the category and type of the demand.

<table id="choicetable_plg_zcm_plb"><thead><tr><th align="left" id="d247922e342">

Option

</th><th align="left" id="d247922e345">

Description

</th></tr></thead><tbody><tr><td id="d247922e351">

**Create Project**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **Project**. Creates a project that is associated with this demand. To create the project, you must have write access to the demand. The number of the project record is displayed in the **Project** field. Before you create the project, save your changes to the demand and make sure that the **Project calculation** field in the Preferences section has a value.

You can't create a project while the Financial Planning upgrade job is running.

If project currency is enabled or more than one project class exists, the **Create project** dialog opens. Select the project class if more than one exists, review the project currency, and select **OK**. If the demand has no project currency, the functional currency is used. This option isn't available after the project is created.

For more information, see [Data migrated from a demand to a created project](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/strategic-planning/data-migrated-from-demand-to-project-dw.md).

</td></tr><tr><td id="d247922e400">

**Create Enhancement**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **Enhancement**. Creates an enhancement associated with this demand. Use enhancements to request improvements or new capabilities for existing features or services, for example, a request to add new UI elements. The number of the enhancement record is displayed in the **Enhancement** field. To create the enhancement, you must have write access to the demand. This option isn't available after the enhancement is created.

</td></tr><tr><td id="d247922e424">

**Create Epic**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **Epic**. Creates an Agile Development 2.0 epic that is associated with this demand. A **Demand** reference field is created in the Agile Development 2.0 Epic form.

</td></tr><tr><td id="d247922e455">

**Create Story**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **Story**. Creates an Agile Development 2.0 story that is associated with this demand. A **Demand** reference field is created in the Agile Development 2.0 Story form.

</td></tr><tr><td id="d247922e489">

**Create EAP Epic**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **EAP Epic**. Creates an Enterprise Agile Planning \(EAP\) epic that is associated with this demand. A **Converted from** reference field is created in the EAP epic form.

</td></tr><tr><td id="d247922e527">

**Create EAP Feature**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **EAP Feature**. Creates an EAP feature that is associated with this demand. A **Converted from** reference field is created in the EAP feature form.

</td></tr><tr><td id="d247922e562">

**Create EAP Capability**

</td><td>

This option appears if the **Category** field is set to **Strategic** and the **Type** field is set to **EAP Capability**. Creates an EAP capability that is associated with this demand. A **Converted from** reference field is created in the EAP capability form.

</td></tr><tr><td id="d247922e595">

**Create Change**

</td><td>

This option appears if the **Category** field is set to **Operational** and the **Type** field is set to **Change**. Creates a change that is associated with this demand. The number of the change record is displayed in the **Change** field. To create the change, you must have write access to the demand. This option isn't available after the change is created.

</td></tr><tr><td id="d247922e619">

**Create Defect**

</td><td>

This option appears if the **Category** field is set to **Operational** and the **Type** field is set to **Defect**. Creates a defect that is associated with this demand. The number of the defect record is displayed in the **Defect** field. To create the defect, you must have write access to the demand. This option isn't available after the defect is created.

</td></tr></tbody>
</table>    **Note:** For EAP entities, select the team that you want the EAP entity to be assigned to, in the **Team** field in the **EAP Details** section in the demand form. This field is set to read-only once the entity is created.


## Result

After the entity is created from the demand and associated with it, the demand type and category can't be changed. This restriction applies because work items are already linked to the demand once the artifact is created.

Creating an enhancement, change, or defect sets the demand to the Approved state.

For EAP entities, the **Converted from** field on the entity form shows the demand that the entity was created from. This field is visible in the default view of the form.

