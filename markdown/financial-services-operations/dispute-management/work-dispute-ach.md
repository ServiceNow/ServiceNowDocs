---
title: ACH transaction processing
description: Work on an ACH dispute case to review case information, verify that any outstanding tasks are completed, and resolve the dispute.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/dispute-management/work-dispute-ach.html
release: brazil
product: Dispute Management
classification: dispute-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [ACH disputes, Non-card disputes, Dispute Management, Use, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ACH transaction processing

Work on an ACH dispute case to review case information, verify that any outstanding tasks are completed, and resolve the dispute.

ServiceNow Otto for FSO accelerates and optimizes ACH dispute processing. AI-powered agents work alongside human agents to provide real-time insights, actionable recommendations, and predictive guidance. This enables faster, more accurate decisions that reduce resolution time and enhance customer experience.

The Processing stage of the playbook provides transaction information such as dispute amount, transaction date and time, merchant name, transaction state, current activity, and activity SLA.

After a dispute case is submitted, each disputed transaction is displayed in a **Dispute Workspace**. The dispute transaction progresses through these stages: Investigate, Chargeback, and Closure. As the dispute proceeds, the appropriate stage is updated accordingly. To open a transaction in the Dispute Workspace, select the transaction number.

\[Omitted image "ach-dispute-processing.png"\] Alt text: Dispute workspace displaying an ACH dispute.

-   The transactions are displayed in the **Dispute Workspace**.
-   Each transaction progresses through a series of steps, during which a corresponding sequence of tasks is generated. The tasks are displayed in **Tasks**.
-   The **Open** tab displays the tasks open along with the SLA and State.
-   The **Short description** provides a preview of the task. Select the task to view its details.
-   The **Closed** tab displays all the tasks that have been closed.
-   The activity stream for the transaction is displayed below the task.
-   The dispute transaction and financial transaction details are displayed in the **Disputed** transaction details and **Financial transaction details** widget.
-   **Attachments** can be added as needed. If Card Data Security is installed and configured, **Attachments** in the contextual side panel will handle files differently in transaction records. For more information, see [Manage attachments in Card Data Security](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/manage-attachments-in-card-data-security.md).

## ACH reason codes

For a list of supported ACH dispute reason codes in the Dispute Rules Content Pack for Nacha application, see [Dispute Reason Codes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/components-installed-with-dispute-rules-content-pack-for-nacha.md)

-   **[Processing an ACH dispute](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/process-dispute-ach.md)**  
On the **Processing** tab of the card disputes playbook, all disputed transactions in an ACH dispute case are displayed on a dashboard. The tab also provides transaction information such as dispute amount, transaction date and time, merchant, transaction state, current activity, and activity SLA.
-   **[Evaluate merchant analysis](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-evaluate-merchant.md)**  
Evaluate a merchant's credibility to determine whether the transaction is legitimate or potentially fraudulent before deciding on a resolution. When the ACH disputes AI agent workflow is enabled, an AI agent can perform this analysis automatically based on merchant reviews found through a web search and the merchant's past dispute history.
-   **[Issue provisional credit to customer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-provide-credit.md)**  
Provide a temporary provisional credit to the account holder while the ACH dispute is investigated.
-   **[Evaluate Nacha operating guidelines](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-evaluate-nacha.md)**  
Evaluate the Nacha operating guidelines to ensure that the ACH dispute qualifies for potential reimbursement. When the Nacha operating guidelines check AI agent is enabled, it can verify eligibility automatically by checking required documentation, such as a valid Written Statement of Unauthorized Debit \(WSUD\), and confirming actions occur within the allowed time frames.
-   **[Review ACH dispute return recommendation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-review-recommendation.md)**  
Review the ACH dispute information based on merchant analysis and Nacha eligibility recommendations and determine the final action. When the ACH dispute return recommendation AI agent is enabled, it can analyze past disputes with similar transaction values and recommend an action for you.
-   **[Dispute communication initiation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-dispute-communication.md)**  
Initiate customer communication after the final decision on ACH dispute resolution is completed. When the dispute communication AI agent is enabled, it can automatically select an email template, draft the message, and let you review it before sending.
-   **[Verify customer supporting documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-verify-customer-documents.md)**  
After following up with the customer to request further documentation about the dispute, verify the supporting documents that you received.
-   **[Verify ODFI supporting documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-verify-odfi.md)**  
After following up with the Originating Depository Financial Institution \(ODFI\) to request further documentation about the dispute, verify the supporting documents that you received.
-   **[File ACH return](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-file-refund.md)**  
File a return to ODFI for a disputed transaction if it has been determined to be eligible for a refund.
-   **[Settle payment with customer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-settle-payment.md)**  
Complete the financial adjustment so the customer receives the correct funds after the dispute is resolved.
-   **[Reverse provisional credit](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/fso-ach-dispute-reverse-provisional.md)**  
Reverse the temporary credit issued by the bank to the account holder.

**Parent Topic:**[ACH disputes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/dispute-management/ach-disputes.md)

