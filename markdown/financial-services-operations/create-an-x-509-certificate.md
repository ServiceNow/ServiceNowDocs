---
title: Create an X.509 Certificate
description: Create an X.509 certificate record in ServiceNow by uploading a Java Key Store \(JKS\) file and configuring the certificate settings. This enables secure authentication and encryption for Card Data Security applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/create-an-x-509-certificate.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [create x.509 certificate, x509 certificate, java key store certificate, upload jks file, validate certificate, system definition certificates, key store password, card data security certificate, certificate record creation]
breadcrumb: [Set up OAuth for Card Data Security, Card Data Security configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create an X.509 Certificate

Create an X.509 certificate record in ServiceNow by uploading a Java Key Store \(JKS\) file and configuring the certificate settings. This enables secure authentication and encryption for Card Data Security applications.

## Before you begin

Before you start, complete the following:

-   Create the JKS file for your connection. See [Create a JKS file](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/create-a-jks-file.md).
-   Role required: admin

## About this task

Complete this task once for each connection. For the values that differ by connection, see [Certificate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/tokenizer-connection-values.md).

## Procedure

1.  Navigate to **All** &gt; **System Definition** &gt; **Certificates**.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Value|
    |-----|-----|
    |**Name**|Certificate name for your connection|
    |**Application**|Card data security|
    |**Type**|Java Key Store|
    |**Notify on expiration**|Person or group to notify when the certificate expires|
    |**Short description**|Same value as **Name**|
    |**Key store password**|Password of the JKS file for your connection|

4.  Select **Save**.

5.  Select the attachments \[Omitted image "Form\_Attachment.png"\] icon and attach the JKS file for your connection.

6.  Under Related Links, select **Validate Stores/Certificates**.

    The **Expires in days** field shows a value.


## Result

A certificate record exists for your connection.

