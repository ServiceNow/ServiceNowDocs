---
title: Complete mapping and upload Microsoft Word document that includes content controls
description: As a contract configurator, after adding the content controls to the Microsoft Word document to be used for the contract template using the Microsoft Word Add-in for ServiceNow Contracts, upload the document to the ServiceNow instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/employee-service-management/contract-management-pro/cncore-upload-doc-addin.html
release: australia
product: Contract Management Pro
classification: contract-management-pro
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Create template using Word add-in, Configure contract templates, Configure, Contract Management Pro, Legal and Contract Operations, Employee Service Management]
solution_area: Employee Experience
solution_area_id: SOLU034
---

# Complete mapping and upload Microsoft Word document that includes content controls

As a contract configurator, after adding the content controls to the Microsoft Word document to be used for the contract template using the Microsoft Word Add-in for ServiceNow Contracts, upload the document to the ServiceNow instance.

## Before you begin

Add metadata, signatory details, and content controls for the clauses before uploading the document. The uploaded document is parsed for the content controls and data populated into the ServiceNow instance. For more information, see [Add document content controls using Microsoft Word add-in for ServiceNow Contracts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-add-contrl-wrd-addin.md)

Role required: sn\_cm\_core.contract\_config and canvas\_user

## Procedure

1.  Open the document in which you have added content controls in Microsoft Word.

2.  From the Microsoft Word ribbon, select the ServiceNow Contracts add-in.

3.  In the add-in login screen, enter the credentials of the ServiceNow instance from which you downloaded the manifest file.

4.  Select the contract template for which you want to upload the document.

5.  Select **Complete mapping and upload**.

    \[Omitted image "cmpro-upload-doc.png"\] Alt text: Complete mapping and upload

6.  On the confirmation screen, select **Complete mapping**.

    The contract document is uploaded and the content controls are parsed. The ServiceNow instance is updated with the data from the contract document.


## What to do next

[Complete clause mapping to build a clause library](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-clause-map-addin.md).

**Parent Topic:**[Create contract template using Word add-in](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/employee-service-management/contract-management-pro/cncore-setup-ct-add-in.md)

**Related topics**  


[Create a contract template to contain content controls]()

[Add document content controls using Microsoft Word add-in for ServiceNow Contracts]()

[Complete clause mapping to build a clause library]()

