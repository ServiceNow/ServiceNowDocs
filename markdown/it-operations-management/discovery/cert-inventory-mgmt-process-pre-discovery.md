---
title: Pre-discovery phase
description: The pre-discovery phase involves preparatory steps, such as defining scanning parameters and configuring credential details, for a smooth initiation of the certificate discovery process.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/cert-inventory-mgmt-process-pre-discovery.html
release: brazil
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Process flow, Explore, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Pre-discovery phase

The pre-discovery phase involves preparatory steps, such as defining scanning parameters and configuring credential details, for a smooth initiation of the certificate discovery process.

## Discovery via Ports

The port probe \(tls\_ssl\_certs\) automatically scans 14 default preauthorized ports.

-   Typical ports for SSL: 443, 8443, 9443, 636 \(ldaps\), 993 \(imaps\), 995 \(popssl\), 989, 990
-   StartTLS ports: 25 \(smtp\), 110, 143, 389, 21, 587 \(smtp\)

As part of the CI Discovery process during Shazzam, the MID Server uses scanners to gather certificate chain information from the IP port number and capturing diverse attributes, including the certificate hierarchy. The MID Server then transforms these certificates into an XML payload, sharing it with the instance. The Shazzam sensor, in turn, detects the ECC queue entry and inserts a new record into the Discovered Certificate \(sn\_disco\_certmgmt\_certificate\_history\) table.

The following fields are pulled from the XML payload and verified in java code from the Shazzam TLS port probe for discovered certificates: certificate id, revocation\_status, subject, issuer, sans/, is\_self\_signed, is\_ca, valid\_from, valid\_to, signature\_algorithm, fingerprint\_algorithm, key\_size, serial\_number, and version.

## Discovery via URL

The Certificate URL \(sn\_disco\_certmgmt\_cert\_url\) table holds a list of URLs to target for certificate discovery. Each record also has an optional reference to the Unique Certificate \(cmdb\_ci\_certificate\) table, to see what certificate is related to the given URL definition. The necessary parameters from the Discovery Schedule are combined to create and initialize the Discovery status. The URL Certificate Scan \(URLCertificateScanProbe\) probe discovers the certificate chain for each URL in the batch. It outputs an XML payload containing the certificate chain for each certificate. It also adds a new record into the Discovered Certificate \(sn\_disco\_certmgmt\_certificate\_history\) table.

## Discovery via Import Certificates \(Version 1.1.7 Certificate Inventory and Management\)

The Import certificates are discovered through the Import SSL Certificate pattern, which relies on the following parameters.

-   Host name/IP where the certificates are hosted
-   Folder where certificates are located
-   TLS\_keepOriginalCertificate: Setting this parameter to true may lead to increased payload size, potentially causing out-of-memory issues.
-   **temp\_certificates\_folder**: The temporary folder on the MID Server where files are temporarily copied.

**Note:** Auto-select MID Server option is NOT supported for Windows and Linux mid combinations. If the MID Server is used for storing the original certificates files, then Host name/IP should be set to blank or localhost and the particular MID Server should be selected for the Discovery schedule.

## Discovery via CA authority \(Version 1.1.7 Certificate Inventory and Management\)

After the Certificate Inventory and Management credential is set up with either GoDaddy, DigiCert, Entrust, or Sectigo Certificate Authority and the Discovery schedule runs, the specific CA pattern makes REST API calls to \(GoDaddy, DigiCert, Entrust, or Sectigo\), collects certificate information, retrieves the list of certificates, and stores it in the cmdb\_ci\_certificate, certificate\_domain, and sys\_attachment tables.

ca\_api\_url and ca\_api\_version are optional parameters. If these parameters are left empty inside pattern parameters, default values will be used. The default values include:

-   DigiCert - Certificate Management \(ca\_api\_version = v2, ca\_api\_url = `https://certcentral.digicert.com/services/`\)
-   Entrust - Certificate Management \(ca\_api\_version = v2, ca\_api\_url = https://api.entrust.net/enterprise/\)
-   GoDaddy - Certificate Management \(ca\_api\_version = v1, ca\_api\_url = https://api.godaddy.com/\)
-   Sectigo - Certificate Management \(ca\_api\_version = v1, ca\_api\_url = https://cert-manager.com/api/ssl/\)

The arguments for GoDaddy, DigiCert, Entrust, and Sectigo patterns are as follows. Starting from Version 1.2.0, you have the capability to scan Sectigo and Entrust Certificate Authorities \(CAs\).

-   **ca\_api\_url**: The base URL for the CA REST API. If left empty, the default value for the selected CA is used.
-   **ca\_api\_version**: The API version for the selected CA. If left empty, the default value for the selected CA is used.
-   **start\_offset**: The offset position for reading certificates from CA authorities, with a default value of 0.
-   **limit**: The number of certificates to be read from the start\_offset, with a default value of 1500.
-   **credentialsAlias**: The name of the credential alias or tag linked to the CA credentials, added in the serverless execution pattern configuration.

    If the **TLS\_keepOriginalCertificate** parameter is set to true, the certificate file is attached to the Certificate CI. This may increase payload size, potentially causing out-of-memory issues.

-   **include\_cert\_status** \(Sectigo: **includeCertStatus**\): A parameter for specifying additional certificate states to discover, in addition to the defaults.

<table id="table_oxz_j2d_j1c"><thead><tr><th>

Certificate Authority

</th><th>

Default States Discovered

</th></tr></thead><tbody><tr><td>

Sectigo

</td><td>

-   Issued
-   Expired


</td></tr><tr><td>

DigiCert and GoDaddy

</td><td>

-   Issued
-   Expired
-   Revoked
-   Canceled


</td></tr><tr><td>

Entrust

</td><td>

-   Active
-   Expired
-   Revoked


</td></tr></tbody>
</table>    You can include multiple certificate statuses by separating each with commas.


**Note:** The State field in the Unique Certificate \(cmdb\_ci\_certificate\) table denotes the life cycle state of the certificate, not the raw state returned by the CA through the API. The following rules apply when mapping CA status values to the State field:

-   A CA status of **active** maps to **Issued**.
-   CA status values of **revoked**, **installed**, and **retired** retain their value.
-   Any other CA status value maps to **other**.

The State field doesn't include an expired value. To identify certificates that have expired, use the Valid to value rather than the State value.

After the pre-discovery phase is complete, move on to the [post-discovery phase](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/discovery/cert-inventory-mgmt-process-post-discovery.md).

