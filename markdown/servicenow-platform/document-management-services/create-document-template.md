---
title: Set up a document template for signing documents using a CAC or PIV smart card
description: Set up a document template for PDF using a Common Access Card \(CAC\) or Personal Identification Verification \(PIV\) card. Set up certificates to automate and simplify the process of filling, reviewing, and signing a document online.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/document-management-services/create-document-template.html
release: brazil
product: Document Management Services
classification: document-management-services
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 5
breadcrumb: [Digital signature for PDF documents using CAC or PIV smart cards, Use, Document Management, Document Services, Manage content capabilities, Extend ServiceNow AI Platform capabilities]
---

# Set up a document template for signing documents using a CAC or PIV smart card

Set up a document template for PDF using a Common Access Card \(CAC\) or Personal Identification Verification \(PIV\) card. Set up certificates to automate and simplify the process of filling, reviewing, and signing a document online.

## Before you begin

Adobe Acrobat Reader must be installed on your desktop.

The Document Templates application must be installed. For more information, see [Configuring Document Templates](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/set-up-doc-temp.md).

The signer's computer must have Adobe Acrobat Reader with JavaScript enabled. The send button in the PDF uses JavaScript, which browser built-in PDF viewers do not run.

The Document Template Integration with Digital Signatures Using Smart Cards plugin must be installed from the ServiceNow Store.

The signer's computer must have the CAC or PIV card reader drivers installed.

The signed PDF is returned to the instance by a REST call from Adobe Acrobat Reader, so the network path between the signer's computer and the instance must allow it.

The PDF contains a hidden annotation with the instance URL. When the signed PDF is uploaded, this URL must match the **com.snc.pdfsigning.uri** property, or **glide.servlet.uri** if **com.snc.pdfsigning.uri** is not set. If users reach the instance through a custom domain, proxy, or load balancer, set **com.snc.pdfsigning.uri** to the URL that users use. Otherwise, the upload fails with the message "Unable to validate the Document." The send button also posts the signed PDF to this URL, so an incorrect URL can prevent the signed PDF from reaching the instance.

Role required: sn\_doc.admin, sn\_doc.reader, or admin

## Procedure

1.  Create a document template.

    1.  [Configure a PDF document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/configure-editable-pdf.md).

        **Note:** The **Signing type** field should be **Digital Signature - Smart Cards**.

        The PDF must meet the following requirements:

        -   The maximum file size is 10 MB.
        -   The attachment must pass the security scan. Infected files and files that are still being scanned are rejected.
        -   The PDF form must not be locked for editing or protected by an owner password. Otherwise, PDF preparation fails with the message "Failed to prepare PDF for signature. Exception while preparing PDF for signing. PdfReader is not opened with owner password." This typically occurs with locked XFA forms. Use an unlocked PDF form that allows signing in the document properties.
        -   The template must be in the Published state.
        -   The PDF must contain a digital signature field. In the template mapping, map the field, with field type Digital Signature, to a participant. The mapped field name must match the field name in the PDF.
        -   A signing button configuration must exist for the template. It defines the button text, colors, position, size, and whether the button appears on the first, last, or all pages. If the configuration is missing, the PDF is not prepared and no error message is displayed.
        -   The button must fit within the page boundaries. Otherwise, PDF preparation fails with the message "Button placement is not proper."
    2.  [Map fields for the PDF document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/edit-pdf-mappings.md)

    3.  Select **Edit Document Preview** to define the label and placement of the button to submit the signature.

    4.  [Create participants for the PDF document template](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/create-participant.md).

    5.  To map templates to participants, go to the **Template Mapping** tab, select the field name, and add the participant name, and to map fields, select the field from the **Mapping field** drop-down menu.

        **Note:** The text fields can have pre-filled values mapped, and the digital signature field types should be mapped to the participants.

    6.  Select **Update**.

    7.  Select **Publish**.

2.  [Set up certificate-based authentication](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-security/set-up-mutual-auth.md).

    The signing validation uses the `sys_ca_certificate` and `sys_user_certificate` tables. For more information, see [Set up certificates for digital signing with CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/set-up-certificates-cac-piv-signing.md).

3.  Configure your browser settings to automatically open the downloaded PDF documents in Adobe Acrobat Reader.

    For Google Chrome, see [PDF download setting for Google Chrome](https://support.google.com/chrome/answer/95759?hl=en&co=GENIE.Platform%3DDesktop#zippy=%2Cchange-default-pdf-download-permissions).

    For Mozilla Firefox and Apple Safari, see [Configure browser to use the Adobe PDF plug-in to open online PDF files](https://helpx.adobe.com/in/acrobat/kb/pdf-browser-plugin-configuration.html).

4.  Configure Adobe Acrobat Reader to add your download location as your Privileged Location.

    1.  In Adobe Acrobat Reader, go to **Preferences** &gt; **Security \(Enhanced\)**.

    2.  Select **Add Folder Path** and add your download location as your Privileged Location.

    3.  Select **OK**.

5.  Allow Adobe Acrobat Reader to send the signed PDF to your instance.

    1.  In Adobe Acrobat Reader, go to **Preferences** &gt; **Trust Manager**.

    2.  Select **Change Settings**, and then select **Custom setting**.

    3.  Enter the host name of your instance, without the protocol or path, for example, `instance.service-now.com`, and select **Allow**.

    4.  Make sure that the instance is listed under websites with **Always Allow** selected, and select **OK**.

    If this setting is missing, Acrobat can display a security warning or fail to send the signed PDF back to the instance.


## What to do next

[Sign document templates for PDF documents using CAC or PIV smart card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/sign-pdf-documents-cac-piv.md)

-   **[Assign a custom signing domain for CAC/PIV digital signatures](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/configure-domain-api-signing.md)**  
Improve signing traffic management by assigning a custom domain for CAC/PIV digital signatures by setting an optional system property to override the default **glide.servlet.uri** setting.
-   **[Property value for digital signature using CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/property-value-cac-piv-signing.md)**  
Specify the method that will be used to identify and validate the user who has signed the PDF using the **com.snc.pdfsigning.validation.method** property.

**Parent Topic:**[Digital signature for PDF documents using CAC or PIV smart cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/document-management-services/digital-signature.md)

