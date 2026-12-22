---
title: Managing payment claims and debit approvals
description: The payment claims capability of the Financial Services Payment Operations application enables you to submit and manage payment claims and debit approvals for your financial institution. The application supports both personal and business claims and debits.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/financial-services-operations/financial-services-payment-operations/managing-payment-claims.html
release: australia
product: Financial Services Payment Operations
classification: financial-services-payment-operations
topic_type: concept
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [payment claims, debit approvals, financial services, payment operations, internal claims, external claims, refund management, claim agents, customer refunds, third-party banks, inquiry cases, service catalog, customer service portal, consumer service portal]
audience: administrator
breadcrumb: [Use, Payment Operations, Banking applications, Financial Services Operations \(FSO\)]
category: Financial Services
---

# Managing payment claims and debit approvals

The payment claims capability of the Financial Services Payment Operations application enables you to submit and manage payment claims and debit approvals for your financial institution. The application supports both personal and business claims and debits.

## Types of Claims

-   **Internal claim**

    This claim comes from a customer of the bank—either from an inquiry or through an employee in the front-office \(branch or call center\) of your financial institution. Before a claim agent can resolve a claim, the agent needs to know where the refund comes from. For an internal claim, the refund type can be external or internal.

    -   An external refund type indicates that the refund comes from a third-party bank.
    -   An internal refund type indicates that the refund comes from someone at your bank. In this case, a debit approval may be required.
-   **External claim**

    This claim comes from a third-party bank. For an external claim, the refund type is always internal, which means that the refund is made by the bank internally – by a customer or the bank itself. In this case, a debit approval may be required.


## How to initiate payment claims

-   **Internal claims**

    An internal claim can be initiated in the following ways:

    -   An inquiry agent can create a claim on behalf of a customer if the inquiry case has been determined to be a valid claim. This means that the bank believes that the customer is entitled to a refund.
    -   Branch workers and call center agents can create these requests on behalf of their customers from interaction records and the service catalog.
    -   Business customers and consumers can create these requests from the Customer Service Portal and Consumer Service Portal respectively by selecting catalog items, filling out the forms, and then submitting these forms.
-   **External claims**

    Claim agents can create claim cases for refund requests that come from third-party banks.


## Debit approval

Claim agents can create debit approval cases to get approval from their customers for a refund against claims. Customers can either accept or reject the debit.

-   **[Create a case for an external claim](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/create-case-external-claim.md)**  
As a claim agent, you can create a case for a refund request that comes from a third-party bank.
-   **[Submit a request for an internal claim](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/submit-request-internal-claim.md)**  
As a front-office worker \(branch employee or call center agent\), you can submit a claim request on behalf of a customer.
-   **[Assign a payment claim](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/assign-payment-claim.md)**  
Assign a case for a payment claim to yourself or to another claim agent so that you or another agent can start working on the case.
-   **[Work on a claim with an external refund](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/work-claim-with-external-refund.md)**  
Work on an internal claim to determine if it’s valid and where to get the refund from.
-   **[Work on a claim with an internal refund](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/work-claim-with-internal-refund.md)**  
Work on a claim to determine if it's valid and where to get the refund from.
-   **[Close a claim case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/close-claim-case.md)**  
Close the claim case when you've completed the claimed refund process.

**Parent Topic:**[Using Financial Services Payment Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/financial-services-operations/financial-services-payment-operations/using-payment-operations.md)

