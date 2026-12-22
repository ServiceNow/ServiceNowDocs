---
title: Use the script editor to format LogRhythm values
description: In addition to the directly mapped fields from the pulled alarm values, and the alarm values you enter manually, you can use the script editor to format field values on the security incident during the mapping step which is optional.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/add-scripted-values-logrhythm.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: task
last_updated: "2026-12-04"
reading_time_minutes: 3
keywords: [LogRhythm, script formatting, security incident response]
breadcrumb: [Additional configurations for the LogRhythm integration, LogRhythm Overview, Security Incident Response integrations, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Use the script editor to format LogRhythm values

In addition to the directly mapped fields from the pulled alarm values, and the alarm values you enter manually, you can use the script editor to format field values on the security incident during the mapping step which is optional.

## Before you begin

Role required: sn\_si.admin

The script editor changes the values of a LogRhythm alarm so the values that are mapped to the `Priority` and `Category` fields on the security incident are supported.

## About this task

In certain cases, if LogRhythm alarm values are mapped to the `Priority` and `Category` fields on the security incident, you may want to edit the mapped values. If you want to translate the value of a LogRhythm alarm to a value that is supported by the `Priority` or `Category` fields on the security incident, use the script editor.

## Procedure

1.  With the mapping form displayed, in the SIR Incident Field Mapping section, click the bracket icon `[{}]` to open the script editor.

    \[Omitted image "logrhythm-map-alarm.png"\] Alt text: Bracket icon used to open the script editor.

    The default values are included for the `Priority` and `Category` fields on the security incident. You can edit these values.

    For this example, in the open editor, verify that **Priority** is displayed in the **Destination Field** choice list, as shown in the following figure. Note that this field is the security incident priority, not the LogRhythm risk-based priority.

    \[Omitted image "lr-script-editor.png"\] Alt text: Script editor for the Priority field.

    In certain instances, a script include may be appropriate for the `Priority` field. For a LogRhythm alarm, for example, a risk-based priority score is assigned a value between 0-100. However, in the ServiceNow AI Platform, the priority field on a security incident supports values between 1-5. As illustrated in the preceding figure, a script include translates the LogRhythm alarm field values to the appropriate values supported by the field on the security incident in the ServiceNow AI Platform.

    In this example for the `Priority` field, if the LogRhythm alarm value is `80` or greater, `1` is displayed in the security incident field \(`Priority`\). This value translates to a `Critical` priority in the security incident. If there is no value for the alarm, the field on the security incident is set to null.

2.  Enter any changes, and click **Update** to save your changes.

    The LogRhythm Field Translations table is displayed.

3.  Close the table to return to the Mapping form.

    The following figure shows the script editor with `Category` selected in the Destination Field choice list.

    \[Omitted image "profiletranslationscript01\_\_category\_script.png"\] Alt text: Script editor for the Category field on the security incident.

4.  If you want to add a new field to the Field Translations list, follow these steps to add a new record.

    1.  With the mapping form displayed, in the SIR Incident Field Mapping section, click the **Click here** link.\[Omitted image "profilemapping\_script\_click\_link.png"\] Alt text: Click here link to script editor highlighted.

        The LogRhythm Field Translation list with the `priority` and `category` destination fields are displayed.

    2.  Click New.

        \[Omitted image "lr\_field\_translation.png"\] Alt text: New button highlighted on LogRhythm Field Translation list.

        A new record is displayed.

    3.  From the Destination Field choice list, select a destination field on the security incident that you want to display your scripted values.

        \[Omitted image "lr-new\_script\_field.png"\] Alt text: Choice list on new record.

    4.  Click **Submit**.

        The script editor is displayed.

    5.  Enter any changes into the editor, and click **Submit** to save your changes.

        The LogRhythm Field Translations table with your new record is displayed.

5.  Close the table to return to the Mapping form.


**Parent Topic:**[Additional configurations for the LogRhythm integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/security-incident-response/configure-system-and-troubleshooting-properties.md)

