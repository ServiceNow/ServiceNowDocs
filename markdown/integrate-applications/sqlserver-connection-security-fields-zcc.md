---
title: Microsoft SQL Server connection security configuration fields
description: Fields that appear under Connection security configurations on the New Microsoft SQL Server Connection form depending on the selected SSL mode.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/sqlserver-connection-security-fields-zcc.html
release: brazil
topic_type: reference
last_updated: "2026-09-30"
reading_time_minutes: 1
keywords: [Microsoft SQL Server, SSL, connection security configurations, zero copy connector]
breadcrumb: [Connection form fields, Reference, Zero Copy Connectors, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Microsoft SQL Server connection security configuration fields

Fields that appear under Connection security configurations on the New Microsoft SQL Server Connection form depending on the selected SSL mode.

## SSL mode: TLS \(verify-ca\)

|Condition|Field|Description|
|---------|-----|-----------|
|Server Certificate Source: Default \(JVM CA\)|—|No additional fields.|
|Server Certificate Source: Custom CA|Store type|Format of the truststore. Confirmed values: PEM, JKS, PKCS12.|
|Server Certificate Source: Custom CA|Truststore|File containing the certificate\(s\) used to verify the Microsoft SQL Server server's identity. Required for all Store type values.|
|Server Certificate Source: Custom CA|Truststore password|Password for the truststore file. Required when Store type is JKS or PKCS12; not required when Store type is PEM.|

## SSL mode: mTLS

|Condition|Field|Description|
|---------|-----|-----------|
|Store type: PEM|Keystore password|Password for the client certificate/private key. Not required when Store type is PEM.|
|Store type: PEM|Client Certificate|File containing the client certificate presented to the Microsoft SQL Server server. Required.|
|Store type: PEM|Client private key|File containing the client private key paired with the Client Certificate. Required.|
|Store type: JKS or PKCS12|Keystore password|Password for the keystore file. Required.|
|Store type: JKS or PKCS12|Keystore|File containing the client certificate and private key in a single keystore container. Required.|
|\(any Store type\)|Server Certificate Source|Confirmed values: Default \(JVM CA\), Custom CA.|
|Server Certificate Source: Custom CA|Truststore|File containing the certificate\(s\) used to verify the Microsoft SQL Server server's identity. Required.|
|Server Certificate Source: Custom CA|Truststore password|Password for the truststore file. Required when Store type is JKS or PKCS12; not required when Store type is PEM.|

**Parent Topic:**[Connection form fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/connection-form-fields-zcc.md)

**Related topics**  


[Create a Microsoft SQL Server connection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/create-sqlserver-connection-zcc.md)

