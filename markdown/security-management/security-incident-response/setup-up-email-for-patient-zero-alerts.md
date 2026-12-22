---
title: Set up email alerts for Patient 0 events
description: Configure Zscaler Internet Access product to identify and scan for unknown, potentially malicious files, such as Patient 0 events so that you can protect your network from malicious files.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/setup-up-email-for-patient-zero-alerts.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-11-27"
reading_time_minutes: 1
keywords: [Patient 0, Patient 0 alerts, email alerts, malicious files, unknown files, alert subscription, inbound email configuration, email receiving, SMTP, ServiceNow SMTP, Zscaler Internet Access, Publish Alerts, network security, threat detection]
audience: administrator
breadcrumb: [Security Incident Response integration with Zscaler, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
category: Security
---

# Set up email alerts for Patient 0 events

Configure Zscaler Internet Access product to identify and scan for unknown, potentially malicious files, such as Patient 0 events so that you can protect your network from malicious files.

## Before you begin

Role required: sn\_si.admin, Zscaler Internet Access admin

## About this task

Patient 0 is an alert class that includes an unknown file that has been permitted to download but is found to be malicious. The patient 0 event is classified as critical. You can set up the ServiceNow AI Platform to receive email alerts at regular intervals for Patient 0 events.

## Procedure

1.  Navigate to **All** &gt; **System Mailboxes** &gt; **Administration** &gt; **Email Properties**.

2.  In the Inbound Email Configuration section, select the **Email receiving enabled** option.

3.  Select **Save**.

4.  Navigate to **All** &gt; **System Mailboxes** &gt; **Administration** &gt; **Email Accounts**.

5.  Select the **ServiceNow SMTP** email account.

    Note the user name. The user name that is identified here is the ServiceNow AI Platform email address that you use to configure in Zscaler for Patient 0 alerts.

6.  Log in to the Zscaler Internet Access administration portal.

    **Note:** For more information on the Zscaler Internet Access administration portal, see the [Zscaler documentation](https://help.zscaler.com/zia/configuring-patient-0-alert).

7.  Navigate to **Administration** &gt; **Alerts** &gt; **Publish Alerts**.

8.  Select **Add Alert Subscription**.

9.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Email|ServiceNow AI Platform SMTP account email address.|
    |Description|Field for adding more details about the Patient 0 alerts.|

10. Select **Save**.


