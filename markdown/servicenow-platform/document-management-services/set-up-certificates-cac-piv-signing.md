---
title: Set up certificates for digital signing with CAC or PIV smart cards
description: Upload the certificate authority \(CA\) certificates that issued your signers' smart card certificates, and map each signer's certificate to a user record.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: task
last_updated: "2026-12-06"
reading_time_minutes: 1
breadcrumb: [Digital signature for PDF documents using CAC or PIV smart cards, Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Set up certificates for digital signing with CAC or PIV smart cards

Upload the certificate authority \(CA\) certificates that issued your signers' smart card certificates, and map each signer's certificate to a user record.

## Before you begin

Role required: admin

## Procedure

1.  Upload the CA certificates to the trust store.

    1.  Open the CA Certificates \(`sys_ca_certificate`\) table.

    2.  Create a record for the root CA certificate and for each intermediate CA certificate that issued the signers' CAC or PIV certificates.

        Provide each certificate in PEM \(X.509\) format. You can also use the root-and-intermediate chain field.

        **Note:** Do not upload individual user certificates to this table.

    3.  Make sure each record is active.

        Only active CA certificates are used for validation. Expired CA certificates are skipped by default. To change this behavior, set the **com.snc.pdfsigning.filter\_out.expired\_ca** property to false.

2.  Map each signer's certificate to a user record.

    1.  Open the User Certificates \(`sys_user_certificate`\) table.

    2.  Create one active record for each signer.

    3.  In the **User** field, select the signer's user record.

    4.  In the **Subject** field, make sure the value contains the Common Name \(CN\) of the certificate that the signer uses.

        The system matches the Subject using a "contains" comparison.


## What to do next

Specify how the signer is identified and validated. For more information, see [Property value for digital signature using CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/property-value-cac-piv-signing.md).

**Parent Topic:**[Digital signature for PDF documents using CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/digital-signature.md)

