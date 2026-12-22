---
title: Problem state form buttons and their conditions
description: When each state-related button appears on the problem form, and which source states are hard-coded in the helper methods.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-service-management/problem-management/problem-state-ui-action-conditions.html
release: brazil
product: Problem Management
classification: problem-management
topic_type: reference
last_updated: "2026-11-12"
reading_time_minutes: 1
breadcrumb: [Reference section for Problem Management, Problem Management, IT Service Management]
solution_area: IT
solution_area_id: SOLU055
---

# Problem state form buttons and their conditions

When each state-related button appears on the problem form, and which source states are hard-coded in the helper methods.

## Button conditions

The source states are hard-coded in `ProblemStateUtilsSNC`. The model determines only whether the target state is reachable. For that reason, adding a model state alone is not enough. The Request Approval row and the entries marked "after" apply when you customize the model with the Pending Approval example.

|Button \(action name\)|Shows when|
|----------------------|----------|
|Assess \(`move_to_assess`\)|State is not 102 and the model allows a move to 102.|
|Confirm \(`move_to_rca`\)|State is 102 and the model allows a move to 103.|
|Request Approval \(`move_to_pending_approval`\), new|State is 103 and the model allows a move to 105.|
|Fix \(`move_to_fix_in_progress`\)|State is not 104 and the model allows a move to 104.|
|Resolve \(`move_to_resolved`\)|State is 104 and the model allows a move to 106.|
|Complete \(`move_to_closed`\)|State is 106, the model allows a move to 107, and the resolution is not risk\_accepted.|
|Mark Duplicate, Cancel|State is 102 or 103 \(and 105 after the script include change\) and the model allows a move to 107.|
|Accept Risk|State is 103 or 104 \(and 105 after the script include change\) and the model allows a move to 107, or to 106 when `problem.acceptrisk.move_to_closed` is `false`.|
|Re-Analyze \(`re_analyze`\)|State is 104, 106, or 107 \(and 105 after the script include change\) and the model allows a move to 103. Role checks apply when the problem is Closed.|

**Parent Topic:**[Reference section for Problem Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/problem-management/reference-section-for-problem-management.md)

