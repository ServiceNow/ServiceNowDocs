---
title: Apply a custom table map using a business rule
description: Create a business rule to enable export from your new custom map configuration of an Agile Development 2.0 table to your Azure DevOps projects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-business-management/microsoft-azure-devops-integrations-comm/create-business-rule-to-apply-custom-table-map.html
release: zurich
product: Microsoft Azure DevOps Integrations Comm
classification: microsoft-azure-devops-integrations-comm
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Customizing your map configuration for Microsoft Azure DevOps integration, Setting up the integration between Microsoft Azure DevOps and Agile Development 2.0, Microsoft Azure DevOps Integration for Agile Development, Integrate, Agile Development 2.0, Strategic Portfolio Management]
---

# Apply a custom table map using a business rule

Create a business rule to enable export from your new custom map configuration of an Agile Development 2.0 table to your Azure DevOps projects.

## Before you begin

Create a Team Integration Settings record that associates an Azure DevOps team with the assignment group of the records that you want to export. See [Associate Azure DevOps projects with assignment groups in Agile Development 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/microsoft-azure-devops-integrations-comm/set-up-import-export-azure-agile.md).

If the assignment group has no Team Integration Settings record, the integration doesn't export new records and shows no error.

Role required: admin

## About this task

After you create a custom table map for an Azure DevOps process type, create a business rule to support export of information using this new table map to Azure DevOps.

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Business Rules**.

2.  From the list of available business rules, locate and open the Synch Story with Azure DevOps rule.

3.  From the context menu \(\[Omitted image "context-menu-icon.png"\] Alt text: context menu icon\), perform an Insert and Stay operation on this business rule.

    If you have not enabled the **Insert and Stay** action in your ServiceNow instance, see [Allow insert options on records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-administration/advanced-form-administration.md).

4.  On the business rule form, edit the following fields.

<table id="table_hpg_yjj_hmb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique name for the business rule. For example, if your new table map is to map defects, name this rule as Sync Defect with Azure DevOps.

</td></tr><tr><td>

Table

</td><td>

Select the table in Agile Development 2.0 for which you've created the custom map.For example, Defect \[rm\_defect\].

</td></tr></tbody>
</table>5.  Click **Update**.


**Parent Topic:**[Customizing your map configuration for Microsoft Azure DevOps integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-business-management/microsoft-azure-devops-integrations-comm/customizing-map-config-agile-azure.md)

