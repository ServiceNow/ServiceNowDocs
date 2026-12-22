---
title: Property value for digital signature using CAC or PIV smart cards
description: Specify the method that will be used to identify and validate the user who has signed the PDF using the com.snc.pdfsigning.validation.method property.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/property-value-cac-piv-signing.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Set up a document template for signing documents, Digital signature for PDF documents using CAC or PIV smart cards, Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Property value for digital signature using CAC or PIV smart cards

Specify the method that will be used to identify and validate the user who has signed the PDF using the **com.snc.pdfsigning.validation.method** property.

The property value **com.snc.pdfsigning.validation.method** is used for identifying and validating the user who has signed the PDF. Identifying the user is necessary to validate whether the correct user has signed the PDF. The IT team of a customer can define the way to validate a PDF depending on their policies and issued certificates.

|Value|Action|
|-----|------|
|common\_name|Uses the Common Name \(CN\) field in the Subject of the certificate to check if a certificate exists in the sys\_user\_certificate table that is associated with a user. The certificate record must be active, and its Subject must contain the CN.​|
|email|Uses the email IDs in the certificate to locate a user in ServiceNow with a matching email ID. The system checks every email address in the Subject fields and Subject Alternative Names of the certificate against active users. This method does not require sys\_user\_certificate records.|
|any \(default value\)|Utilizes both of the above validation methods to resolve a user. If the two methods resolve to different users, validation fails. If only one method resolves a user, that user is used.|
|ignore|No user validation is performed on the signing fields. The check that the correct person signed the correct field is also skipped. Do not use this value in a production environment.|

Unless the value is `ignore`, after the system resolves the signer it checks that:

-   The user has a document task in this document task execution.
-   The signature field in the PDF is mapped to a participant in the template.
-   The user mapped to that participant is the same user as the signer.

To choose a value:

-   If you map certificates to users by Common Name, use `common_name`. For more information, see [Set up certificates for digital signing with CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.md).
-   If your certificates carry the user's email address, use `email`.
-   If you are not sure, keep the default value, `any`.

The property scope is global. The role required to change the property is `document_admin`.

The following related properties also affect signature validation:

-   **com.snc.pdfsigning.validate.certificate** \(default true\) validates the signing certificate chain against the sys\_ca\_certificate table, including a revocation check. Temporary network failures during the revocation check are logged but do not cause validation to fail.
-   **com.snc.pdfsigning.validate\_pathlen** \(default true\).

**Parent Topic:**[Set up a document template for signing documents using a CAC or PIV smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/create-document-template.md)

