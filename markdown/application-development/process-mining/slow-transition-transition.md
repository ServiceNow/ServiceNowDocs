---
title: Configure slow duration on transitions
description: Configure a slow duration definition on a transition to view a pattern where a group of records take longer to transition between steps than the average duration of another group.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/process-mining/slow-transition-transition.html
release: brazil
product: Process Mining
classification: process-mining
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Setting Automated improvement opportunities, Setting improvement opportunities, Use, Process Mining, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Configure slow duration on transitions

Configure a slow duration definition on a transition to view a pattern where a group of records take longer to transition between steps than the average duration of another group.

## Before you begin

Role required: sn\_process\_mining\_analyst, sn\_process\_mining\_power\_user, or sn\_process\_mining\_admin

Slow duration on transitions display a group of records that have an unusual duration that's higher than the average duration of another group of records. This helps uncover slower progression for a significant group of records.

\[Omitted image "slow-duration-transition.png"\] Alt text: Slow duration \(Transition\)

## Procedure

1.  Navigate to Improvement opportunity definition page.

    For information about the Improvement opportunity definition page, see [Set improvement opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/improve-opportunities.md).

2.  Select **Create** on the Slow duration \(Transition\) card.

    For a particular type of automated finding, you can create a maximum of two automated findings.

3.  Provide details in the **Define** section.

<table id="table_gyh_kjk_wbc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Specify a name for your automated finding definition.

</td></tr><tr><td>

Pattern type

</td><td>

This field is auto-populated. The automated finding definition that you chose to create is displayed here.You can change it if necessary.

</td></tr><tr><td>

Field to detect the pattern on

</td><td>

Select any field from the table on which you want to detect this pattern. The entire finding definition works on this field.

</td></tr><tr><td>

Category

</td><td>

Specify a category to which the automated finding definition belongs. The available options are:-   Quality
-   Automation
-   Conformance
-   Performance


</td></tr><tr><td>

Active

</td><td>

Select the field if you want this finding definition to be active. By default, it’s selected.

</td></tr><tr><td>

Table

</td><td>

Displays the table name that you have selected. This field is non-editable.

</td></tr><tr><td>

Apply to process/project

</td><td>

Displays the table name that you have selected. This field is non-editable.

</td></tr><tr><td>

Impacted KPIs

</td><td>

Select the KPIs most likely impacted by the findings. Choosing the affected KPIs enables you to assess the business impact. You can view the KPI-related findings in the insights panel of the Process Mining workspace.

</td></tr></tbody>
</table>4.  Select **Configure**.

    The **Configure** tab is displayed.

5.  Fill the details on the form.

    Default values are provided. You can edit them if needed.

    \[Omitted image "slow-duration-transition-config.png"\] Alt text: Slow duration \(Transition\) Config tab

    According to the example, records that meet the following conditions are available as improvement opportunities in the Summary and insights page:

    -   The transition must have at least 50 occurrences.
    -   The transition must have at least 20 occurrences within the slow duration group.
    -   The transition must have at least 20 occurrences within the regular duration group.
    -   The minimum gap between the longest slow duration and the shortest regular duration must be 120 minutes.
    -   A maximum of 5 improvement opportunities will be generated in the Summary and insights page.
6.  Select **Save and exit**.


**Parent Topic:**[Setting Automated improvement opportunities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/process-mining/automated-findings.md)

