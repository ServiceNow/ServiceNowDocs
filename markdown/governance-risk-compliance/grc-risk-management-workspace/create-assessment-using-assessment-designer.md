---
title: Create a risk assessment using the Risk Assessment Designer
description: Use the Risk Assessment Designer to create and edit metric types, assign different metric types to risks, and change scoring parameters. The Question Bank provides categorized questions so you don't have to build each questionnaire from scratch.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/grc-risk-management-workspace/create-assessment-using-assessment-designer.html
release: brazil
product: GRC: Risk Management Workspace
classification: grc-risk-management-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Assess risks, Use, Risk Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create a risk assessment using the Risk Assessment Designer

Use the Risk Assessment Designer to create and edit metric types, assign different metric types to risks, and change scoring parameters. The Question Bank provides categorized questions so you don't have to build each questionnaire from scratch.

## Before you begin

Role required: sn\_risk.asmt\_creator, sn\_risk.manager

## Procedure

1.  Navigate to **All** &gt; **Risk** &gt; **Administration** &gt; **Assessment Types**.

2.  Select **Risk Assessment Designer**.

    The designer contains the following elements:

    |Element|Description|
    |-------|-----------|
    |Controls|Supported question data types are available in the Controls palette. Drag a control onto the designer canvas to create a question of that type.|
    |Questions|A library of questions for various categories, so you don't have to build each questionnaire from scratch.|
    |Categories|New assessment open in the **Design** view. The questionnaire **Name** field appears before the first category in the canvas. An empty question field appears in the category container.|

3.  Enter a name in the **Name** field.

4.  Drag a control onto the designer canvas to create a question of that type.

    |Data type|Description|Scored|
    |---------|-----------|------|
    |Attachment|Question with a Manage Attachments icon that allows users to attach one or more files.|Y|
    |Boolean|Question with a check box or a **Yes/No** list for user responses.| |
    |Choice|List of predefined options. For more information, see the definition for **Choices**.|Y|
    |Date|Date field.|N|
    |Date/Time|Date and time field.|N|
    |Number|Number field with predefined minimum and maximum values. The default is 1-10.|N|
    |Percentage|Percentage field with a prescribed range.|N|
    |Scale|Predefined Likert scale. Answer options appear as radio buttons.|Y|
    |Numeric Scale|Selectable number scale. The default is 1-5. Answer options appear as radio buttons.|Y|
    |String|Single or multi-line text field.|N|
    |Template|List of templates that provide a predefined scale of options.|Y|
    |Reference|List of fields from a specified reference table. This data type does not support reference qualifiers.| |

    **Note:** Set the correct answer for the metric that you want to be scored. Scored metrics determine the compliance status of the risk.

5.  Select one of the following tabs to change the view in the canvas.

<table id="choicetable_lvf_45v_lz"><tbody><tr><td id="d322477e353">

**Controls**

</td><td>

Shows the controls palette, from which you drag a question type onto the canvas.

</td></tr><tr><td id="d322477e362">

**Questions**

</td><td>

Shows the library of questions for various categories.

</td></tr><tr><td id="d322477e371">

**Categories**

</td><td>

Shows the categories of the assessment on the canvas. This is the default view when you open the designer.

</td></tr></tbody>
</table>6.  Point to the menu icon in the upper right of the designer to select one of the following options.

<table id="choicetable_mvf_45v_lz"><tbody><tr><td id="d322477e390">

**Preview**

</td><td>

Display a preview of the assessment.

</td></tr><tr><td id="d322477e399">

**New Assessment**

</td><td>

Opens a fresh canvas for a new assessment.

</td></tr><tr><td id="d322477e408">

**Load Assessment**

</td><td>

Opens a list of existing assessments that you can select and edit.

</td></tr><tr><td id="d322477e417">

**Copy Assessment**

</td><td>

Creates a copy of an existing assessment.

</td></tr></tbody>
</table>    Unlike other types of assessments, risk assessments don't appear in the **Self-Service** &gt; **My assessments &amp; surveys** module, because hundreds of control attestations could be generated at once. Instead,risk assessments are shown as a list in the **Risk** &gt; **Risk Register** &gt; **My Assessments** and **Risk** &gt; **Risk Register** &gt; **All Assessments** module.


**Parent Topic:**[Assess risks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-risk-management-workspace/assess-risk-old-way.md)

