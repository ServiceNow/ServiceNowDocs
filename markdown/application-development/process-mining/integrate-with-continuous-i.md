---
title: Integration with Continual Improvement Management
description: Integrating with the ServiceNow Continual Improvement Management application enables you to create a request once you have identified an improvement opportunity.Launch Process Mining from the CIM workbench to analyze the existing process and find new opportunities for improvement.Understand how you can create or track an improvement request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/integrate-with-continuous-i.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Integration, Activate, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Integration with Continual Improvement Management

Integrating with the ServiceNow® Continual Improvement Management application enables you to create a request once you have identified an improvement opportunity.

Integration with the ServiceNow® Continual Improvement Management \(CIM\) application enables you to request and view process improvement-related initiatives and add tasks to existing initiatives.

The Process Mining plugin \(com.sn\_po\) provides an integration between the Process Mining and Continual Improvement Management applications. Continual Improvement Management integrates with activation of the CIM \(com.sn\_cim\) plugin.

From Process Mining: When you create an improvement initiative from Process Mining, a reference to the project is added to the continual improvement record.

From Continual Improvement Management: Launch the Process Mining Analyst workbench from CIM.

## Roles

Integration with Continual Improvement Management doesn’t add any additional roles to the Process Mining roles. To enable Continual Improvement Management features, you must add the agent\_workspace\_user role to the users who need this capability.

**Parent Topic:**[Integrating Process Mining](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/integrating-process-mining.md)

**Related topics**  


[Example of Continual Improvement Management using Process Mining](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/integrate-with-continuous-i.md)

[Continual Improvement Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/cim-landing-page.md)

[Request Continual Improvement Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/request-cim.md)

## Launch Process Mining from CIM

Launch Process Mining from the CIM workbench to analyze the existing process and find new opportunities for improvement.

### Before you begin

Role required: improvement\_manager

Activate the Continual Improvement Management plugin \(com.sn\_cim\) and the Process Mining plugin \(com.sn\_po\).

### Procedure

1.  Navigate to the **Process Mining** workbench in any one of the following ways.

<table id="choicetable_ywf_lnh_nlb"><thead><tr><th align="left" id="d147364e231">

From where

</th><th align="left" id="d147364e234">

Steps

</th></tr></thead><tbody><tr><td id="d147364e240">

**Continual Improvement Workbench**

</td><td>

1.  Navigate to **Continual Improvement** &gt; **Workbench**.
2.  On the **Continual Improvement Workbench** page header, select **Go to****Process Mining**.
3.  Analyze the existing project or create a new Process Mining project definition for assessment.

**Note:** For more information, refer to [Create a project or template using Project Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/define-workflow-model.md).

</td></tr><tr><td id="d147364e291">

**Improvement Initiative**

</td><td>

1.  Navigate to **Continual Improvement** &gt; **All**.
2.  Open a record.
3.  Select the **Go to Process Mining** related links.


</td></tr></tbody>
</table>
## Example of Continual Improvement Management using Process Mining

Understand how you can create or track an improvement request.

As an improvement manager, you use your Continual Improvement Management Workbench dashboard daily to view operational work and initiatives in progress. You have an open initiative to optimize the incident process and reduce the mean time to resolve \(MTTR\).

From the initiative form, you select **Go to Process Mining**. The action navigates you to a generated project in the Process Mining Analyst workbench showing cases that were closed in the last three months.

