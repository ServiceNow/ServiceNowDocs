---
title: Use bulk certificate upload
description: In Certificate Inventory and Management version 1.2.0 and later, you can import up to 5000 SSL certificates in bulk using a single .xlsx file.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/run-cert-inventory-mgmt-bulk-url.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [Visibility to TLS certificates, Configure, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Use bulk certificate upload

In Certificate Inventory and Management version 1.2.0 and later, you can import up to 5000 SSL certificates in bulk using a single .xlsx file.

## Before you begin

Role required: pki\_user or pki\_admin

The default admin is assigned both the pki\_user and pki\_admin roles. The users with the following roles have access to bulk certificate upload.

-   sn\_disco\_certmgmt.pki\_user
-   sn\_disco\_certmgmt.pki\_admin

## Procedure

1.  Navigate to **All** &gt; **Certificate Management** &gt; **Bulk Upload Certificates**.

2.  From the Bulk Upload page, select **Download Template File** \(.xlsx\) to download the `sample_cmdb_ci_certificate.xlsx` file.

3.  Open the downloaded `sample_cmdb_ci_certificate.xlsx` file.

4.  Add the SSL certificate properties into the corresponding columns, using the sample rows as a guide.

    Each row in the file corresponds to one CI certificate. For a description of each column, see [Bulk certificate upload template fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/bulk-certificate-upload-template-fields.md).

    The file must contain all 23 column headers. If any header is missing, the upload is rejected with HTTP 400 "Incorrect Headers". Extra columns are allowed.

    The following 13 fields must have a value in every row. Rows with an empty value in any of these fields are skipped and counted as errors:

    -   **root\_issuer** — for chain relationships, enter the fingerprint of the root certificate; for self-signed certificates, enter the certificate's own fingerprint
    -   **issuer** — enter the fingerprint of the issuing certificate; for self-signed certificates, enter the certificate's own fingerprint
    -   **subject\_common\_name**
    -   **issuer\_common\_name**
    -   **fingerprint** — if any row's fingerprint ends with `_ServiceNowSample`, the entire file is rejected
    -   **issuer\_distinguished\_name**
    -   **subject\_distinguished\_name**
    -   **fingerprint\_algorithm**
    -   **valid\_to** — must be an epoch number
    -   **valid\_from** — must be an epoch number and must not be later than **valid\_to**
    -   **signature\_algorithm**
    -   **key\_size**
    -   **state** — must be one of: `issued`, `installed`, `revoked`, `retired`, or `other` \(any case\)
    The following 10 columns must be present in the file but can have empty cells: **subject\_country**, **subject\_email**, **subject\_organization**, **subject\_organizational\_unit**, **subject\_state**, **subject\_locality**, **serial\_number**, **version**, **subject\_alternative\_name**, and **is\_ca**. An empty **is\_ca** cell is treated as false.

5.  Delete the sample rows and then save the `sample_cmdb_ci_certificate.xlsx` file.

6.  Navigate back to the Bulk Upload Certificates form.

7.  Select **Browse File** and choose the updated `sample_cmdb_ci_certificate.xlsx` file.

8.  Select **Upload**.


## Result

If any errors occur while uploading, a warning message and a link to the error logs appear. Only users with the admin role can view these logs. Rows are skipped and counted as errors when a required field is empty, **valid\_from** is later than **valid\_to**, or **state** contains an unrecognized value.

After the file is successfully uploaded, a success message appears with a **View All** redirect link. You can view a list of the certificates added to the Unique Certificate \[cmdb\_ci\_certificate\] table.

