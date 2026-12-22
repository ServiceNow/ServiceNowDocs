---
title: Configure the document template for the Sign document action type for supplier task
description: Create and configure the document template that enables you to collect e-signatures from multiple participants and generate a filled PDF document.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/supplier-lifecycle-operations/configure-pdf-template-sign-doc-task.dita.html
release: australia
product: Supplier Lifecycle Operations
classification: supplier-lifecycle-operations
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 4
breadcrumb: [Configure, Supplier Lifecycle Operations, Finance and Supply Chain]
---

# Configure the document template for the Sign document action type for supplier task

Create and configure the document template that enables you to collect e-signatures from multiple participants and generate a filled PDF document.

## Before you begin

Role required: sn\_slm.admin

## About this task

Ensure that you've installed the Document Templates \[com.snc.document\_templates\] plugin.

**Important:** When you create the supplier task of action type Sign document for the very first time, the supplier task is created; however, the document task is not created. Therefore, you cannot use the first Sign document task to upload PDF or HTML documents to get signatures. When you create the Sign document task for the first time, a set of restricted caller access \(RCA\) records are created that you must approve. Approving RCAs is a one-time activity. After you approve the RCAs, you can create and use subsequent Sign document supplier tasks except the first Sign document task. For more information about the approving the required RCAs, see [Approve application restricted caller access privileges for Sign document supplier task type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/approve-sign-task-rca.md).

**Important:** Starting from the May Store 2024 release, the supplier task of action type Sign document uses the document template \(PDF or HTML\). The E-signature template is used only for KB articles.

## Procedure

1.  Navigate to **All** &gt; **Document Templates** &gt; **All Document Templates**.

2.  Select **New**.

3.  The **What kind of document template would you like to create?** page is displayed.

    The following options are available on this page:

    -   HTML Document Template
    -   PDF Document Template
4.  Do one of the following:

<table id="table_mdx_jmk_51c"><thead><tr><th>

To

</th><th>

Do this

</th></tr></thead><tbody><tr><td>

Configure an HTML document template

</td><td>

To configure an HTML document template:

 1.  Select **HTML Document Template**.
2.  In the **Table** field, select **Supplier Task \[sn\_slm\_task\]**.
3.  On the form, fill in the fields.

For a description of the field values, see [Configure an HTML document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/configure-HTML-doc-template.md).

4.  Select **Submit** or **Save**.
5.  Select the Participants related list to create participants for the PDF document template. For more information, see [Create participants for an HTML document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/create-participants.md.md).
6.  Insert signatures in an HTML document template by selecting participants from the list. For more information, see [Insert signatures](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/insert-signatures.md).
7.  Select **Publish**.


</td></tr><tr><td>

Configure a PDF document template

</td><td>

To configure a PDF document template:

 1.  Select **PDF Document Template**.
2.  In the **Table** field, select **Supplier Task \[sn\_slm\_task\]**.
3.  On the form, fill in the fields.

For a description of the field values, see [Configure a PDF document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/configure-editable-pdf.md).

4.  Select **Submit** or **Save**.
5.  Select the **Parse PDF** related link to automatically parse information on the PDF and store that information in the PDF Mapping table for reuse.
6.  Select the Participants related list to create participants for the PDF document template. For more information, see [Create participants for a PDF document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/create-participant.md).
7.  Select the Template Mappings related list to define the PDF field mappings. For more information, see [Define a PDF field mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/edit-pdf-mappings.md).
8.  Select the Mark signatures related list to choose participants and specify the area in the PDF document where you want to collect the signatures of those participants.

**Note:** You can mark signatures only if you have defined participants and mapped users to those participants.

For more information, see [Mark a signature block](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/employee-service-management/mark-signature-doctemp.md).

9.  Select **Publish**.


</td></tr></tbody>
</table>
-   **[Approve application restricted caller access privileges for Sign document supplier task type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/approve-sign-task-rca.md)**  
Approve restricted caller access \(RCA\) privileges after you create a supplier task of action type Sign document for the very first time so that you can create and use subsequent Sign document supplier tasks.

**Parent Topic:**[Configure Supplier Lifecycle Operations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/config-supp-mgmt.md)

**Related topics**  


[Install Supplier Case Management]()

[Install Supplier Collaboration Portal]()

[Install Supplier Operations]()

[Install Supplier Payment Optimization]()

[Supplier Document Management]()

[Advanced Work Assignment for Supplier Lifecycle Operations]()

[Enable M2M mapping between supplier contact and suppliers]()

[Supplier Relationship and Performance Management configuration]()

[Install Universal Request for SLO]()

[Configure smart assessments]()

[Approve application restricted caller access privileges for Sign document supplier task type](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/approve-sign-task-rca.md)

[Supplier Document Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/supplier-lifecycle-operations/supp-doc-mgmt-overview.md)

