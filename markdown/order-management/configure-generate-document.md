---
title: Configure quote document generation
description: The Generate PDF Document feature generates a PDF document of the current quote based on the selected template. After the document is generated, it is available in the Attachments section of the Contextual Side Panel \(CSP\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/configure-generate-document.html
release: brazil
topic_type: task
last_updated: "2026-12-02"
reading_time_minutes: 2
breadcrumb: [PDF template for Quotes, ServiceNow Quote Experience, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure quote document generation

The Generate PDF Document feature generates a PDF document of the current quote based on the selected template. After the document is generated, it is available in the **Attachments** section of the Contextual Side Panel \(CSP\).

## Before you begin

Role required: admin

Before you configure the document generation feature, complete the following instance setup:

1.  Activate the Quote Experience plugin \(App ID: sn\_quote\_mgmt\_adv\).
2.  If the **Document Generation** tenant setting has not been enabled, submit a support ticket requesting it to be enabled.
3.  When the tenant setting is enabled, export and import the transaction blueprint.

Document templates are required for this feature and are created and managed outside ServiceNow CPQ Administration. For instructions, see [Configure quote PDF documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/quote-management-configure-pdf-documents.md).

## About this task

The document generation feature uses the following system objects to facilitate the document generation process and determine the template and signers for the generated document.

|Type|Display name|Variable name|
|----|------------|-------------|
|Field|Document Template|`txn.docGen.template`|
|Field|Document External Signer|`txn.docGen.externalSigner`|
|Field|Document Internal Signer|`txn.docGen.internalSigner`|
|Event|Generate Document|`txn.docGen.generateDocument`|
|Integration|Generate Document|`txn.docGen.generateDocument`|
|Rule Group|N/A|`txn.docGen.generateDocument`|

To configure the feature, update the system fields and add the Generate Document event to the layout. Complete the following phases in order.

## Procedure

1.  Navigate to **All** &gt; **CPQ Administration** &gt; **Transaction**.

2.  On the blueprint, select **Fields**.

3.  For each system field listed in the preceding table, set the **Default Access** to **Editable**.

4.  Add each system field to the transaction layout.

5.  Add a button to the layout to trigger the event.

    1.  Enable the event button.

    2.  From the **Event** picklist, select **Generate Document** event.

6.  In **Views**, adjust the access to the event for each stage.

7.  Select **Save**.

8.  Select **Deploy** to deploy the blueprint.


## Result

When a user selects the Generate Document button on a quote, the integration generates a PDF document from the selected template and attaches it to the quote. The document is available in the **Attachments** section of the Contextual Side Panel \(CSP\).

