---
title: Define script variables for a topic
description: Use the Variables sidebar to define script variables for a topic. Script variables can store information that is not found in ServiceNow tables. This information can then be shared elsewhere in a topic.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/define-script-variables-topic.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
keywords: [Variables, sidebar, script, topic, Virtual Agent designer]
breadcrumb: [Create a Virtual Agent asset, Getting started with Assistant Designer Asset library, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Define script variables for a topic

Use the Variables sidebar to define script variables for a topic. Script variables can store information that is not found in ServiceNow tables. This information can then be shared elsewhere in a topic.

## Before you begin

Role required: virtual\_agent\_admin or admin

## About this task

For more information about writing scripts for Virtual Agent, see [Virtual Agent scripts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/virtual-agent-scripts.md).

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer**.

2.  Select the **Asset library** tab.

3.  Set the topic discovery type toggle switch to **LLM** or **NLU/Keyword** depending on your intended asset or topic.

4.  On the home page, open an existing topic or create a new one.

    The **Flow** tab displays the conversation flow.

5.  In the sidebar, select the Variables tab, then select the **Script** plus \[Omitted image "icon-plus-clear.png"\] Alt text: Script plus icon. icon.

6.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Variable name|Name of the variable. The name is case-sensitive. Spaces in the name are replaced with an underscore character.|
    |Default value|Default value for the variable. You can use either a static value or a script that specifies a dynamic value for this variable.|

7.  Select **Save**.


**Parent Topic:**[Create a Virtual Agent asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/create-virtual-agent-topic.md)

