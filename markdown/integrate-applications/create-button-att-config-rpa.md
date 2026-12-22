---
title: Invoke Embedded Task Automation via API in RPA Hub
description: Invoke an attended bot process \(attended automation\) from the UI experiences by creating an action.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/create-button-att-config-rpa.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Embedded Task Automation \(ETA\), Use, RPA Hub, Robotic Process Automation \(RPA\) Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Invoke Embedded Task Automation via API in RPA Hub

Invoke an attended bot process \(attended automation\) from the UI experiences by creating an action.

The limitation to trigger the attended bot process \(attended automation\) from other UI experiences such as playbook can be resolved by performing the following customisation. By default, the UI action is created for classic or workspace experience to trigger the attended bot process \(attended automation\) when attended configuration is activated.

To create a UI action or edit an existing one, see [Create a UI action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/t_EditingAUIAction.md).

In the corresponding action, verify that the action visibility is `new sn_rpa_fdn.RPAInstanceFormHooks().canTriggerAutomation(current,’<attended_config_sys_id>`.

Populate the &lt;`attended_config_sys_id`&gt; with the associated Attended Configuration Sys ID.​

The following code must be added to the **Script** section of the corresponding Action form:

```
var rpaFormHooks = new GlideAjax('sn_rpa_fdn.RPAInstanceFormHooks');​

rpaFormHooks.addParam('sysparm_name', 'generateRuntimeLaunchUrl');​

rpaFormHooks.addParam('attendedConfigId’, ‘<attended_config_sys_id>’);​

rpaFormHooks.addParam('recordId', g_form.getUniqueValue());​

rpaFormHooks.getXMLAnswer(function(response) {​

var result = JSON.parse(response);​

if (!result.error) ​

top.window.open(result.url);​

});​
```

**Parent Topic:**[Embedded Task Automation \(ETA\) in RPA Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/embedded-task-auto-rpa.md)

**Related topics**  


[Embedded Task Automation \(ETA\) in RPA Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/embedded-task-auto-rpa.md)

[Conditions for the visibility of UI action \(button\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/visibility-cond-button-rpa.md)

