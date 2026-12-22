---
title: Approved Amount on a disbursement
description: Every disbursement record stores an Approved Amount that is separate from its allocated amount, so a grant program manager can approve the allocated amount or a lower amount and both figures stay reportable.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-disbursement-approved-amount.html
release: brazil
topic_type: concept
last_updated: "2026-11-03"
reading_time_minutes: 3
keywords: [approved amount, disbursement, partial approval, award management, grants management]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Approved Amount on a disbursement

Every disbursement record stores an Approved Amount that is separate from its allocated amount, so a grant program manager can approve the allocated amount or a lower amount and both figures stay reportable.

A grant program manager doesn't always approve the full allocated amount. Keeping the approved figure separate from the allocated figure means the program can report on both.

## Amounts on a disbursement

|Amount|What it holds|
|------|-------------|
|**Allocated amount**|The amount allocated to the disbursement. The grant program manager can't edit it once the disbursement is approved, so allocated against approved stays reportable.|
|**Approved Amount**|What the grant program manager approved for release. The grant program manager sets it when approving the disbursement, and it can be no more than the allocated amount.|
|Total disbursed amount|The sum of the Approved Amounts of the award's disbursements that have moved to the **Disbursed** state. Held on the award record, not on the individual disbursement.|
|Remaining allocation|The award's allocated award amount less the allocated amounts of its other disbursements, excluding cancelled and rejected ones. This value is calculated when the allocated amount is saved, and not stored as a field.|

When the grant program manager approves less than the allocated amount, the difference stays in the award's remaining budget.

## Approval is a manual action

Approving a disbursement is a deliberate action a grant program manager takes on the disbursement record. It gives the manager a point at which to set the Approved Amount.

**Important:** Approve is available while the disbursement is in Pending prerequisite or In Progress, once it has no deliverables or the grant program manager has approved all of its deliverables.

To approve a disbursement and record the payment, see [Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md).

The Approved Amount field appears from the Approved state onwards, and the grant program manager can't edit either amount once the disbursement reaches the Approved state.

When the grant program manager selects No under "Is the approved amount same as the allocated amount?", a reason is required. The reason is captured as a comment on the disbursement so that it's visible to the awardee, giving them the justification for a partial approval.

**Note:**

-   The Approved Amount must be a valid number greater than 0. An Approved Amount that exceeds the allocated amount is blocked: the message "The approved amount can't be more than the allocated amount \(\{0\}\)." shows the allocated amount.
-   The allocated amounts of an award's disbursements can't exceed its allocated award amount.

A grant program manager can revert a disbursement out of **Approved** and re-approve it with a different amount. Moving the disbursement back clears the Approved Amount, so the grant program manager sets it again on the next approval. Moving it back to **Pending prerequisite**, **In Progress**, or **Returned** clears the amount. The disbursement can't go back to Draft once the award is active.

**Related topics**  


[Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md)

[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Configure the disbursement plan for a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-disbursement-plan.md)

