---
title: Processing a Mastercard dispute
description: You can view all the transactions of the dispute in the Processing stage of the playbook. This stage provides transaction information such as dispute amount, transaction date and time, merchant name, transaction state, current activity, and activity SLA.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/processing-mastercard-dispute-case.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Mastercard transaction processing, Mastercard disputes, Card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Processing a Mastercard dispute

You can view all the transactions of the dispute in the **Processing** stage of the playbook. This stage provides transaction information such as dispute amount, transaction date and time, merchant name, transaction state, current activity, and activity SLA.

After a dispute case is submitted, each disputed transaction is displayed in a **Dispute Workspace**. The dispute transaction progresses through these stages: **Investigate**, **Chargeback**, and **Closure**. As the dispute proceeds, the appropriate stage is updated accordingly. To open a transaction in the **Dispute Workspace**, select the transaction number.

\[Omitted image "mastercard-dispute-workspace.png"\] Alt text: The transactions are displayed in the Dispute Workspace

-   Each transaction progresses through a series of steps, during which a corresponding sequence of tasks is generated. The tasks are displayed in **Tasks**.
-   The **Open** tab displays the tasks open along with the SLA and State.
-   The **Short description** provides a preview of the task. Select the task to view its details.
-   The **Closed** tab displays all the tasks that have been closed.
-   The activity stream for the transaction is displayed below the task.
-   The dispute transaction and financial transaction details are displayed in **Disputed transaction details** and **Financial transaction details** widget.
-   The **Attachments** displays files attached to the case. If Card Data Security is installed and configured, **Attachments** in the contextual side panel will handle files differently in transaction records. For more information, see [Manage attachments in Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manage-attachments-in-card-data-security.md).

**Parent Topic:**[Managing disputes integrated with Mastercard](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/work-on-disputes-integrated-with-mc.md)

