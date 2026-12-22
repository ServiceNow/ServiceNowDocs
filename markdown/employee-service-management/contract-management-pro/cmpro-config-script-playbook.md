---
title: Add a script include method for the Playbook tab
description: Add a script include method that controls the Playbook tab visibility on the contract repository record by verifying plugin availability and applying conditional logic.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cmpro-config-script-playbook.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure the Playbook tab, Configure CM Pro for your workspace, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Add a script include method for the Playbook tab

Add a script include method that controls the **Playbook** tab visibility on the contract repository record by verifying plugin availability and applying conditional logic.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Script Includes**.

    The Script Includes table appears.

2.  In the **Name** column, search for the Script Include where you want to add the method.

3.  Open the Script Include record.

    \[Omitted image "cmpro-playbook-method.png"\] Alt text: Script include form to add the wrapper method

4.  In the **Script** box, add the following method.

    ```
    hidePlaybookTab(table, sysId) { 
                            var pMgr = new GlidePluginManager(); 
                            if (pMgr.isActive("com.sn_cm_gen_ai")) { 
                            return new sn_cm_gen_ai.ContractsMetadataExtractionHelper().hidePlaybookTab(table, sysId);  
                            }  
                            return true;  
                            },
    ```

    This method checks if the ServiceNow Otto for Contract Management Pro \(com.sn\_cm\_gen\_ai\) plugin is active. If the plugin is not active, it returns `true` hiding the tab by default.

5.  Select **Update**.


**Parent Topic:**[Configuring the Playbook tab on contract repository records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cmpro-config-playbook-tab.md)

