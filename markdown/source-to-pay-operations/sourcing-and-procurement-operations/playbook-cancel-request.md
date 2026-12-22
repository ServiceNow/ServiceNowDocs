---
title: Process a cancel request in playbook
description: Use the procurement playbook to approve or reject cancellation requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/playbook-cancel-request.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-12-15"
reading_time_minutes: 4
breadcrumb: [Working with playbooks, Use, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Process a cancel request in playbook

Use the procurement playbook to approve or reject cancellation requests.

## Before you begin

Role required: sn\_spend\_psd.psd\_admin, sn\_spend\_psd.agent

## About this task

As an agent, you can view the requests, complete tasks across multiple workflow activities, and manage complex operations from a unified playbook. The playbook provides agents an automated way to visualize the overall process in a task-oriented format.

## Procedure

1.  Navigate to **All** &gt; **Procurement Case Management** &gt; **Procurement Workspace**.

2.  Select the List icon \(\[Omitted image "cases-list-icon.png"\] Alt text: List icon.\) and select **All work** &gt; **Cases**.

3.  Select the request number from the list for further processing.

    **Note:** With the revision request raised, the state has been changed to Pending Cancellation for both the purchase requisition and purchase line.

    The **Playbook** tab opens with the **Cancel a purchase order** section.

4.  View all the associated information in the **Details** and **Task SLAs** tabs, and information on the procurement case lines, tasks, and original purchase in the **Related cases and tasks** pane.

    You can compose an email from the record to communicate with the requester or other stakeholders. For more information, see [Email composer with quick messages and response templates in Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/email-composer-with-quick-messages-and-response-templates-psm.md). You can even search for and view relevant resources from Agent Assist. For more information, see [Agent assist in Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/agent-assist-procurement-workspace.md).

5.  Select **Intake and Assess** to verify and process the information about the request.

    1.  Select **Look up procurement case lines** for information on the request and purchase request line items.
    2.  Review the request from **Contact the supplier and confirm or reject cancellation** and select one of these actions.
        -   **Confirm**: After you verify that cancellation is feasible, confirm the request. Once confirmed, the PO changes to a closed canceled state.
        -   **Reject**: When you reject, you must contact the supplier and confirm whether the order can be rejected. When a cancellation option is unavailable, the request changes to Closed Rejected state.
    3.  Check the **Process cancellation** section:
        -   **Update ShoppingHub with cancellation**: Updates the state of all cancelled purchase order lines to Closed Cancelled.
        -   **Update ERP with cancellation**: Updates the line states to Closed Cancelled, and the update is reflected in the ERP system.
    4.  Complete the tasks to **Close** the cancellation request automatically.
        -   **Send business owner confirmation email**: Notifies the business owner that the lines from their purchase order are cancelled. Select **Send email** to update.

            **Note:** You can personalize the mail subject and content.

        -   **Send business owner rejection email**: Notifies the business owner that the lines could not be cancelled.
        -   **Close case**: Closes the cancellation request automatically after the purchase order is updated.

## Result

On confirmation, the cancellation task is complete.

**Note:** The shopper is notified when a cancellation request for a purchase, in part or whole, is processed. The reason for the cancellation is listed in the header as well as in the activity stream of that purchase or line.

**Parent Topic:**[Working with SPO playbooks in the Source-to-Pay Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/work-playbooks-spo.md)

**Related topics**  


[Process a purchase order edit in playbook]()

[Process a purchase requisition edit request in playbook]()

[Process a return request in playbook]()

[Process a replacement request in playbook]()

[Process an edit receipt request in playbook]()

[Fulfilling request for copy of contract in playbook]()

[Routing NDAs to suppliers]()

[Verifying delivery addresses in playbook]()

[Reviewing and updating general ledger details in playbook]()

[Sourcing intake guided experience with playbooks]()

[Streamlining the supplier risk assessment workflow]()

[Purchase revision flows](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/purchase-revision-flows.md)

[Purchase revision roles and responsibilities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/purchase-revision-flows-roles.md)

[Playbooks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/process-automation-designer.md)

