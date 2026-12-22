---
title: Define a recipient list
description: Define recipient list to create list of users. Use the recipient list as the contact for a particular communication plan.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/incident-communications-management/define-recipient-list-icm.html
release: brazil
product: Incident Communications Management
classification: incident-communications-management
topic_type: task
last_updated: "2026-11-18"
reading_time_minutes: 1
breadcrumb: [Managing incident communications, Incident Communications Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Define a recipient list

Define recipient list to create list of users. Use the recipient list as the contact for a particular communication plan.

## Before you begin

Role required: sn\_comm\_management.comm\_plan\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **Incident Communication Management** &gt; **Contact Administration** &gt; **Recipient lists**.

    The existing recipient lists are displayed.

2.  Select **New**.

3.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Name of the recipient list.|
    |Type|Type of recipient.|
    |State|The state of the recipient list. The field is read-only.|

4.  In the Setup section, select any of the following **Method** to create the recipient list.

    -   Upload file - Upload an Excel file with the recipient information to create a recipient list. This list is static. You can use the **Download Template** link to download the template in excel file \(.xlsx\) format, fill the details and upload it using **Choose file** link.
    -   Dynamic condition - Use scripts or conditions to retrieve recipient information. When this option is selected, the following options are available.

        |Option|Description|
        |------|-----------|
        |Show script|Option to display the script field. You can add script to generate and retrieve recipient information.|
        |Table|Table from which recipient list information is retrieved.|
        |User field|User field on the selected table from where the recipient list information is retrieved|
        |Condition|User defined condition that must be met to retrieve the recipient list information.|

5.  Select **Submit**.


**Parent Topic:**[Managing incident communications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/incident-communications-management/working-with-inci-comm-mgmt.md)

