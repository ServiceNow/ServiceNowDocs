---
title: Sign document templates for PDF documents using CAC or PIV smart card
description: Use the PDF document template to initiate digital signing, review, and generate a filled PDF document using a Common Access Card \(CAC\) or Personal Identification Verification \(PIV\) card.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/sign-pdf-documents-cac-piv.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Digital signature for PDF documents using CAC or PIV smart cards, Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Sign document templates for PDF documents using CAC or PIV smart card

Use the PDF document template to initiate digital signing, review, and generate a filled PDF document using a Common Access Card \(CAC\) or Personal Identification Verification \(PIV\) card.

## Before you begin

Adobe Acrobat Reader must be installed on your desktop.

A document template must be set up for signing documents. For more information, see [Set up a document template for signing documents using a CAC or PIV smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/create-document-template.md).

Role required: none

## About this task

## Procedure

1.  Initiate the PDF document signing process with a custom implementation using script.

    For more information, see [Using Document Templates: Custom use case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/doc-temp-gen.md).

    **Note:** HR cases can skip this step as custom implementation using scripts is for cases related to non-HR applications.

2.  Sign the PDF document in Service Portal.

    -   To navigate through the Employee Center, navigate to **All** &gt; **Self-Service** &gt; **Employee Center**.
    -   To navigate through My Document Tasks, navigate to**Self-Service** &gt; **My Document Tasks**.
3.  Select the document task that is assigned to you.

4.  Review the PDF document and select **Sign Document** to sign the document or **Reject** to reject the document.

    The signed document opens as a PDF document in Adobe Acrobat Reader.

5.  Go to the sign location to click and select the mapped certificate or Digital ID file.

6.  Enter the password for the Digital ID file, select **Sign**, and save the signed copy.

7.  In the PDF document, select send to send the signed PDF document.

    The signed document is uploaded to the document task for verification.

8.  Go to the **My Document Tasks** and select the document, review and select **Validate Document** to validate the document or select **Reject** to reject the document.

    The signature is successfully captured and authenticated after document validation.


**Troubleshooting**

If the upload fails, Adobe Acrobat Reader displays the error message. If the signature fails, the document task moves to the Error state and the reason is displayed in the **Decline reason** field. If you enter the wrong password for the Digital ID, Adobe Acrobat Reader handles the error and nothing is logged on the instance.

|Message|Likely cause|
|-------|------------|
|Document upload unsuccessful: Unable to validate the Document.|The table, record ID, or instance URL in the PDF does not match the instance. Check the **com.snc.pdfsigning.uri** or **glide.servlet.uri** property. Confirm that the PDF was not prepared on a different instance.|
|Unable to attach document to document task.|The execution is not in progress, the template signing type is not Digital Signature - Smart Cards, no task is in the Work in Progress state, or the participant action is not sign.|
|Unable to find digital signature\(s\) in the document. Check if the document was signed properly.|The PDF was uploaded unsigned.|
|One or many required fields are not signed.|The PDF has fewer signatures than required.|
|Integrity and Authenticity of signature is not verified.|The PDF was changed after it was signed.|
|Unable to resolve user for certificate with Subject CN - *name*.|No user certificate mapping or matching email address was found. For more information, see [Property value for digital signature using CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/property-value-cac-piv-signing.md).|
|Unable to find document task ... assigned to userSysId ...|The signer does not have a document task in this execution.|
|Document template mapping for document field \[...\] is not configured ...|The signature field is not mapped to a participant.|
|Unable to resolve user from document template mapping.|The certificate user is not the participant that is mapped to the signature field.|
|... certificate chain verification fail ...|The CA certificate is missing, expired, or revoked. For more information, see [Set up certificates for digital signing with CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.md).|
|The file size exceeds permissible limit of 10 mb.|The PDF is larger than 10 MB.|
|Request cannot proceed as the attachment ... did not pass security scan.Request cannot proceed as the attachment ... is pending security scan.|The attachment failed the security scan or the scan is not complete.|
|A security warning is displayed, or the signed PDF is not sent back to the instance.|The instance is not allowed in the Adobe Acrobat Reader Trust Manager, or the instance URL in the PDF is incorrect. For more information, see [Set up a document template for signing documents using a CAC or PIV smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/create-document-template.md).|
|Failed to prepare PDF for signature. Exception while preparing PDF for signing. PdfReader is not opened with owner password.|The PDF form is locked for editing or protected by an owner password. Use an unlocked PDF form.|
|Button placement is not proper.|The signing button is positioned outside the page boundaries.|

**Parent Topic:**[Digital signature for PDF documents using CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/digital-signature.md)

