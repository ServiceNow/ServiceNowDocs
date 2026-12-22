---
title: Request a reimbursement in the portal
description: Request a reimbursement for costs on the award by entering the amount, linking a performance milestone, and attaching supporting documents as deliverables.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-gmp-portal-request-reimbursement.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 3
keywords: [reimbursement request, New Reimbursement, reimbursement disbursement, Grants Management portal]
breadcrumb: [Award records in the portal, Grants Management portal, Grants Management Portal, Portals, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Request a reimbursement in the portal

Request a reimbursement for costs on the award by entering the amount, linking a performance milestone, and attaching supporting documents as deliverables.

## Before you begin

The award's plan type must be Reimbursement, and the award must be Active. The **New Reimbursement** button doesn't appear for awards with any other plan type.

Role required: `sn_gsm.business_contact`

## About this task

For a reimbursement award, the agency doesn't create a payment schedule for the awardee. The awardee requests each reimbursement, and the agency reviews it.

## Procedure

1.  In the Grants Management portal, select **My awards**.

2.  Select the award.

3.  Select the **Disbursements** tab.

4.  Select **New Reimbursement**.

5.  In the Reimbursement request details section, fill in the fields.

    The following table describes the fields.

    |Field|Description|
    |-----|-----------|
    |Amount|Required. Amount the awardee is requesting. It must be greater than zero.|
    |Linked Milestone|Performance milestone of this award that the request relates to.|
    |Description|Description of the costs the awardee is requesting.|

    The awardee can't save or submit a request that would take the total of the award's disbursements, except Cancelled and Rejected ones, over the award's allocated award amount.

6.  Select **Next**.

    The portal saves the request so that the awardee can add deliverables.

7.  Add the supporting documents as deliverables.

    The page explains that the awardee submits attachments and supporting documents by adding deliverables. For how to upload a document, see [Submit deliverables for a milestone or disbursement task](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-submit-deliverables.md).

8.  To stop before submitting, select **Cancel** and confirm.

    The awardee can't restore a cancelled request.

9.  Select **Submit**.

    If a deliverable has no document, the portal shows the banner `Missing required deliverable(s).` Upload the missing documents and submit again.


## Result

The new reimbursement moves to the **In Progress** state.

## What to do next

To follow the request after the awardee submits it, see [View award milestones and disbursements in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-view-milestones-disbursements.md). The portal sets the due date of a request that the awardee creates to the award end date. A later change to the due date must fall between the award start date and the award end date. See [Grants Management date validations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-date-validation.md).

**Related topics**  


[Disbursements on a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-grant-award-disbursement.md)

[Award management state model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-post-award-state-model.md)

[Approve a disbursement and set the Approved Amount](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-approve-disbursement.md)

[View notifications in the portal](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-portal-view-notifications.md)

