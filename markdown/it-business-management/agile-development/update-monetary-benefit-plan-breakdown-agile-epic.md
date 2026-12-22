---
title: Update a monetary benefit plan breakdown for an epic
description: Update a monetary benefit plan breakdown record that specifies the estimated and actual benefits, at a granular level, for specific fiscal periods.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/agile-development/update-monetary-benefit-plan-breakdown-agile-epic.html
release: brazil
product: Agile Development
classification: agile-development
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a monetary benefit plan for an epic, Create an epic in Agile Development 2.0, Managing your product development using Agile Development 2.0, Agile Development 2.0, Agile Development, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Update a monetary benefit plan breakdown for an epic

Update a monetary benefit plan breakdown record that specifies the estimated and actual benefits, at a granular level, for specific fiscal periods.

## Before you begin

Role required: scrum\_master, scrum\_product\_owner, or scrum\_admin

## Procedure

1.  Navigate to **All** &gt; **Agile Development** &gt; **Epics**.

2.  Open the required epic.

3.  Select **View** &gt; **Benefit** from the Additional actions menu \(\[Omitted image "hamburger-icon.png"\] Alt text: Hamburger icon\).

4.  Click the Monetary Benefit Plans related list.

5.  Open the required monetary benefit plan.

6.  In the Monetary Benefit Plan Breakdowns related list, click the information icon \(\[Omitted image "informationicon.png"\] Alt text: information icon\) for a monetary benefit plan breakdown.

7.  Click **Open Record**.

8.  On the Monetary Benefit Plan Breakdown form, view and update the enabled fields.

<table id="choicetable_os3_4p1_dcb"><thead><tr><th align="left" id="d259230e135">

Field

</th><th align="left" id="d259230e138">

Description

</th></tr></thead><tbody><tr><td id="d259230e144">

**Task**

</td><td>

Task to which the benefit plan breakdown belongs.

</td></tr><tr><td id="d259230e153">

**Portfolio**

</td><td>

Portfolio to which the benefit plan breakdown belongs.

</td></tr><tr><td id="d259230e162">

**Entered currency**

</td><td>

Currency specified in the benefit plan.

</td></tr><tr><td id="d259230e171">

**Exchange rate**

</td><td>

Rate in effect for the period corresponding to the benefit plan breakdown. When the period corresponding to the benefit plan break down has multiple rates, the rate in effect on the first date of that period is used. Exchange rate is used to convert the entered benefit into the functional benefit. It is obtained from the itfm\_fx\_rate \[budget\_reference\_rates\] table.

</td></tr><tr><td id="d259230e184">

**Actual benefit**

</td><td>

Actual benefit that is incurred from the epic.

</td></tr><tr><td id="d259230e193">

**Benefit plan**

</td><td>

Benefit plan to which the benefit plan breakdown belongs.

</td></tr><tr><td id="d259230e202">

**Fiscal period**

</td><td>

Fiscals generated at the period level. For information on periods, see [fiscal calendars](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/c_FiscalCalendar.md).

</td></tr><tr><td id="d259230e215">

**Entered benefit**

</td><td>

Benefit in entered currency.

</td></tr><tr><td id="d259230e224">

**Functional benefit**

</td><td>

Functional benefit obtained by multiplying the exchange rate with the entered benefit.

</td></tr><tr><td id="d259230e233">

**Exchange rate date**

</td><td>

First date of the fiscal period corresponding to the benefit plan breakdown.

</td></tr></tbody>
</table>9.  Click **Update**.


**Parent Topic:**[Create a monetary benefit plan for an epic](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/agile-development/create-monetary-benefit-plan-agile-epic.md)

