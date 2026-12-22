---
title: Grant award records in the workspace
description: Grant program managers use grant award records to manage awards after the funding decision. Each record tracks the award's details, performance milestones, disbursements, team, and signed grant agreement.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-using-grant-award-record.html
release: brazil
topic_type: concept
last_updated: "2026-11-03"
reading_time_minutes: 5
keywords: [grant award record, grant awards, award management, award workspace]
breadcrumb: [Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Grant award records in the workspace

Grant program managers use grant award records to manage awards after the funding decision. Each record tracks the award's details, performance milestones, disbursements, team, and signed grant agreement.

## What a grant award record holds

Once the agency has made a funding decision and the awardee has acknowledged it, the work shifts from evaluating a proposal to administering an award. An award record carries that work: it records what the agency awarded and to whom, what the awardee has committed to deliver, when the agency releases funds, and who is accountable on each side.

There is one award record per awarded proposal. Award records are numbered with the `AWRD` prefix, for example `AWRD10101`. Each award links back to the grant program that funds it and to the originating proposal. This keeps the award's history traceable to the decision that created it. Changes to award records are audited.

An award is created in the **Draft** state, where the grant program manager can complete it without the awardee seeing it. Activating the award publishes the active award to the Grants Management portal and sends notifications about the award status and progress to the awardee. For information about activating an award, see [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

## Finding grant awards

The Public Sector Workspace navigation panel lists a **Grant Awards** item with three lists.

-   **My grant awards** — awards that list the grant program manager in Assigned to.
-   **My active grant awards** — awards that list the grant program manager in Assigned to and are in the **Active** state.
-   **All** — every award the grant program manager has permission to see.

All three lists are visible only to users who hold the grant program manager role, so the navigation item doesn't appear for users without it.

Awards for one specific grant program are also reachable from that program's **Awards** tab. See [Track the awards of a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-program-awards-tab.md).

## The award header

The award header identifies the award and links to the records it came from. Grant program managers who work across several awards can confirm the context without opening another tab. The header shows the following.

-   **Award ID** — the award's record number.
-   **State** — where the award has reached in its lifecycle.
-   **Assigned to** — the internal owner of the award.
-   **Grant** program—the funding program, linked to the grant program record.
-   **Proposal** — the awarded proposal, linked to the proposal record.

The header also carries the award's action buttons. **Activate award** and **Cancel award** appear only while the award is in the **Draft** state.

## Award tabs

An award record has six tabs.

|Tab|What it holds|
|---|-------------|
|Details|The award's core metadata. See [Grant award details](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-details.md).|
|Grant agreement|The signed agreement documents for the award. See [Manage grant agreement documents on an award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-agreement.md).|
|Performance milestones|The milestones the awardee must meet, and their deliverables. See [Performance milestones on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-milestones.md).|
|Disbursement|The disbursement plan and the individual fund releases. See [Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md).|
|Goals|The goals and deliverables carried over from the awarded proposal. These are populated from the awarded proposal when the award is created.|
|Team|The internal team and the Recipient team. See [Manage the team on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-team.md).|

## The award side panel

The side panel gives a grant program manager the award's essentials and its recent history without leaving the current tab.

-   **Record Information** — an **Overview** block showing the grant program, the allocated budget, and the award start and end dates, followed by a **Contact** card for the awardee's point of contact.
-   **Activity stream** — the **Award history**, where the grant program manager can add customer-visible comments or internal work notes.
-   **Related Records** — the award's **Funding Program**, **Grant Program**, and **Proposal**.
-   **Attachment** — files attached to the award.
-   **Template** and **Email Templates** — templates available for the record and for email.

Comments added to the activity stream are visible to the awardee. Work notes are internal.

**Note:** **Agent assist** and **Response Template** appear in the side panel only after an administrator configures them.

## Who can work with an award

Grant program managers administer awards. The grant program manager role contains the granular roles that grant access to the award and to its milestones, disbursements, required documents, and team records.

**Note:** The Grant Program Director role contains the grant program manager role.

Awardees view their awards in the Grants Management portal with the business contact role \(sn\_gsm.business\_contact\), not an award-specific role.

For the Grants Management personas and the roles they use, see [Grants Management Personas](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-personas.md).

**Related topics**  


[Create grant awards from result notices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-create-grant-award.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Award records in the Grants Management portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-award-record.md)

