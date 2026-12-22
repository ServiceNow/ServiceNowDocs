---
title: Configure cross-scope access privileges for topic blocks and custom controls
description: Enable topic authors and developers to access Virtual Agent topic blocks and custom controls from other scoped applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/conversational-interfaces/virtual-agent/configure-cross-scope-privileges.html
release: brazil
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-12-01"
reading_time_minutes: 1
keywords: [Virtual Agent, Cross-scope, privileges, topic block, custom control]
breadcrumb: [Configure, Virtual Agent, Conversational Interfaces]
category: translation-type:source
solution_area: Platform
solution_area_id: SOLU014
---

# Configure cross-scope access privileges for topic blocks and custom controls

Enable topic authors and developers to access Virtual Agent topic blocks and custom controls from other scoped applications.

## Before you begin

Role required: admin

## About this task

Developers and topic authors may need to access [topic blocks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/topic-blocks-overview.md) and [custom controls](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/conversational-interfaces/virtual-agent/custom-controls.md) created in other application scopes. To give them access, define cross-scope privilege records for the appropriate applications. For more information on cross-scope privileges, see [Cross-scope privilege record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/c_CrossScopePrivilegeRecord.md).

## Procedure

1.  Activate the Virtual Agent conversation plugins for the applications that are the source and target scopes.

    **Note:** Depending on your license, you will have access to certain application features, generative AI skills, agentic workflows, and AI agents. For more information, see [ServiceNow product tiers](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-native-sku-overview.md).

2.  Set your application scope \(the Source scope requesting access\) using the [application picker](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/c_ApplicationPicker.md).

3.  Navigate to **All** &gt; **System Applications** &gt; **Application Cross-Scope Access** and select **New**.

4.  In the Cross scope privilege form, complete the following fields.

    |Field|Value|
    |-----|-----|
    |Source scope|Application requesting access to another application's resources.|
    |Target Scope|Application whose resources are being requested \(the scope with the topic blocks or custom controls\).|
    |Target Name|Name of the asset being requested: sys\_cs\_topic|
    |Target Type|Table|
    |Operation|Read|
    |Status|Authorization for this record: Allowed|

5.  Select **Submit**.


## Result

The cross-scope privilege is listed in the Cross scope privileges \[sys\_scope\_privilege\] table. Topic authors or developers can access the topic blocks or custom controls from the target scope.

