---
title: Sourcing and Procurement Operations integration with Celonis
description: Identify inefficiencies in your customer business process, understand their business impact, and gain insights into the root causes, by integrating Sourcing and Procurement Operations with Celonis.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/integration-psm-celonis.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 6
breadcrumb: [Integrate, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Sourcing and Procurement Operations integration with Celonis

Identify inefficiencies in your customer business process, understand their business impact, and gain insights into the root causes, by integrating Sourcing and Procurement Operations with Celonis.

Some insights provided by Celonis are listed here:

-   Inconsistent payment terms - The payment terms agreed with the supplier is Net 45 on the supplier primary record. However, invoices have an earlier payment term like Net 15 or Net 30. Such inconsistent payment terms, if not recognized, may lead to inefficient usage of working capital. The days payable outstanding of the customer may get reduced.
-   Duplicate suppliers - A same supplier is wrongly created twice. For example, "California Academy of Sciences" and "The California Academy of Sciences." Such duplicate records may confuse end users. Some invoices get created for the first supplier and some for the second. This makes supplier account reconciliation difficult and prone to frauds, where the same invoice may be recorded for both suppliers.
-   Duplicate invoices - The same supplier invoice gets recorded twice. This could be because it was entered once based on the emailed invoice. Later, another payables specialist reentered it when the physical copy was received from the inward mail department. Such invoices, if not identified, may result in overbooking and double payment to the supplier.
-   Invoices for late payment risk - Some invoices are on hold as the price billed is marginally greater than the tolerance defined, for example, 0.5% above tolerance. In such cases, the invoice has to be released so that the payment can be made on time.
-   Supplier bank account missing - The payment method setup on the supplier is electronic, but the bank account is missing. Payments for such suppliers are identified during the payment batch run that happens around the due date. This eventually delays the payment to the supplier and impacts the relationship with the supplier. Ideally, such issues must be identified beforehand so that the missing information can be gathered from the supplier well before the due date.

These insights are valuable and have a direct impact on business. They affect inefficient usage of money, overspending, or supplier relationships. With this integration, Celonis insights are easily consumed by the Now platform's intuitive low-code workflow. This creates playbook experiences that guide users through the processes to resolve these issues.

## Workflow and playbook experience for Celonis integration

Workflows for the various insights provided by Celonis are built with the help of the Playbooks component provided by the Now platform. For more information on this component, see [Process Automation Designer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/build-workflows/process-automation-designer.md).

Here's an example of an inconsistent payment term insight provided by Celonis, and an end-to-end system built to automate the work for the users.

Create a flow in Playbooks:

-   Ingest the data from the Celonis API, create a procurement case, and assign it to a user or group. These cases are displayed in the assigned user's Source-to-Pay Workspace landing page.
-   Customers can configure various options like updating the ERP directly from the case playbook, or manually logging in to the ERP to update the data.
-   Customers can configure the closure steps. For example, send an email to the supplier with the information that the payment terms have been updated to the original agreed term. Customers can also mark a copy of this email to their manager with the case closure information.

Configure your playbook experience to include the following relevant information:

-   Steps to resolve the case.
-   Displaying the relevant information in the playbook so that users can take appropriate decisions.
-   Ability to perform searches so that the case owner can search for knowledge articles on similar cases and learn how they were resolved.
-   Embedded tasks in the playbook like directly updating the ERP. This ensures that all the work can be done from the playbook itself without logging in to any other ERP system.

For more information, see [Playbook Experience](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/build-workflows/process-automation-designer-architecture-overview.md).

## Celonis triggers for Sourcing and Procurement Operations

A sample payload from Celonis for payment term mismatch is provided:

```
{
    "Supplier": "PolyTec",
    "Supplier City": "Munich",
    "Supplier Country": "DE",
    "Purchase Order": "PO10008760",
    "Invoice Number": 9350035113,
    "Payment Block Reason": "Payment Term Mismatch",
    "Due Date": "5/15/21",
    "Priority Vendor": "Yes",
    "Invoice Amount": 160725.03,
    "Payment Term (Invoice)": "NET 30",
    "Payment Term (Master Data)": "NET 60"
  }

```

The incoming payload from Celonis is stored in a custom staging table. From there, it is processed via a business rule or flow designer to create a case and corresponding case lines. You can leverage existing case types or create a new case type as needed. You can then assign it to users or groups. Create a new case type by adding a new choice to the Case type column. A corresponding playbook can be triggered for this case type to assist in case fulfilment.

**Parent Topic:**[Integrate Sourcing and Procurement Operations with other applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/integrating-spo.md)

**Related topics**  


[Sourcing and Procurement Operations integration with Asset Management]()

[Sourcing and Procurement Operations integration with Employee Center]()

[Sourcing and Procurement Operations integration with third-party sourcing solutions]()

[Sourcing and Procurement Operations integration with Third-party Risk Management]()

[Sourcing and Procurement Operations integration with Project Management]()

[Sourcing and Procurement Operations integration with Field Service Management]()

[Source-to-Pay Operations integration with Contract Management Pro]()

[ERP source validation on Sourcing and Procurement Operations objects]()

[SpendInt APIs]()

[Procurement File Transfer Framework]()

