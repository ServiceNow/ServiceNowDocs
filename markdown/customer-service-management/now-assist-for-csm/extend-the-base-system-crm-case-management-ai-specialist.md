---
title: Extend the base system CRM Case Management AI Specialist
description: Add your own AI agents, change what the shipped agents assess, and customize how cases are validated and routed.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/now-assist-for-csm/extend-the-base-system-crm-case-management-ai-specialist.html
release: brazil
product: Now Assist for CSM
classification: now-assist-for-csm
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 3
keywords: [CRM Case Management AI Specialist, AI Specialist, agentic AI]
breadcrumb: [Configure, CRM Case Management AI Specialist, ServiceNow Otto for CSM, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Extend the base system CRM Case Management AI Specialist

Add your own AI agents, change what the shipped agents assess, and customize how cases are validated and routed.

## Before you begin

Role required: admin, or the role needed to create script includes in the Customer Service Management AI agent collection application.

## About this task

The sn\_csm\_ais.CRMSpecialistExtensionPoint extension point lets you customize CSM AI Specialist features without changing the base system implementation. It covers the following features:

-   Case validation
-   Duplicate check
-   Sentiment and intent detection
-   Categorization of field prediction

The CRMSpecialistDispatcher calls the first matching implementation by using its canProcess method. If no implementation matches, the dispatcher falls back to the base system implementation. A method that returns null falls back to the default behavior for that feature only. Other methods aren't affected.

## Procedure

1.  Navigate to **All** &gt; **sys\_extension\_point.list**.

2.  Search for and open the sn\_csm\_ais.CRMSpecialistExtensionPoint extension point record, then review the description and example script.

    The example shows the methods you can customize: canProcess, lookupAndValidate, detectIntentSentiment, checkDuplicate, and predictFields.

3.  In Related Links, select **Create implementation**.

    A new script include is created and registered as an extension point instance.

4.  Enter a name for the implementation, for example `CustomCRMSpecialistExtensionPoint`.

    The API name is generated from the application scope, for example `sn_csm_ais.CustomCRMSpecialistExtensionPoint`.

5.  Implement canProcess to limit the custom logic to the records you want to handle.

    Return `true` when this implementation should handle the record, and `false` otherwise.

    **Warning:** canProcess must return a strict `true` or `false`. Any other falsy value, like `null` or `undefined`, makes the dispatcher skip the extension, even when it's registered and active. Confirm it returns an explicit boolean before you debug anything else.

6.  Implement the feature methods that you want to customize and leave the rest as they are.

7.  Select **Update** to save the implementation.

8.  Return to the CRMSpecialistExtensionPoint record and review the Implementations related list.

    Your new implementation appears with its class name and order, alongside the base system CRMSpecialistExtensionPoint.


## What to do next

If your custom implementation isn't called, confirm that it is active and matches your test record:

-   Check that the implementation is active by selecting the **Active** check box on the script include.
-   Verify that canProcess returns an actual boolean by running `new GlideScriptedExtensionPoint().getExtensions('sn_csm_ais.CRMSpecialistExtensionPoint')` in the background script environment and confirm that your implementation appears in the list with the correct type.
-   Test your `canProcess(tableName, recordId)` logic with a real record to confirm that it returns `true`.
-   Check the Order value. When multiple implementations match the same table, the dispatcher picks the lowest order value first. Both the custom and the base system implementations show order 100 by default, so set a lower value, such as 50, to run yours first. Only one matching implementation runs per table per call.
-   Check for field renaming conflicts. After you change table fields, test all four gates. If you rename a case table field \(for example, `contact` to `case_contact`\), update all base system helper methods for each gate to reference the new field name. The base system validation, duplicate detection, sentiment and intent, and field prediction helpers each hardcode field names independently. AI Search field lists are also hardcoded in the search call. Renamed fields aren't returned unless you override the search call in your custom implementation.
-   Check scope isolation. The base helper methods \(NowAssistCSMAgenticWorkforceImpl, NowAssistCSMAIAgentsImpl\) can only be reused if your custom implementation lives in the `sn_csm_ais` scope. If it doesn't, don't try to call them across scopes — copy the helper logic you need into your own code instead.
-   Test with a sample record that matches your canProcess condition before you rely on the custom logic in production.

