---
title: Set the award dates and disbursement plan
description: Enter the award start and end dates and set the disbursement plan that decides which disbursements the award gets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-set-award-dates-plan.html
release: brazil
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [award dates, disbursement plan, regenerate disbursements]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set the award dates and disbursement plan

Enter the award start and end dates and set the disbursement plan that decides which disbursements the award gets.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

The award is in the **Draft** state. The grant program manager can regenerate disbursements only while the award is in **Draft**.

**Important:** Saving a changed plan deletes all of the award's Draft disbursements, including any that the grant program manager added with [Add a disbursement to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-disbursement.md), and generates new ones from the plan.

## Procedure

1.  Open the award, and then select the **Disbursement** tab.

2.  In the **Edit Disbursement Plan** card, select the **Plan type**. For a **Scheduled** plan, also select the **Disbursement schedule**, the **Fund distribution type** and, for Monthly or longer schedules, the **Due date \(per period\)**.

    For what each plan type generates, see [How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md).

3.  Enter the **Award start date** and **Award end date on the Details tab. The plan card shows them as read-only**.

    Both dates are required. The start date must fall within the grant program's start and end dates, and the end date must be after the start date. The grant program manager can't activate the award without them.

4.  Select **Save**.


## Result

The system regenerates the award's **Draft** disbursements from the plan. If the award isn't in **Draft**, the message `Disbursements can be regenerated only while the award is in Draft.` appears.

**Related topics**  


[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Add a disbursement to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-disbursement.md)

[How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

