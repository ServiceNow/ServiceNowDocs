---
title: Set up Financial Services Operations Integration with Visa
description: Configure the Financial Services Operations Integration with Visa application by using the Visa connection and credential record to authenticate ServiceNow requests.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/financial-services-operations/set-up-financial-services-operations-integration-with-visa.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Visa dispute configuration, Dispute Management, Configure, Financial Services Operations \(FSO\)]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Set up Financial Services Operations Integration with Visa

Configure the Financial Services Operations Integration with Visa application by using the Visa connection and credential record to authenticate ServiceNow requests.

## Before you begin

Role required: admin

## Procedure

1.  Navigate to **Integration Hub** &gt; **Connections &amp; Credentials** &gt; **Connection &amp; Credential Aliases** and edit the required information.

2.  Navigate to **Flow Designer** &gt; **Designer** &gt; **Subflows** tab and select the subflows that you want to test.

3.  Select **Test**.

    The system displays the Test Action dialog box.

4.  Fill in the fields for the action.

    **Note:** Complete all required fields in the Test Action dialog box.

5.  Select **Run Test**.

    **Note:** Select the **Run test in background** option to test an action asynchronously in the background.

    If you select the **Run test in background** option, the execution details are displayed only after the execution is completed asynchronously in the background.


## What to do next

To view the action execution details, select **Your test has finished running. View the Action execution details.**

After completing setup, customize the properties that control settings for features in Financial Services Operations Integration with Visa, such as integration with specific APIs. For more information, see [Properties installed with Financial Services Operations Integration with Visa](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/financial-services-operations/properties-installed-with-fso-integration-with-visa.md).

