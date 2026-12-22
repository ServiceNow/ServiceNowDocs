---
title: Package the Apple Business private key
description: Convert the Apple Business private key into a PKCS12 key store \(.p12\), so Key Management Framework can import it.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/package-apple-business-key.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-12-03"
reading_time_minutes: 1
keywords: [Apple Business, private key, PKCS12, key store, OpenSSL]
breadcrumb: [Set up the Apple Business connection, Integrations and advanced configuration, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Package the Apple Business private key

Convert the Apple Business private key into a PKCS12 key store \(.p12\), so Key Management Framework can import it.

## Before you begin

-   You have the `.pem` private key file from Apple Business. For information about generating the private key, see the Create an Apple Business API account topic in the [Apple Business User Guide](https://support.apple.com/en-mo/guide/business/welcome/web).
-   You have a computer with OpenSSL. OpenSSL is built into macOS and most Linux distributions.

Role required: none

## About this task

You complete this task on a computer, outside Apple Business and outside your ServiceNow instance.

## Procedure

1.  In the folder that holds the key file, create a self-signed certificate by replacing `AuthKey_XXXXXXXXXX.pem` with your file name.

    ```
    openssl req -new -x509 -key AuthKey_XXXXXXXXXX.pem -subj "/CN=Apple Business API key" -days 3650 -sha256 -out apple-business-cert.pem
    ```

    The key store requires a certificate next to the key. Apple doesn't receive the certificate, so its name and dates don't matter.

2.  Package the key and certificate in a PKCS12 key store.

    ```
    openssl pkcs12 -export -inkey AuthKey_XXXXXXXXXX.pem -in apple-business-cert.pem -name apple-business -keypbe PBE-SHA1-3DES -certpbe PBE-SHA1-3DES -macalg sha1 -out apple-business-key.p12
    ```

    OpenSSL asks for a password twice. Choose a strong password and note it, because you enter it when you import the key.

    -   The key store entry must be named `apple-business`, because the spoke requires that name.
    -   The key store must use the 3DES and SHA-1 PKCS12 format. Key Management Framework can't open the AES format that OpenSSL 3 creates by default. It reports `Failed to open keystore using the provided password` even when the password is right.
3.  Check the key store and enter the password when asked.

    ```
    openssl pkcs12 -in apple-business-key.p12 -nokeys -info
    ```

    The output includes `friendlyName: apple-business` and `pbeWithSHA1And3-KeyTripleDES-CBC`.

    If the output does not include these values, the key store was created with different options. Create the key store again with the command in the previous step.


## What to do next

To import the key store into your instance, see [Import the Apple Business key into Key Management Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/import-apple-business-key.md).

**Parent Topic:**[Set up the Apple Business connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/apple-business-connection-setup.md)

