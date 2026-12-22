---
title: Manage the team on a grant award
description: Use the Team tab of a grant award to record who administers the award on the agency side and who is accountable for delivering it on the awardee side.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-grant-award-team.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 3
keywords: [grant award team, internal team, recipient team, award team members]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage the team on a grant award

Use the **Team** tab of a grant award to record who administers the award on the agency side and who is accountable for delivering it on the awardee side.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager or sn\_svc\_appl\_pgm\_mg.grant\_program\_director

## About this task

An award's team has two parts. The Internal team is copied from the grant program's internal program team once both the award dates are saved. The Recipient team is populated from the awarded proposal—the applicant's own information along with the key personnel named in the proposal.

**Important:** The award's internal team is a copy of the grant program's internal team, taken when both award dates are saved. Changes that the grant program manager makes on the award don't flow back to the grant program. For the program-level team that the system copies from, see [Add members to a Grant Program internal program team](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-add-members-internal-program-team.md).

The Recipient team also controls awardee access: a person on the Recipient team can work with the award, and removing them withdraws that access. Recipient team members use the `sn_gsm.business_contact` role, the same role that applicants use in the portal.

## Procedure

1.  Open the grant award to update.

    For how to reach an award, see [Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md).

2.  Select the **Team** tab.

    The tab shows an **Internal team** section and a **Recipient team** section, each listing its members and their responsibilities, together with a **Point of contact** card.

3.  To add a member, select **Add person** in the **Internal team** or **Recipient team** section.

    Internal team members are agency users. The grant program manager selects Recipient team members from the business contacts belonging to the awardee organization, so a contact must already exist against that organization before the grant program manager can add them.

4.  Select the responsibility the member holds on this award.

    The responsibilities available are the same role responsibilities configured for grant program teams. See [Configure read/write access roles for the Grants Management internal program team](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-internal-team-default-roles.md).

5.  To change a member's responsibility or contact details, select the member and update their record.

6.  To remove a Recipient team member and withdraw their access to the award, delete their entry.

    The Recipient team must have at least one member, so the grant program manager can't delete the last remaining member. The grant program manager also can't delete the person named in the award's Contact field from the Recipient team—change the **Contact** field on the **Details** tab first. For more information, see [Grant award details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-details.md).

7.  Select **Save**.


## Result

The award records who is accountable on both sides. The Recipient team members can work with the award, and the internal team is available for assignment and oversight.

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Grant award details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-details.md)

[Add members to a Grant Program internal program team](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-add-members-internal-program-team.md)

