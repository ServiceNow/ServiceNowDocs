---
title: Fix SGC import set issues with the ServiceNow Otto SGC diagnosis skill
description: To reduce debugging and resolution time and effort, the Service Graph Connector diagnosis skill generates summaries of errors and recommendations for resolving processing errors with SGC import sets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/now-assist-for-configuration-management-database-cmdb/now-assist-sgc-diagnose.html
release: brazil
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Service Graph Connector, ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Fix SGC import set issues with the ServiceNow Otto SGC diagnosis skill

To reduce debugging and resolution time and effort, the Service Graph Connector diagnosis skill generates summaries of errors and recommendations for resolving processing errors with SGC import sets.

## Before you begin

Enable the Service Graph Connector diagnosis skill as described in [Configure the Service Graph Connector diagnosis skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown).

Role required: cmdb\_inst\_admin and now\_assist\_panel\_user

## About this task

This procedure describes how you can manually access the skill. In addition, any agentic workflow can use the skill.

When a ServiceNow Otto skill is enabled, the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] icon appears in the toolbar of the workspace. For more information, see [Working in the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-overview.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Graph Workspace** or **Workspaces** &gt; **CMDB Workspace**.

2.  Select the ServiceNow Otto icon \[Omitted image "icon-otto-outline-24.svg"\] to open the ServiceNow Otto panel and then select or enter **Diagnose a Service Graph Connector**.

    \[Omitted image "now-assist-sgc-diagnose.png"\] Alt text: Diagnose a Service Graph Connector in the ServiceNow Otto panel.

3.  Begin the diagnostic process by entering the connector name, specific data source, or import-set number of a Service Graph Connector.

    **Note:** If ServiceNow Otto doesn't recognize the entered text, it displays a list of the Service Graph Connectors installed on your instance by their discovery source names, such as `SG-Infoblox`. You can then select a connector for further diagnosis.

<table id="choicetable_x5w_r4d_zcc"><thead><tr><th align="left" id="d215343e210">

Option

</th><th align="left" id="d215343e213">

Description

</th></tr></thead><tbody><tr><td id="d215343e219">

**Connector name**

</td><td>

Service Graph Connector name to diagnose.The app displays the connector name in the discovery source format, such as `SG-Infoblox`. However, you can enter any text that is associated with the connector name, for example, `Service Graph Connector for AWS`, `AWS`, or `SG-AWS`.

After you enter a connector name, you can select a data source that is associated with the connector, followed by a failed import set that is associated with the data source. Based on the inputs, the latest failed import set number is displayed. Alternatively, you can select to view other failed import sets, if available. If no failed import sets are available, you can enter a different connector name, data source, or import set number.

\[Omitted image "now-assist-sgc-diagnose-connector.png"\] Alt text: Diagnosing a failed import set with a connector name.

</td></tr><tr><td id="d215343e253">

**Data source name**

</td><td>

Data source name for a connector to diagnose. For example, `SG-AWS-Organization`.After entering a data source that is associated with a connector, you can select a failed import set that is associated with the data source. Based on the inputs, the import set number that was last processed with errors is displayed. Alternatively, you can choose to view other failed import sets. If no failed import sets are available, you can select a different data source for the connector.

</td></tr><tr><td id="d215343e267">

**Import set**

</td><td>

Import set number to diagnose. For example, `ISET0010002`.After entering an import set number, you can view the error summary that is associated with that import set. If the import set was processed without errors, a message indicating no errors is displayed.

</td></tr></tbody>
</table>4.  Analyze other issues for the import set or other import set failures for the selected data source.

5.  If no other import set issues are observed within a data source, analyze a different data source for the connector.


## Result

Agentic AI triggers the diagnosis process for the failed import sets. The ServiceNow Otto panel includes two key sections: Issue and Diagnosis recommendation, focused on the latest issue. The recommendation for an issue is based on a knowledge article matched using AI Search. A link to the knowledge article is provided in the Source section for additional guidance.

For issues related to Identification and Reconciliation engine \(IRE\), the panel provides a detailed summary of errors, including import errors, flow errors, partial payloads, and incomplete payloads.

\[Omitted image "now-assist-sgc-diagnose-result.png"\] Alt text: Failed import set diagnosis result.

**Tip:** To restart the conversation, select the New chat icon \(\[Omitted image "na-panel-new-chat-icon.png"\]\). If you reset the conversation, the existing messages are deleted, and a new conversation is started. You won't be able to access the previous messages after you reset the conversation. To learn more about how to use the ServiceNow Otto panel, see [ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/now-assist-panel-overview.md).

## What to do next

You can hover over the diagnosis recommendation and select an option to provide feedback or copy the summary text to the clipboard.

<table id="table_g1q_hcy_x2c"><thead><tr><th>

Action

</th><th>

Procedure

</th></tr></thead><tbody><tr><td>

Provide feedback

</td><td>

If you think that the summary was helpful, select thumbs-up \[Omitted image "icon-thumbs-up.png"\]. If you think that the summary wasn’t helpful, select thumbs-down \[Omitted image "icon-thumbs-down.png"\].This feedback improves the agentic AI model and can help to improve the future versions of this skill. The system gathers the feedback on each generated summary and stores it in the agentic AI logs \(sys\_generative\_ai\_log\_list.do\).

</td></tr><tr><td>

Copy the summary

</td><td>

Select the copy to clipboard icon \[Omitted image "icon-clipboard.png"\] to use the content for another purpose, such as pasting into an email.

</td></tr></tbody>
</table>-   **[Configure the Service Graph Connector diagnosis skill](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown)**  
Review and configure the settings of the Service Graph Connector diagnosis skill.

**Parent Topic:**[AI assets for Service Graph Connectors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-sgc.md)

**Related topics**  


[CMDB Workspace store app](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/configuration-management-database-cmdb/cmdb-workspace.md)

[sg-workspace]

