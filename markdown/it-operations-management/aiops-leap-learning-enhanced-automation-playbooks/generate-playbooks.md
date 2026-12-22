---
title: Generate LEAP playbooks
description: Create standard, dynamic, and automated playbooks using LEAP to promote fast incident resolution and response time.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/aiops-leap-learning-enhanced-automation-playbooks/generate-playbooks.html
release: brazil
product: AIOps LEAP \(Learning-Enhanced Automation Playbooks\)
classification: aiops-leap-learning-enhanced-automation-playbooks
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use, Learning Enhanced Automation Platform \(LEAP\), ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Generate LEAP playbooks

Create standard, dynamic, and automated playbooks using LEAP to promote fast incident resolution and response time.

## Before you begin

-   Workflow Studio must be installed
-   ServiceNow Otto for Creator must be installed and the Playbook generation skill must be enabled for the Creator.
-   LEAP must be activated. See [Activate LEAP](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/aiops-leap-learning-enhanced-automation-playbooks/activate-aiops-leap.md).

Role required: LEAP admin

## Procedure

1.  Select **Workspaces** &gt; **LEAP**.

2.  On the LEAP landing page, select the required automation opportunity to create a playbook.

    The playbook generation skill must be enabled from **AI Admin Hub** &gt; **AI Skills** &gt; **Creator** &gt; **Playbook generation**.

3.  If resolution steps are unavailable in the Overview section, select **Generate resolution steps**.

4.  Select one of the following options to create playbook.

<table id="choicetable_qgv_1wb_xhc"><thead><tr><th align="left" id="d873442e159">

UI option

</th><th align="left" id="d873442e162">

Steps

</th></tr></thead><tbody><tr><td id="d873442e168">

**Actions**

</td><td>

Select Actions button \[Omitted image "actions-icon.png"\], and select **Create Playbook**.

</td></tr><tr><td id="d873442e182">

**Ask Otto**

</td><td>

1.  Select \[Omitted image "Otto-01.svg"\] button.
2.  In the ServiceNow Otto panel, select **Create playbook**.


</td></tr></tbody>
</table>    \[Omitted image "create-leap-playbook-updated.png"\] Alt text: Create playbooks using Actions button Workflow Studio opens and the playbook generation process starts. The **Playbook name** and **directions** fields are pre-filled with the problem record title and the generated resolution steps.

    \[Omitted image "workflow-studio-for-playbooks.png"\] Alt text: LEAP playbook in Workflow studio


