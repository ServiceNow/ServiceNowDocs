---
title: Configure certificate attestation reviews
description: Send out emails to all certificate owners confirming their ownership or confirming they're no longer certificate owners at set intervals.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/configure-certificate-attestation.html
release: brazil
product: Discovery
classification: discovery
topic_type: task
last_updated: "0256-02-22"
reading_time_minutes: 1
breadcrumb: [Certificate attestation for certificate owners, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Configure certificate attestation reviews

Send out emails to all certificate owners confirming their ownership or confirming they're no longer certificate owners at set intervals.

## Before you begin

Role required: pki\_admin or admin

## Procedure

1.  Navigate to **System Definition** &gt; **Scheduled Jobs**.

2.  Select **Certificate Ownership Attestation Policy Processor**.

3.  Configure the fields to set when and how often the job runs.

    **Note:** The default settings are to run the job every month.

    |Field|Description|
    |-----|-----------|
    |Job name|Name of the attestation scheduled job.|
    |Schedule|Frequency at which the attestation job runs. The default is monthly.|
    |Exclusions|Users or groups excluded from receiving attestation emails.|
    |Due date|Date by which certificate owners must respond to the attestation email.|
    |Fallback user|User who receives the attestation email when no certificate owner is assigned.|
    |Email subject|Subject line of the attestation email sent to certificate owners.|
    |Statuses|Certificate statuses included in the attestation review.|

4.  Select **Update** or **Execute Now**.

    **Note:** You can test your attestation settings by executing them immediately to verify emails are sent to the configured users.


## Result

Email notifications are sent out to all certificate users based on the time and time intervals you set. As each user receives their notification of certificate ownership, they can attest or reject their ownership.

