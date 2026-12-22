---
title: Configure Financial Services Operations Integration with Verifi
description: Connect Financial Services Card Operations to the Verifi Cardholder Dispute Resolution Network \(CDRN\) API so that disputes with enrolled merchants become pre-dispute cases automatically.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/configure-financial-services-integration-with-verifi-cdrn.html
release: brazil
topic_type: task
last_updated: "2026-11-13"
reading_time_minutes: 3
keywords: [Verifi CDRN, pre-dispute resolution, configure integration]
breadcrumb: [Pre-dispute resolution configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure Financial Services Operations Integration with Verifi

Connect Financial Services Card Operations to the Verifi Cardholder Dispute Resolution Network \(CDRN\) API so that disputes with enrolled merchants become pre-dispute cases automatically.

## Before you begin

Financial Services Operations Integration with Verifi is installed.

Contact the Verifi Issuer Integration Team to obtain the following information before you start.

**Warning:** These values are environment-specific and must not be shared across UAT and Production.

|Item|Description|
|----|-----------|
|Issuer ID|Numeric identifier assigned to your organization within the CDRN platform. Included in every request header and JWT payload.|
|Shared Secret|32-character string used to sign the HMAC SHA-256 JWT. Treat as a password — store in ServiceNow Credential Store, never in plain text.|
|UAT Base URL|`https://verifiapitest.visa.com`|
|Production Base URL|`https://verifiapi.visa.com`|

Role required: sn\_bom\_credit\_card.admin or admin

## About this task

Set up the connection before you turn on the integration. No requests are sent to Verifi while the integration is turned off.

## Procedure

1.  [Configure the REST End Point](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-rest-end-point.md).

2.  [Import the TLS Certificate](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/import-the-tls-certificate.md).

3.  [Configure the Authentication Profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/configure-the-authentication-profile.md).

4.  If Card data security is installed, [Set up the Verifi Connection &amp; Credential Alias](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/set-up-verifi-connection-credential-alias.md).

    When Card data security is installed, the integration routes Verifi calls through it automatically, so this credential alias is required.

5.  If a dedicated service account runs the automated status checks and case closure, assign the Dispute Agent Connector \(sn\_bom\_credit\_card.dispute\_agent\_connector\) role to that account.

    This role grants the write access that automated operations need without full dispute agent permissions. Don't assign the Dispute Agent role to the service account.

6.  Set the number of cases included in each status check.

    Set this value before you activate the scheduled flow in the next step.

    1.  In the navigation filter, enter `sys_properties.list`.

    2.  Open the **sn\_fso\_intg\_verifi.cdrn\_bulk\_retrieval\_batch\_size** property.

    3.  In the **Value** field, enter the maximum number of cases to submit in each request to Verifi.

    4.  Select **Update**.

7.  Set the polling interval and activate the Verifi Queue Scheduler Flow.

    The flow is inactive when you install the application. Verifi doesn't send notifications when a merchant responds, so this flow is how dispute tasks receive merchant responses.

    1.  Navigate to **All** &gt; **Process Automation** &gt; **Flow Designer**.

    2.  Open Verifi Queue Scheduler Flow.

    3.  Select the trigger and set the repeat interval.

        Use an interval of 1, 3, or 6 hours, depending on your service level requirements for dispute handling.

    4.  Select **Done**, and then select **Activate**.

8.  Turn on the integration.

    Until you turn on the integration, no requests are sent to Verifi, and agents record merchant collaboration manually.

    1.  Change the application scope to Financial Services Card Operations.

    2.  Navigate to **All** &gt; **Card Operations** &gt; **Administration** &gt; **Properties**

    3.  Select **Enable Verifi integration**.

    4.  Select **Save**.


## Result

When an Alert Merchant task is created for a dispute with an enrolled merchant, the integration creates the CDRN case automatically.

