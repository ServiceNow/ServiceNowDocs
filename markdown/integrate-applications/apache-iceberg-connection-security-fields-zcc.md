---
title: Apache Iceberg connection security fields
description: Fields that appear on the Apache Iceberg Connection form depending on the selected object storage system and metastore type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/apache-iceberg-connection-security-fields-zcc.html
release: brazil
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 2
keywords: [Apache Iceberg, S3-Compatible, connection security, zero copy connector, TLS, truststore]
breadcrumb: [Connection form fields, Reference, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Apache Iceberg connection security fields

Fields that appear on the Apache Iceberg Connection form depending on the selected object storage system and metastore type.

## S3 storage connection security type

This field appears when **S3-Compatible** is selected as the object storage system. Select the connection security type to use with your S3-compatible storage system.

|Option|Description|
|------|-----------|
|Default|Connect without TLS. No additional certificate configuration is required.|
|TLS|Connect using TLS. Select this option if your S3-compatible storage server requires certificate-based security. Additional truststore fields appear when this option is selected.|

When **TLS** is selected, the following fields appear:

<table id="table_iceberg_s3_truststore"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Select truststore type

</td><td>

Format of the truststore file. The available options are: -   **PEM** — Base64-encoded certificate file with .pem extension.
-   **JKS** — Java-specific keystore format for storing certificates, with .jks extension.
-   **PKCS12** — Standard format for storing certificates and private keys, with .p12 extension.

</td></tr><tr><td>

TrustStore file

</td><td>

Truststore file containing the certificates for your S3-compatible storage system. Upload the file by selecting **Attach TrustStore file**, or copy and paste the contents of the file.

</td></tr><tr><td>

Truststore password

</td><td>

Password associated with the truststore file.

</td></tr></tbody>
</table>## Metastore connection security type

This field appears when **Polaris \(REST Catalog\)** is selected as the metastore type. Select the connection security type to use with your REST catalog metastore.

|Option|Description|
|------|-----------|
|Default|Connect without TLS. No additional certificate configuration is required.|
|TLS|Connect using TLS. Additional truststore fields appear when this option is selected.|
|MTLS|Connect using mutual TLS \(mTLS\), which requires both the client and server to authenticate with certificates. Additional truststore fields appear when this option is selected.|

When **TLS** or **MTLS** is selected, the following fields appear:

<table id="table_iceberg_metastore_truststore"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Select truststore type

</td><td>

Format of the truststore file. The available options are: -   **PEM** — Base64-encoded certificate file with .pem extension.
-   **JKS** — Java-specific keystore format for storing certificates, with .jks extension.
-   **PKCS12** — Standard format for storing certificates and private keys, with .p12 extension.

</td></tr><tr><td>

TrustStore file

</td><td>

Truststore file containing the certificates for your metastore. Upload the file by selecting **Attach TrustStore file**, or copy and paste the contents of the file.

</td></tr><tr><td>

Truststore password

</td><td>

Password associated with the truststore file.

</td></tr></tbody>
</table>**Parent Topic:**[Connection form fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/connection-form-fields-zcc.md)

**Related topics**  


[Create an Apache Iceberg connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-apache-iceberg-connection-primary.md)

