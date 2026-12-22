---
title: From an acknowledged result letter to award setup
description: An applicant's response to the result letter decides whether you can create an award for the proposal. Before you create awards, set up the performance milestones and disbursement plan that the awards start with.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-results-to-award-setup.html
release: brazil
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 3
keywords: [acknowledged result letter, award acknowledged, award setup, award management]
breadcrumb: [Award management, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# From an acknowledged result letter to award setup

An applicant's response to the result letter decides whether you can create an award for the proposal. Before you create awards, set up the performance milestones and disbursement plan that the awards start with.

## How the applicant responds to the result letter

When you release the result notices, an applicant whose proposal was funded sees the result letter on the proposal's results page in the Grants Management portal. The proposal is in the **Award pending** state. The applicant can download the letter, and then select **Acknowledge** to accept the award or **Decline** to decline it. Declining asks for a comment and can't be undone. For the applicant's steps, see [Accept or decline a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-accept-decline-award.md).

The result letter gives a response deadline. If the applicant doesn't respond by then, the proposal moves to **No response**.

## Proposal states after the result letter

|Proposal state|What it means|Can you create an award?|
|--------------|-------------|------------------------|
|**Award pending**|The result letter is released and the applicant hasn't responded yet.|No|
|**Award acknowledged**|The applicant acknowledged the result letter and accepted the award.|Yes, if the proposal doesn't already have an award|
|**Declined by applicant**|The applicant declined the award. The proposal's funding status changes to **Funding reclaimed**, and its funding returns to the grant program's remaining budget.|No|
|**No response**|The response deadline passed without an answer. The proposal's funding status changes to **Funding reclaimed**, and its funding returns to the grant program's remaining budget.|No|

For all funding statuses, see [Grant Proposal funding statuses](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gm-proposal-funding-status-ref.md).

## Where you see the response

You aren't notified when an applicant acknowledges or declines a result letter. To check the responses, open the grant program and select the **Results notices** tab. Each result notice is listed with the state of its proposal, the proposal's funding status, and the award created for it, if any. The state is also shown in the **State** field of the proposal record.

## Set up awards before you create them

The **Award setup** tab on the grant program defines the performance milestones and disbursement plan that each award starts with. An award copies them when it's created, and later changes on the **Award setup** tab don't change awards that already exist. So complete the award setup before you create awards for the acknowledged proposals. See [Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md).

Awards aren't created automatically when an applicant acknowledges the result letter. You create them from the **Results notices** tab. See [Create grant awards from result notices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-create-grant-award.md).

**Related topics**  


[Check result letter responses and open the award setup](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-check-results-start-award-setup.md)

[Release result notices to applicants](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gm-release-result-notices-task.md)

[Accept or decline a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-accept-decline-award.md)

[Award setup on a grant program](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-config-gmp-award-setup-about.md)

[Create grant awards from result notices](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-create-grant-award.md)

