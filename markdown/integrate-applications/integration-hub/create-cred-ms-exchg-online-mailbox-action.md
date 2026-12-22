---
title: \(Optional\) Create a Windows credential as a fallback for the Microsoft Exchange Online Mailbox actions
description: A Windows credential \(user name and password\) on the Microsoft Exchange Online spoke MID connection is optional. The Mailbox actions use it only when certificate-based authentication isn’t configured or its sign-in fails.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/integration-hub/create-cred-ms-exchg-online-mailbox-action.html
release: brazil
product: Integration Hub
classification: integration-hub
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 1
breadcrumb: [Configure certificate-based authentication for the Microsoft Exchange Online spoke Mailbox actions, Set up Microsoft Exchange Online spoke, Microsoft Exchange Online Spoke, Integration Hub spokes, Build integrations, Integration Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# \(Optional\) Create a Windows credential as a fallback for the Microsoft Exchange Online Mailbox actions

A Windows credential \(user name and password\) on the Microsoft Exchange Online spoke MID connection is optional. The Mailbox actions use it only when certificate-based authentication isn’t configured or its sign-in fails.

## Before you begin

-   Make sure that MID Server is setup and configured
-   For this fallback only: ExchangeOnlineManagement module version 3.6.x or earlier on the MID Server host.
-   A non-MFA Exchange admin account whose user name \(UPN\) has at most 40 characters.
-   Role required: admin

## About this task

**Important:** User name and password sign-in doesn’t work for accounts with MFA or with ExchangeOnlineManagement module version 3.7.0 and later, and Microsoft is removing it from Exchange Online PowerShell. Use certificate-based authentication. After Look up MailBox succeeds with the certificate, remove the credential from the connection. While a credential is attached, a broken certificate setup is hidden by the fallback.

## Procedure

1.  Navigate to **All** &gt; **Connections &amp; Credentials** &gt; **Credentials**.

2.  Click **New**.

    The system displays this message: `What type of Credentials would you like to create?`

3.  Select **Windows Credentials**.

4.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name to uniquely identify the record. For example, MS Exchange Online Mailbox Cred.|
    |Active|Option to actively use the credential record.|
    |User name|UPN or login ID of the Entra ID user.|
    |Password|Password of the Entra ID user.|
    |Applies to|Option to specify if the credential applies to all MID Servers in your network, or to one or more **Specific MID servers**. Specify the MID Servers that should use this credential in the **MID servers** field.|
    |Order|Order to apply this credential. For example, `100`.|
    |Credential alias|Credential alias associated with the spoke.|

5.  Right-click the form header and click **Submit**.


## Result

A Windows Credential record is created for the Microsoft Exchange Online spoke Mailbox actions.

