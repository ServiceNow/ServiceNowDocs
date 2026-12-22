---
title: Configure the disbursement plan for a grant program
description: Define the disbursement plan that awards of a grant program start with. Disbursement planning defines how and when the agency releases funds for an award. The grant program manager defines the plan once for the grant program, and it acts as the disbursement template that each award created from the program starts from. On each award, the grant program manager then sets the schedule, adjusts the amounts, and links disbursements to milestones. Saving the plan generates the disbursement schedule.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-config-gmp-award-setup-disbursement-plan.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 5
keywords: [disbursement plan, plan type, disbursement schedule, award setup, award management]
breadcrumb: [Award setup, Configure the award: Award setup tab, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure the disbursement plan for a grant program

Define the disbursement plan that awards of a grant program start with. Disbursement planning defines how and when the agency releases funds for an award. The grant program manager defines the plan once for the grant program, and it acts as the disbursement template that each award created from the program starts from. On each award, the grant program manager then sets the schedule, adjusts the amounts, and links disbursements to milestones. Saving the plan generates the disbursement schedule.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

## About this task

Define the shape of the plan: the plan type, how many placeholder disbursements to create, and how funds are split between them. The grant program manager sets the dates and the schedule frequency on each award. For how the system generates placeholders and award disbursements, see [How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md).

The plan that the grant program manager defines here is a template. Each award gets its own copy of the plan, which the grant program manager can change while the award is in **Draft**. See [Set the award dates and disbursement plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-set-award-dates-plan.md).

**Warning:** Saving the plan clears the program's placeholder disbursements and creates them again. This includes placeholders that the grant program manager edited or added. Changing the plan type resets the schedule. The system doesn't ask for confirmation. If the grant program manager switches the plan type to Custom or clears it, saving deletes every placeholder and creates none.

## Procedure

1.  Navigate to **All** &gt; **Public Sector Workspace**.

2.  Navigate to **Lists** &gt; **Grant Programs** &gt; **My grant programs** and open a running grant program.

3.  Select the **Award setup** tab, and then select **Disbursements**.

4.  On the **Disbursement plan** card, open the plan for editing.

    If the program has no plan yet, the card opens in edit mode. Otherwise, select the edit icon.

5.  In the **Plan type** field, select a plan type.

    |Plan type|Used for|What saving the plan creates|
    |---------|--------|----------------------------|
    |**Reimbursement**|Expense-based funding: the awardee requests funds for costs as they're incurred.|No placeholder disbursements. Disbursements appear as reimbursement requests come in.|
    |**Scheduled**|Periodic funding: the agency releases funds in a set number of disbursements over the award period.|The number of placeholder disbursements that the grant program manager enters in **Disbursements to generate**. Select **Equal** or **Custom** in the **Fund distribution type** option.|
    |**Lump sum**|One-time funding: the agency releases the full award in a single disbursement.|One placeholder disbursement for 100% of the funds.|
    |**Custom**|Agency-defined funding that doesn't fit the other types.|No placeholder disbursements. The grant program manager adds each one in the disbursement schedule.|

    On the read-only Disbursement plan card, the field appears as Plan type. The card shows Disbursement schedule only on programs that already had a value from an earlier release; new programs set the schedule on each award. The percentage of funds allocated and the linked milestone appear on each placeholder card in the Disbursement schedule section.

6.  For a **Scheduled** plan, enter the number of placeholder disbursements in **Disbursements to generate**, and select a **Fund distribution type**:

    -   **Equal**: divides 100% evenly across the disbursements. The leftover hundredths go one each to the last disbursements \(for example, 12 disbursements get eight of 8.33% and four of 8.34%\).
    -   **Custom**: leaves each percentage blank for the grant program manager to enter on each placeholder in the **Disbursement schedule** section, where it's required.
    These two fields appear and are required only for a **Scheduled** plan. If the plan type changes to another type, the system clears both fields. The number is a generation input and the system doesn't keep it as a running count.

7.  Save the plan by selecting **Save** for a new plan, or **Save plan** for an existing plan.

    A progress loader appears while the system generates the schedule, and then the **Disbursement schedule** section refreshes.


## Result

The grant program has a disbursement plan. The Disbursement schedule section lists the placeholder disbursements that the plan generates. Awards created from the program start from this disbursement template.

To add a disbursement to an award that already exists, see [Add a disbursement to a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-add-award-disbursement.md). Awardees create reimbursement disbursements when they request a reimbursement in the portal. See [Request a reimbursement in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-request-reimbursement.md).

To change the plan that new awards start from, change it here. To change the plan of one award that already exists, see [Set the award dates and disbursement plan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-set-award-dates-plan.md).

## What to do next

Review and adjust the generated disbursements: [Edit the disbursement schedule for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-schedule.md).

**Related topics**  


[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[How disbursements are generated from the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-award-setup-disbursement-generation.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

