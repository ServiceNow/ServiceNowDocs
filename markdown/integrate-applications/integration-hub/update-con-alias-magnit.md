---
title: Edit Magnit OAuth
description: Automatically create application registry, credentials, and connections by editing the Magnit OAuth form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/update-con-alias-magnit.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Magnit Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Edit Magnit OAuth

Automatically create application registry, credentials, and connections by editing the Magnit OAuth form.

## Before you begin

-   Request an Integration Hub subscription.
-   Activate the Magnit spoke.
-   Role required: admin.

**Note:** A default record of Connection &amp; Credential aliases is available on activating the Magnit spoke.

## Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases**.

2.  Open the record for the Magnit spoke.

3.  Click the **Create New Connection &amp; Credential** related link.

4.  In the Create Connection and Credential record window, fill in the fields:

    |Field|Description|
    |-----|-----------|
    |Connection Name|Name to uniquely identify the connection record.|
    |Connection URL|URL of the Magnit instance.|
    |Credential Name|Name to uniquely identify the credential record.|
    |OAuth Name|Name to identify the application registry record.|
    |OAuth Client ID|Client ID that is received from Magnit.|
    |OAuth Client Secret|Client secret that is received from Magnit.|
    |OAuth Token URL|Token Generation URL|

5.  Click **Create and Get OAuth Token**.

6.  Enter **Username** and **Password**.

7.  Click **Get OAuth Token**.


