---
title: Set up signature verification for catalog imports
description: Set up signature verification on the import instance so that it accepts catalog imports only when they are signed by an export instance that you trust.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/set-up-catalog-import-verification.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 6
keywords: [catalog import, signature verification, trusted signing keys]
breadcrumb: [Exporting and importing product catalog entities, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up signature verification for catalog imports

Set up signature verification on the import instance so that it accepts catalog imports only when they are signed by an export instance that you trust.

## Before you begin

Version 3.6.4 or later of the Export entities \(`sn_export_entities`\) application must be installed on both the export instance and the import instance. With an earlier version, every import fails with the error `VERIFY_ERROR`.

The Product Catalog Management Core application must be installed on the import instance.

You have the public key certificate \(a `.cer`, `.crt`, or `.pem` file\) and the key ID.

The sn\_kmf.cryptographic\_manager role must be granted to you explicitly. The admin role doesn't include it, and without it, importing the certificate doesn't create a module key. After you're granted the role, log out and log in again.

The application scope must be set to Global. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: admin and sn\_kmf.cryptographic\_manager

## About this task

Signature verification is on by default, and the import instance rejects every catalog import until you trust at least one key ID. To trust an export instance, store its public certificate in a Key Management Framework \(KMF\) cryptographic module on the import instance, and map the key ID that the export instance signs with to that module.

## Procedure

1.  Create a cryptographic module to hold the public certificate of the export instance.

    Use one cryptographic module for each export instance that you trust.

    1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **Create New**.

    2.  On the form, fill in the fields.

        |Field|Value|
        |-----|-----|
        |Module name|Name for the cryptographic module, for example `export_entities_verify`|
        |Crypto spec template|Default template|
        |Default module access policy value|Reject|

        The **Name** field is generated as `global.*module name*`, for example `global.export_entities_verify`. You enter this name in the trusted signing keys property later in the process.

    3.  Select **Submit**.

2.  Add a cryptographic specification to the module and import the public certificate of the export instance.

    Import the certificate of the cryptographic module that the export instance signs with. That module is named in the **sn\_export\_entities.api.signing\_crypto\_module** property on the export instance, and its certificate is named `*module name*_publicsigver`, where the module name includes the scope prefix, for example `global.export_entities_signing_publicsigver`. If you import any other certificate, every import fails with the error `BAD_SIGNATURE`, even when the key ID matches.

    If the cryptographic module already has an active key, the instance continues to use that key. To trust a different export key, create a new cryptographic module instead of importing the key into the current module.

    1.  On the cryptographic module form, select the **Crypto Specifications** tab, and then select **New**.

    2.  In the **Algorithm Definition** stage, fill in the fields and select **Next**.

        |Field|Value|
        |-----|-----|
        |Crypto purpose|Signature Verification|
        |Algorithm|RSA 2048 SHA 256|

    3.  In the **Lifecycle Definition** stage, select **Next**.

        Keep the default key life cycle rules unless your key rotation policy needs an expiration date.

    4.  In the **Key Origin** stage, fill in the fields and select **Next**.

        |Field|Value|
        |-----|-----|
        |Origin|Import from cer, crt, pem|
        |Key alias|Name for the key. For example, export\_entities\_verify\_key|

    5.  In the **Key Creation** stage, select **Import Key** and upload the certificate that you received from the export instance admin.

    6.  Select **Save**.

3.  On the cryptographic module form, select the **Module Keys** tab and open the key that you imported.

    The **Key lifecycle state** field shows Active.

    If the module has no key, the certificate import didn't create one because the sn\_kmf.cryptographic\_manager role wasn't granted explicitly. Get the role granted, log out and log in again, and then open the cryptographic specification and complete the **Key Creation** stage again.

4.  Add a module access policy so that the signature verification script can use the cryptographic module.

    Without this policy, the module rejects the verification script, because its **Default module access policy value** is Reject.

    1.  On the cryptographic module form, under **Related Links**, select **View access policies**.

    2.  Select **New**.

    3.  On the form, fill in the fields.

        |Field|Value|
        |-----|-----|
        |Policy name|Name for the policy, for example `Allow sn_export_entities.PayloadSignatureImpl`|
        |Crypto module|Cryptographic module that you created, for example global.export\_entities\_verify|
        |Type|Script|
        |Script table|Script Include \[sys\_script\_include\]|
        |Target script|PayloadSignatureImpl \(sn\_export\_entities\)|
        |Result|Track|
        |Active|Selected|

        Track allows the script to use the module and logs each use.

    4.  Select **Submit**.

5.  Publish the cryptographic module.

    1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **All** and open the cryptographic module that you created.

    2.  In the **Crypto module lifecycle state** field, select **Published**.

    3.  Select **Update**.

6.  Configure the system properties that map trusted key IDs to the cryptographic module and keep verification turned on.

    |Property|Value|
    |--------|-----|
    |sn\_prd\_pm.catalog\_transfer.trusted\_signing\_keys|JSON object that maps each trusted key ID to its cryptographic module. Empty by default.|
    |sn\_export\_entities.export\_import\_signature\_enabled|Same value as on the export instance. Default is true.|

    1.  Set the application scope to Product Catalog Management Core using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

    2.  Navigate to **All** and enter `sys_properties.list` in the navigation filter.

    3.  Open the **sn\_prd\_pm.catalog\_transfer.trusted\_signing\_keys** property, enter the key ID mapping in the **Value** field, and select **Update**.

        Enter a JSON object that maps each key ID to the **Name** of its cryptographic module. For example:

        ```
        {"instance1-export-rs256-1":"global.export_entities_verify",
         "instance1-export-rs256-2":"global.export_entities_verify",
         "instance2-export-rs256-1":"global.export_entities_verify_instance2"}
        ```

        Several key IDs can map to the same cryptographic module, which helps during key rotation. A key ID can be up to 128 characters and can contain letters, numbers, periods, underscores, colons, and hyphens. To stop trusting an export instance, remove its key ID from the property.

        Each key ID maps to only one cryptographic module, so each export instance needs its own key ID. If two export instances sign with the same key ID, ask the admin of one of them to set a different value in its **sn\_export\_entities.api.signing\_key\_id** property.

    4.  Set the application scope to Export entities using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

    5.  Open the sn\_export\_entities.export\_import\_signature\_enabled property, make sure that the **Value** field matches the value on the export instance, and select **Update**.

        The value is `true` by default, and the instance verifies every import. Setting it to `false` turns off verification.

7.  Test the setup by importing a catalog export from the export instance.

    1.  On the export instance, export the catalog entities.

    2.  Retrieve the signed export payload with a GET request to the Catalog Export API at `/api/sn_export_entities/{api_version}/export/job/{job_id}/data`.

        For more information, see [Catalog Import API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/catalog-import-api.md).

    3.  On the import instance, send the payload in a POST request to the Catalog Import API at `/api/sn_prd_pm/{api_version}/catalog_import/import`.

    The import returns status 200 with an outcome for each row.

    If the import fails, nothing is written, and the response shows the cause:

    -   400 `SIGNATURE_REQUIRED`: The payload has no signature while verification is on. Make sure that signing is set up on the export instance and that the sn\_export\_entities.export\_import\_signature\_enabled property has the same value on both instances.
    -   403 `SIGNATURE_INVALID` with reason `ALG_NOT_ALLOWED`: The signature algorithm isn't RS256. Ask the export instance admin to check the signing setup.
    -   403 `SIGNATURE_INVALID` with reason `KID_NOT_TRUSTED`: The key ID isn't in the trusted signing keys property, or the property is empty or isn't valid JSON. Check the property value that you entered in step 6.
    -   403 `SIGNATURE_INVALID` with reason `BAD_SIGNATURE`: The signature doesn't match the imported certificate, or the payload was changed after export. Make sure that the certificate imported in step 2 comes from the cryptographic module that the export instance signs with.
    -   403 `SIGNATURE_INVALID` with reason `VERIFY_ERROR`: The signature couldn't be verified. Check the `sn_export_entities` app version on both instances, and make sure that the module key is Active \(step 3\), the access policy is active \(step 4\), and the module is published \(step 5\).

## Result

The import instance verifies the signature of each catalog import against the public certificate of the matching export instance. Imports that are signed by a key that is not registered as trusted, or that fail verification, are rejected.

**Parent Topic:**[Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)

