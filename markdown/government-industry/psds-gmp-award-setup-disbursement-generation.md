---
title: How disbursements are generated from the award setup
description: The disbursement plan on a grant program generates placeholder disbursements. The system uses them as the disbursement template for each award when it creates the award, and the award generates its own dated disbursements later.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-award-setup-disbursement-generation.html
release: brazil
topic_type: concept
last_updated: "2026-11-03"
reading_time_minutes: 6
keywords: [disbursement generation, placeholder disbursement, disbursement plan, award setup]
breadcrumb: [Award setup, Configure the award: Award setup tab, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# How disbursements are generated from the award setup

The disbursement plan on a grant program generates placeholder disbursements. The system uses them as the disbursement template for each award when it creates the award, and the award generates its own dated disbursements later.

## On the grant program

When the grant program manager saves the disbursement plan on the **Award setup** tab, the system creates the plan's placeholder disbursements in a task plan template on the program. If the program has none yet, the system creates the template. If the template already has placeholders, the system deletes all of them, including the ones that the grant program manager edited or added, and then generates new ones.

## What each plan type generates

|Plan type|Placeholder disbursements|
|---------|-------------------------|
|Reimbursement|None.|
|Scheduled|The number in **Disbursements to generate**. With **Equal** distribution, each gets an equal percentage, rounded to two decimal places. The leftover hundredths go one each to the last disbursements so the total is exactly 100%. With **Custom** distribution, the percentages are blank for the grant program manager to enter.|
|Lump sum|One, at 100%.|
|Custom|None.|

Each placeholder has a name, for example **Disbursement 1** and a percentage, but no dates. Dates and the schedule frequency aren't known until an award exists.

## On an award

When the system creates an award from a program that has a disbursement task plan template, the award gets the program's placeholders as Draft disbursements, with their deliverables. The award's dated schedule is generated only when the disbursement plan is saved on the award. It calculates the amount of each disbursement as the placeholder's percentage of the award's allocated award amount. The award also takes the program's plan type and fund distribution type.

The award then has its own disbursement plan, with its own dates and schedule. For the plan fields on the award, see [Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md). For who owns each disbursement as it changes state, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

Changes to the program's placeholders after the system creates an award don't change the award's disbursements.

## What each plan type generates on an award

|Plan type|Disbursements generated|
|---------|-----------------------|
|**Reimbursement**|None. Disbursements appear as reimbursement requests come in.|
|**Scheduled**|One for each period in the schedule. None when the **Disbursement schedule** is **Ad-hoc**. With a Custom fund distribution, the generated disbursements have no amounts, so enter each one.|
|**Lump sum**|One for 100% of the funds, due on the award's end date.|
|**Custom**|None. The grant program manager adds each one.|

For a plan that generates none, regenerating only deletes the award's disbursements that are in the **Draft** state, including Draft disbursements that someone added by hand.

## How due dates are set on an award for Scheduled disbursements

For a **Scheduled** plan, the system splits the award period, from the award start date to the award end date, into periods. The **Disbursement schedule** that the grant program manager selects sets the length of each period, and the system creates one disbursement for each period.

|Disbursement schedule|Period length|
|---------------------|-------------|
|**Weekly**|1 week|
|**Monthly**|1 month|
|**Quarterly**|3 months|
|**Bi-Annually**|6 months|
|**Annually**|12 months|
|**Ad-hoc**|No periods. Nothing is generated.|

Each disbursement is due at the end of the day on its due date.

For a **Weekly** schedule, each period is seven days long and starts on the award start date. The disbursement is due on the last day of the period.

For a **Monthly**, **Quarterly**, **Bi-Annually**, or **Annually** schedule, the due date falls in the last month of each period. The **Due date \(per period\)** field sets the day of that month. For example, for a **Quarterly** schedule that starts in January with a due date of 15, the first disbursement is due on 15 March and the next on 15 June. If the due date is 31, each disbursement is due on the last day of its period.

**Note:** If a month is shorter than the due date, the disbursement is due on the last day of that month. For example, a due date of 31 falls on 30 April. For a Monthly schedule, if the due date in the first month is earlier than the award start date, the first disbursement is due on that day in the next month. For example, if the award starts on 20 January and the due date is 15, the first disbursement is due on 15 February.

No disbursement is due after the award end date. If the last part of the award period is shorter than one full period, the system doesn't create a disbursement for it.

The **Due date \(per period\)** field applies only when the **Plan type** is **Scheduled** and the **Disbursement schedule** is **Monthly**, **Quarterly**, **Bi-Annually**, or **Annually**. It doesn't appear for a **Weekly** or **Ad-hoc** schedule, or for any other plan type. An **Ad-hoc** schedule creates no disbursements and has no **Fund distribution type**.

Generated disbursements start in the **Draft** state. For the disbursement states, see [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

## Regenerating the schedule on an award

The grant program manager can regenerate the disbursements on an award only while the award is in the **Draft** state. Regenerating deletes the award's disbursements that are in the **Draft** state, including ones added by hand, and then generates new ones from the award's current settings. Disbursements in any other state aren't deleted. If the award isn't in the **Draft** state, the system doesn't regenerate the schedule.

For when the grant program manager can edit the disbursement plan and disbursements on an award, see Record editability in [Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md).

**Related topics**  


[Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md)

[Edit the disbursement schedule for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-schedule.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md)

