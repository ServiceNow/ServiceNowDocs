---
title: Digital signature for PDF documents using CAC or PIV smart cards
description: Use digital signatures to make the document signing experience seamless and to eliminate manual intervention by using your Personal Identity Verification \(PIV\) or Common Access Card \(CAC\) smart card.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/digital-signature.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Digital signature for PDF documents using CAC or PIV smart cards

Use digital signatures to make the document signing experience seamless and to eliminate manual intervention by using your Personal Identity Verification \(PIV\) or Common Access Card \(CAC\) smart card.

## CAC or PIV cards

The Common Access Card \(CAC\) and Personal Identification Verification \(PIV\) are smart cards used for general identification and authentication of user access. CAC and PIV hold a unique digital certificate and user information such as a photograph, personal identification number \(PIN\), and signature to identify each user.

## Sign PDF documents

ServiceNow enables you to integrate with Adobe, as well as configure and use PIV or CAC smart cards as an authenticator for digital signing of PDF documents. This integration provides the flexibility to use PIV or CAC cards to safeguard critical and valuable assets.

The Adobe Acrobat Reader desktop application enables you to digitally sign a PDF with CAC or PIV smart cards.

**Note:** You should do the following to digitally sign a PDF with CAC or PIV smart cards:

-   Install Adobe Acrobat Reader on your desktop.
-   Configure your Google Chrome or Mozilla Firefox browser to open downloaded PDFs in Adobe Acrobat Reader.

## Document template for digital signature

Digital signing for documents is configured with a document template. You must define document templates and signing workflows for digital signature using smart cards to generate and send auto-filled documents to be signed by different participants.

To configure digital signing for CAC or PIV smart cards, the following must be done:

-   Use [Document Templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/document-templates-overview.md) to create and upload a PDF document
-   [Set up CA certificates and map user certificates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.md)
-   [Review the **com.snc.pdfsigning.validation.method** property](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/property-value-cac-piv-signing.md)
-   Sign and review the PDF document

## Setup checklist

Complete the following steps in order to set up digital signing with CAC or PIV smart cards.

1.  **PKI team:** Provide the root and intermediate CA certificates, in PEM format, that issued the signers' CAC or PIV certificates. To verify, confirm that you have every certificate in the chain.
2.  **Admin:** [Set up CA certificates and map user certificates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.md).
3.  **Admin:** [Specify the validation method](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/property-value-cac-piv-signing.md).
4.  **Admin:** [Set up and publish a document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/create-document-template.md). To verify, confirm that the template is in the Published state.
5.  **User:** Install Adobe Acrobat Reader and configure your browser to open downloaded PDFs in it. To verify, download a PDF and confirm that it opens in Adobe Acrobat Reader.
6.  **User:** [Sign and send the PDF document](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/sign-pdf-documents-cac-piv.md).

-   **[Install Document Template integration with digital signatures using a smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/install-document-template-digital-signatures.md)**  
You can install the Document Template integration with Digital Signatures using Smart Cards application \(com.sn.dt-digital-signature-smart-card-integration\) if you have the admin role.
-   **[Set up a document template for signing documents using a CAC or PIV smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/create-document-template.md)**  
Set up a document template for PDF using a Common Access Card \(CAC\) or Personal Identification Verification \(PIV\) card. Set up certificates to automate and simplify the process of filling, reviewing, and signing a document online.
-   **[Set up certificates for digital signing with CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.md)**  
Upload the certificate authority \(CA\) certificates that issued your signers' smart card certificates, and map each signer's certificate to a user record.
-   **[Sign document templates for PDF documents using CAC or PIV smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/sign-pdf-documents-cac-piv.md)**  
Use the PDF document template to initiate digital signing, review, and generate a filled PDF document using a Common Access Card \(CAC\) or Personal Identification Verification \(PIV\) card.
-   **[Review the digitally signed document](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/review-signed-documents.md)**  
Review the digitally signed PDF document to either approve or reject it.

**Parent Topic:**[Using Document Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/using-document-management.md)

