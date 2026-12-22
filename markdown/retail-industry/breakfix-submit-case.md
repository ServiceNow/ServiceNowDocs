---
title: Submit Break-Fix Cases through Portal or Mobile
description: Report equipment failures using the Retail Operations portal or mobile app. Your requesting store and available equipment are automatically determined based on your user account and service organization.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/retail-industry/breakfix-submit-case.html
release: brazil
topic_type: task
last_updated: "2026-12-22"
reading_time_minutes: 2
breadcrumb: [Create and manage Break-Fix cases, Retail]
category: translation-type:source
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Submit Break-Fix Cases through Portal or Mobile

Report equipment failures using the Retail Operations portal or mobile app. Your requesting store and available equipment are automatically determined based on your user account and service organization.

## Before you begin

-   Equipment must be registered in install base with your store as buyer organization
-   Gather failure details: brief description, symptoms, business impact, troubleshooting attempted
-   **Role required:** Store Manager, Store Associate, Regional Manager, or Area Manager

## About this task

Both portal and mobile app support case submission. Your requesting store is automatically populated from your service organization. Equipment is filtered based on Install Base buyer organization relationship—only equipment registered to your store appears selectable. If an open case already exists for the same store and equipment, a duplicate warning appears before submission.

Upon submission, the case is created in the "New" state and routed to HQ support queue. In this state, only the Close action is available. Other actions \(Accept/Reject\) become available after HQ proposes a resolution.

## Procedure

1.  Log in to the Retail Operations portal or open the Retail Operations mobile app

2.  Navigate to **Browse Catalog &gt; Break-fix**

3.  Complete the fields on the Break-fix form.

    |Field|What to enter|
    |-----|-------------|
    |**Requesting store**|Your service organization is populated automatically. Store-level users cannot change this field. Regional and Area Managers can select a different managed store.|
    |**Affected device \(Install base\)**|Select the failed equipment from the filtered list.|
    |**Priority**|Required. Select 1 - Urgent, 2 - High, 3 - Moderate, or 4 - Low. The default is 3 - Moderate.|
    |**Issue title**|Required. Enter a brief summary of the equipment failure, for example, "POS Terminal 5 not booting".|
    |**Description**|Required. Provide detailed failure information: symptoms, when the failure started, affected business operations, and any troubleshooting already attempted.|
    |**Attachment**|Optional. Attach supporting files. Recommended for complex failures, such as screenshots, error logs, or photos.|

    **Note:** Only equipment registered to your store \(where your organization is the buyer organization\) appears. If equipment is missing, verify it exists in Install Base with your organization as buyer.

4.  Click \(portal\) or tap \(mobile\) **Submit**

    **Note:** If an open case exists for same store/equipment, a duplicate warning appears. Click/tap Yes to proceed with new case or No to cancel and review existing case.


## Result

Case created in "New" state and routed to HQ support queue. Success screen displays case number. Track case in your requested cases list. You can Close the case while in New state. After HQ proposes resolution, you can Accept or Reject it.

## What to do next

HQ Support Agents will triage your case. You will receive notification when they propose resolution. See [Respond to Resolutions \(Portal and Mobile\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/breakfix-respond-resolution.md) for next steps.

**Parent Topic:**[Create and manage Break-Fix cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/breakfix-manage-cases.md)

**Related topics**  


[Break-Fix Case Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/breakfix-overview.md)

[Respond to resolutions through Portal or Mobile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/breakfix-respond-resolution.md)

[Resolve Cases in CRM Workspace through HQ Agents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/breakfix-resolve-workspace.md)

[Components for Break-Fix](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/retail-industry/breakfix-reference.md)

