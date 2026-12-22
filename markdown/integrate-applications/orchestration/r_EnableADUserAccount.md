---
title: Enable AD User Account activity
description: The Enable AD User Account activity enables a Windows Active Directory user account, making it active.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/orchestration/r\_EnableADUserAccount.html
release: brazil
product: Orchestration
classification: orchestration
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Active Directory activity pack, Orchestration activity packs, Classic Orchestration, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Enable AD User Account activity

The Enable AD User Account activity enables a Windows Active Directory user account, making it active.

To access this activity in the Workflow Editor, select the **Custom** tab, and then navigate to **Custom Activities** &gt; **Active Directory**.

**Note:** This activity replaces an AD activity by the same name available in prior releases. If you have a workflow that uses the deprecated activity, your workflow will continue to work normally after upgrading to Instanbul. However, all new workflows must use the custom version of this activity, which was built with the [PowerShell activity designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/orchestration/c_PowershellActivityDesigner.md).

## Input variables

|Variable|Description|
|--------|-----------|
|User|The sAMAccountName of the Active Directory user account.|
|DomainController|IP address of the domain controller machine.|

## Output variables

|Variable|Description|
|--------|-----------|
|result|Either **success** or **failure**.|
|errorMessage|The **executionResult.errorMessages** from the [Activity designer parsing sources](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/orchestration/t_CreateAParsingRule.md).|

## Conditions

|Condition|Description|
|---------|-----------|
|Success|AD user account was successfully enabled.|
|Failure|An error occurred while attempting to enable the AD user account. Additional details may be available in the workflow log.|

**Parent Topic:**[Active Directory activity pack](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/orchestration/c_OrchActiveDirectoryActivities.md)

