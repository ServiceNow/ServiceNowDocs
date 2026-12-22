---
title: Create a Custom Type Element
description: Create a list type element, which defines the related list elements more declaratively with filter options such as assignment groups and labels.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/create-a-custom-type-element.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create Report Subsection Element template, Configure Major Security Incident status reports, Manage MSIM status reports, Major Security Incident Management, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a Custom Type Element

Create a list type element, which defines the related list elements more declaratively with filter options such as assignment groups and labels.

## Before you begin

Role required: sn\_msi.workspace\_manager

## Procedure

1.  Navigate to **Major Security Incident Management** &gt; **MSI Administration** &gt; **Status Report Setup**.

    The MSI Status Report Setup page displays.

2.  In the Report Template section, select **Configure**.

3.  Open an existing report template and navigate to the respective Report sections list.

4.  In the Report sections list, open an existing Report section template.

5.  In the Report section template list, open an existing Report subsection template.

6.  Navigate to **Report subsection elements** &gt; **New**.

7.  Fill in the report subsection elements form with the required details as explained in [Create Report Subsection Element template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/create-report-subsection-element-template.md).

8.  Navigate to the Report Subsection element Type field, and select the **Custom** option.

    This displays the **Custom content** section.

9.  On the Custom content form, fill in the fields.

<table id="choicetable_dyq_gmn_ysb"><thead><tr><th align="left" id="d450258e150">

Field

</th><th align="left" id="d450258e153">

Description

</th></tr></thead><tbody><tr><td id="d450258e159">

**Dynamic content**

</td><td>

Enter the dynamic content such as the template scripts.

</td></tr><tr><td id="d450258e168">

**Run time configurable**

</td><td>

Select this check box if the custom element type is run time configurable.

</td></tr><tr><td id="d450258e177">

**Runtime config UX App Route**

</td><td>

Enter the Runtime configuration UX App Route value when a UIB page is created with the required configuration experience.**Note:** This field appears only when the **Run time configurable** option is selected.

</td></tr></tbody>
</table>
**Parent Topic:**[Create Report Subsection Element template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/create-report-subsection-element-template.md)

