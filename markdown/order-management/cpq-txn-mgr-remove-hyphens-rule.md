---
title: Create a rule that removes hyphens from line reference IDs
description: Create a determination action for each line reference ID so that the IDs sent to Salesforce do not contain hyphens.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-txn-mgr-remove-hyphens-rule.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [ServiceNow Quote Experience Integration - POST, ServiceNow CPQ with other apps, Integrate, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a rule that removes hyphens from line reference IDs

Create a determination action for each line reference ID so that the IDs sent to Salesforce do not contain hyphens.

## Before you begin

The POST integration must be planned or created. For instructions, see [Create a POST integration to write data to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-post-integration.md).

Role required:

## About this task

The Salesforce Composite Graph API does not support hyphens in certain identifiers, such as ServiceNow CPQ line IDs. To make the integration work, remove the hyphens from these IDs before you send them to Salesforce. A determination rule action performs this step. You can add the lineReferenceId and parentLineReferenceId determination actions in a single rule.

## Procedure

1.  Create a determination action for **txn.line.custom.lineReferenceId** with the following script.

    ```
    // lineReferenceId Determination Action
    
    var original = txn.line.id;
    var result = "";
    for (var i = 0; i < original.length; i++) {
      if (original.charAt(i) !== "-") {
    	    result += original.charAt(i);
    	  }
    }
    return result;
    ```

2.  Create a determination action for **txn.line.custom.parentLineReferenceId** with the following script.

    ```
    // parentLineReferenceId Determination Action
    
    var original = txn.line.parent.id;
    var result = "";
    if (txn.line.parent.id != txn.id) {
      for (var i = 0; i < original.length; i++) {
        if (original.charAt(i) !== "-") {
            result += original.charAt(i);
          }
      }
    }
    return result;
    ```

3.  Add both determination actions to a single rule.

    Configure the rule with two determination actions: one for **txn.line.custom.lineReferenceId** and one for **txn.line.custom.parentLineReferenceId**.

    \[Omitted image "cpq-txn-mgr-integration-post-rules-1.png"\] Alt text: ServiceNow Quote Experience Setup

    \[Omitted image "cpq-txn-mgr-integration-post-rules-2.png"\] Alt text: ServiceNow Quote Experience Setup


## Result

The line reference IDs in the rule output contain no hyphens, so Salesforce accepts them in the POST integration.

**Related topics**  


[Create a POST integration to write data to Salesforce](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-post-integration.md)

[Debug a POST integration call](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-txn-mgr-debug-post-call.md)

