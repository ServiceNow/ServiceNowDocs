---
title: View CI attribute descriptions on CI forms
description: ServiceNow Otto answers your questions on CI classes and attributes to help you work in CI forms, dashboards, home pages, and other views on the workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-ci-form-help.html
release: australia
product: Now Assist for Configuration Management Database \(CMDB\)
classification: now-assist-for-configuration-management-database-cmdb
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
breadcrumb: [ServiceNow Otto for Configuration Management Database \(CMDB\), Configuration Management Database \(CMDB\), Configuration Management, Extend ServiceNow AI Platform capabilities]
---

# View CI attribute descriptions on CI forms

ServiceNow Otto answers your questions on CI classes and attributes to help you work in CI forms, dashboards, home pages, and other views on the workspace.

## Before you begin

**Important:** Beginning with the December 2026 release, this generative AI skill is turned OFF by default.

You must activate the skill in **AI Skill Kit**. For instructions, see [Activate a skill in AI Skill Kit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-skill.md).

The Show contextual CI form help agentic workflow calls the skill. Activating the skill doesn't activate the workflow, so activate the workflow separately in AI Agent Studio. For steps, see [Activate an AI agent or agentic workflow in AI Agent Studio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/otto-cmdb-activate-agent-workflow.md).

After you upgrade, the skills, agents, and workflows that you haven't modified are inactive. Assets that you modified keep their current state.

Role required: cmdb\_inst\_admin

## About this task

This procedure describes how to dig deeply into the details of CI information on any form while creating, viewing, or updating a CI record. In addition, you can view the information while working in the Explore CI view, as described in [View CI details on the Explore CI view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-ci-form-help-explore.md).

## Procedure

1.  On any CI form \(while creating, viewing, or updating a CI record\) select the ServiceNow Otto icon \[Omitted image "icon-na-cmdb-ci-form.png"\] for a field.

    ServiceNow Otto displays the description of the attribute. In this example, while creating a CI record, the user views the description of the **MAC Address** attribute.

    \[Omitted image "na-cmdb-ci-form-context-ex.png"\] Alt text: Description of the CI attribute

2.  Select **Ask a follow-up** to learn more about the attribute.

    The ServiceNow Otto panel opens. Select one of the suggested questions or enter a different question about any field or section of the form. ServiceNow Otto responds to your follow-up question. For more information, see [Working in the ServiceNow Otto panel](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/now-assist-panel-overview.md).

3.  Provide feedback, copy the response text to the clipboard, or refresh the response.

<table id="choicetable_md1_nyf_xyb"><thead><tr><th align="left" id="d337157e189">

Option

</th><th align="left" id="d337157e192">

Procedure

</th></tr></thead><tbody><tr><td id="d337157e198">

**Provide feedback for the summary**

</td><td>

If you think that the response was helpful, select thumbs-up \[Omitted image "icon-thumbs-up.png"\]. If you think that it wasn’t helpful, select thumbs-down \[Omitted image "icon-thumbs-down.png"\].This feedback improves the agentic AI model and can help to improve the future versions of this skill. The system gathers the feedback on each generated response and stores it in the agentic AI logs \(sys\_generative\_ai\_log\_list.do\).

</td></tr><tr><td id="d337157e213">

**Copy the summary**

</td><td>

Select the copy to clipboard icon \[Omitted image "icon-clipboard.png"\] to use the response information for another purpose, such as pasting into an email.

</td></tr><tr><td id="d337157e224">

**Refresh the summary**

</td><td>

If you think that data might have changed after you viewed the response, select the redo icon \[Omitted image "icon-redo.png"\] to refresh the response information.

</td></tr></tbody>
</table>
**Related topics**  


[View CI details on the Explore CI view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/now-assist-for-configuration-management-database-cmdb/na-cmdb-skill-ci-form-help-explore.md)

