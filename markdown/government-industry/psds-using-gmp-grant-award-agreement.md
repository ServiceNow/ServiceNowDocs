---
title: Manage grant agreement documents on an award
description: Use the Grant agreement tab of a grant award to upload the signed agreement, preview it without downloading it, and remove a document that the grant program manager uploaded in error.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/government-industry/psds-using-gmp-grant-award-agreement.html
release: brazil
topic_type: task
last_updated: "2026-11-03"
reading_time_minutes: 2
keywords: [grant agreement, upload agreement document, preview agreement, signed grant agreement]
breadcrumb: [Grant award records in the workspace, Administer grant awards, Grants Management, Playbooks, Use, Public Sector Digital Services \(PSDS\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage grant agreement documents on an award

Use the **Grant agreement** tab of a grant award to upload the signed agreement, preview it without downloading it, and remove a document that the grant program manager uploaded in error.

## Before you begin

Role required: sn\_svc\_appl\_pgm\_mg.grant\_program\_manager

## About this task

The agreement is the legal basis for the award, so the award itself holds the signed document. The **Grant agreement** tab lists the award's agreement documents with their revision number and state. Until the grant program manager uploads a document, the tab shows **No documents**.

An award can hold more than one agreement document, so supporting legal documents can sit alongside the principal agreement.

## Procedure

1.  Open the grant award and select the **Grant agreement** tab.

2.  To add the signed agreement, select **Upload**.

    1.  In **Upload grant agreement document**, attach the document.

        The agreement must include signatures from all required signatories.

    2.  In the **Document Name** field, enter a name for the document.

    3.  Select **Save**.

        **Save** stays unavailable until the grant program manager attaches a file and enters a document name.

    The document appears in the agreement list with its revision number and state.

    Each upload adds a separate document; nothing is retired. To replace a document on a Draft award, upload the new one and delete the old one. On an Active award, the grant program manager can't delete the published agreement, so both stay listed.

3.  To read a document without downloading it, select the document and then select **Preview**.

    The grant program manager can preview one document at a time. In the viewer, the grant program manager can zoom, search within the document, move between pages, and download the document if the grant program manager needs a local copy.

4.  To remove a document uploaded in error, select the document and then select **Delete**.

    1.  In **Delete agreement**, select **Delete** to confirm.

    A message confirms that the system deleted the selected documents.

    The grant program manager can't delete the active, published agreement of an **Active** award.


## Result

The award carries its signed agreement, and the grant program manager and the awardee can both refer to it. On the portal, the awardee sees the award's agreement documents as read-only. The **Grant agreement** tab lists only documents whose version state is published.

## What to do next

A system property controls whether a signed agreement must exist before the grant program manager can activate the award. See [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md). To turn the check on, set the property to `true`, as described in [Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md).

**Related topics**  


[Grant award records in the workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-gmp-using-grant-award-record.md)

[Activate a grant award](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/government-industry/psds-using-gmp-activate-grant-award.md)

