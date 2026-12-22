---
title: Create a Report Section Template
description: A report can further be divided into various sections. Use the Report section to break down the report into multiple sections and reorganize them in order.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/create-report-section-template.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Configure Major Security Incident status reports, Manage MSIM status reports, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a Report Section Template

A report can further be divided into various sections. Use the Report section to break down the report into multiple sections and reorganize them in order.

## Before you begin

Role required: sn\_msi.workspace\_manager

## Procedure

1.  Navigate to **Major Security Incident Management** &gt; **MSI Administration** &gt; **Status Report Setup**.

    The MSI Status Report Setup page displays.

2.  In the Report Template section, select **Configure**.

3.  Open an existing report template.

4.  Navigate to **Report sections** &gt; **New**.

    The new report section page displays.

    \[Omitted image "msim-status-section.png"\] Alt text: Sample Report section template \[Omitted image ""\] Alt text:

5.  On the Report section template form, fill in the fields.

<table id="choicetable_mmr_gym_ysb"><thead><tr><th align="left" id="d189251e129">

Field

</th><th align="left" id="d189251e132">

Description

</th></tr></thead><tbody><tr><td id="d189251e138">

**Name**

</td><td>

Name of the Report template section. For example, Summary.

</td></tr><tr><td id="d189251e147">

**Table**

</td><td>

Name of the report template table.

</td></tr><tr><td id="d189251e156">

**Active**

</td><td>

Select the check box to create a report section for the selected template in the MSIM workspace.**Note:** If the check box is unselected, the MSI Manager can’t create a report section for this template in the MSIM workspace.

</td></tr><tr><td id="d189251e168">

**MSI report template**

</td><td>

The MSI Report Template name for which the report is divided into sections.

</td></tr><tr><td id="d189251e178">

**Order**

</td><td>

The order in which the report sections will be rendered.

</td></tr><tr><td id="d189251e187">

**Icon**

</td><td>

Use the icon to display system icons in the report.

</td></tr><tr><td id="d189251e196">

**Hint**

</td><td>

Use the hint text to guide the report creation. Within the report, the hint text is displayed under the section title.

</td></tr><tr><td id="d189251e205">

**Editor - Body**

</td><td>

Define the template section body. You can define the section body by selecting the custom tokens or variables from the editor.

</td></tr></tbody>
</table>6.  Save and **Submit** the new report template section.


**Parent Topic:**[Configure Major Security Incident status reports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/manage-status-reports-for-major-security-incident-management.md)

**Related topics**  


[Create a Report Template]()

[Create a Report Subsection Template]()

[Create Report Subsection Element template]()

[Add system properties]()

