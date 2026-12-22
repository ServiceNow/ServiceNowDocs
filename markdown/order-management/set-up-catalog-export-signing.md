---
title: Set up signing for catalog export payloads
description: Set up signing on the export instance so that catalog export payloads are signed with RS256 by using a key in a Key Management Framework \(KMF\) cryptographic module, and the import instance can verify where they came from.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/set-up-catalog-export-signing.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 6
keywords: [catalog export, payload signing, KMF]
breadcrumb: [Exporting and importing product catalog entities, Maintaining and scaling the product catalog, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up signing for catalog export payloads

Set up signing on the export instance so that catalog export payloads are signed with RS256 by using a key in a Key Management Framework \(KMF\) cryptographic module, and the import instance can verify where they came from.

## Before you begin

The same version of the `sn_export_entities` application must be installed on both the export and the import instance.

After you were granted the sn\_kmf.cryptographic\_manager or sn\_kmf.admin role for this task, log out and log in again so that the role takes effect.

The application scope must be set to Global. You can change the application scope using the application picker \[Omitted image "globe-outline-24.svg"\] Alt text: in the Unified Navigation bar.

Role required: sn\_kmf.cryptographic\_manager or sn\_kmf.admin

## About this task

Export payloads are signed with a private key that Key Management Framework \(KMF\) generates and keeps in a cryptographic module on the export instance. The private key never leaves the module, and import instances get only the matching public certificate.

Before you start, choose a module name, a key alias, and a key ID that identifies this export instance. Choose them once. Import instances use the key ID and the certificate, so changing them later means updating every import instance.

## Procedure

1.  Create the cryptographic module that holds the signing key.

    1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **Create New**.

    2.  On the form, fill in the fields.

        |Field|Value|
        |-----|-----|
        |Module name|Name of the cryptographic module, for example export\_entities\_signing.|
        |Crypto spec template|Default template. Leave the value as is.|
        |Default module access policy value|Reject, so that only scripts with a module access policy can use the key.|

        The Name field is auto-populated in the `global.*module name*` format. For example, global.export\_entities\_signing. You need this full name for the module access policy and the signing properties.

    3.  Select **Submit**.

2.  Create the cryptographic specification that generates the signing key pair for the module.

    1.  Navigate to **All** &gt; **Key Management** &gt; **Cryptographic Modules** &gt; **All** and open the cryptographic module that you created.

    2.  On the **Crypto Specifications** tab, select **New**.

    3.  On the **Algorithm Definition** stage, fill in the fields and select **Next**.

        |Field|Value|
        |-----|-----|
        |Crypto purpose|Signature Generation|
        |Algorithm|RSA 2048 SHA 256. The default is RSA 4096 SHA 512, which import instances can't verify as RS256.|
        |Enroll module for resource exchange|Cleared|

    4.  On the **Lifecycle Definition** stage, keep the default key life cycle values and select **Next**.

    5.  On the **Key Origin** stage, fill in the fields and select **Next**.

        |Field|Value|
        |-----|-----|
        |Origin|Servicenow, the default. The key pair is generated on the instance, so the private key never exists in a file outside it. Don't select Import from PKCS12.|
        |Key alias|Alias of the key, for example export\_entities\_signing\_key.|

    6.  On the **Key Creation** stage, leave the **Auto generate key** check box cleared and select **Generate Key**.

    The Cryptographic Module form opens. On the **Module Keys** tab, two keys with your key alias are in the **Active** state: a Private Signature Generation Key and a Public Signature Verification Key.

3.  Create a module access policy so that the export signing script can use the cryptographic module.

    The cryptographic module rejects any script that doesn't have a module access policy.

    1.  Navigate to **All** &gt; **Key Management** &gt; **Module Access Policies** &gt; **All**.

    2.  Open the AutoGen-script-&lt;sys\_id&gt;-&lt;module name&gt; policy for your cryptographic module if the list has one, or select **New** to create one.

        This policy is added with the result Reject when the signing script calls the module before the module has a policy. Edit it instead of creating a second policy, because a second policy for the same script is rejected with the error `MAP Conflict`.

    3.  On the form, fill in the fields.

        |Field|Value|
        |-----|-----|
        |Policy name|Name of the policy, for example Allow sn\_export\_entities.PayloadSignatureImpl.|
        |Crypto module|Full name of the cryptographic module, for example global.export\_entities\_signing.|
        |Type|Script|
        |Script table|Script Include \[sys\_script\_include\]. Select the table before you select the target script, because changing the table clears the Target script field.|
        |Target script|PayloadSignatureImpl \(sn\_export\_entities\)|
        |Check script version|Cleared, so that the policy still matches after the Export entities application is updated.|
        |Result|Track. This result grants access and logs each use.|
        |Active|Selected|

    4.  Select **Submit**, or **Update** if you opened an existing policy.

4.  Set the signing properties so that export jobs sign each payload with your cryptographic module and key ID.

    If any of these properties is wrong, export jobs fail with the error `SIGNING_KEY_UNAVAILABLE` or aren't signed.

    1.  Navigate to **All** and enter `sys_properties.list` in the navigation filter.

    2.  Filter the list to show the properties whose name starts with `sn_export_entities`.

    3.  Select **To edit this record click here** in the banner if a property form is read-only.

        The properties belong to the Export entities application.

    4.  Set each property to the value mentioned in the following table and select **Update**.

        |Property|Value|
        |--------|-----|
        |sn\_export\_entities.api.signing\_crypto\_module|Full name of the cryptographic module, including the scope prefix, for example global.export\_entities\_signing.|
        |sn\_export\_entities.api.signing\_key\_id|Key ID that you chose. Each import instance maps this key ID to its verification cryptographic module.|
        |sn\_export\_entities.export\_import\_signature\_enabled|true, the default. If the value is false, export jobs aren't signed and the export data contains no signature.|

5.  Download the public certificate that import instances use to verify your payloads.

    1.  Navigate to **All** and enter `sys_certificate.list` in the filter.

    2.  Open the &lt;module name&gt;\_publicsigver certificate, for example global.export\_entities\_signing\_publicsigver.

    3.  In **Manage Attachments**, select the .cer file to download it.

    4.  Give the certificate and the key ID to the admin of each import instance.

        Share only the public certificate. The private key stays in the cryptographic module on the export instance.

        The certificate expires two years after you generate the key. Before it expires, generate a new key pair and give the new certificate to each import instance, or imports fail with the error `BAD_SIGNATURE`.

6.  Run the self-test to confirm that the export instance signs a test payload and verifies the signature with the same cryptographic module.

    1.  Navigate to **All** &gt; **System Definition** &gt; **Scripts - Background**.

    2.  In the **Run Script in scope** list, select **sn\_export\_entities**.

    3.  Enter the following script and select **Run Script**.

        ```
        // Run in Scripts - Background, scope: sn_export_entities
        var MODULE = gs.getProperty('sn_export_entities.api.signing_crypto_module', '');
        var KID = gs.getProperty('sn_export_entities.api.signing_key_id', '');
        gs.info('signature_enabled = ' + gs.getProperty('sn_export_entities.export_import_signature_enabled'));
        gs.info('module = ' + MODULE + ', kid = ' + KID);
        var signed = new PayloadSignatureSigner().sign({ selftest: true }, []);
        gs.info('sign -> alg=' + signed.signature.alg + ', kid=' + signed.signature.kid +
            ', value length=' + signed.signature.value.length);
        var trusted = {};
        trusted[KID] = MODULE;
        var r = new PayloadSignature().verify({ selftest: true }, [], signed.signature, trusted);
        gs.info('verify -> ' + JSON.stringify(r));
        ```

    The output includes `verify -> {"valid":true,...}` and a signature value length of 344 characters.

    If the output shows the error `SIGNING_KEY_UNAVAILABLE`, check the system log entries with the source sn\_export\_entities. The entry names the cause: the cryptographic module or key ID isn't set in the signing properties, or the cryptographic module raised an error because of the module access policy or the key.

    If the script stops with the error `Illegal access to package_private script include`, run it again in the sn\_export\_entities scope.

7.  Check that a real export is signed.

    1.  Run an export job with the Catalog Export API.

        For more information, see [Catalog Export API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/catalog-export-api.md).

    2.  Send a GET request to `/api/sn_export_entities/{api_version}/export/job/{job_id}/data` for the job.

    The response body contains a signature object with the alg value RS256, the kid, and the signature value, and the X-Signature-\* response headers carry the same values.


## Result

The export instance signs the catalog export payloads that it produces.

## What to do next

[Set up signature verification for catalog imports](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/set-up-catalog-import-verification.md).

**Parent Topic:**[Exporting and importing product catalog entities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/export-import-product-catalog-entities.md)

