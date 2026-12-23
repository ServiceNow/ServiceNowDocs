---
title: Branch a Virtual Agent conversation with a Decision utility
description: Your conversations may need to branch depending on end user input or choices. Use the Decision utility to branch the conversation when certain conditions are met.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/add-decision-utility-va-topic.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Create a Virtual Agent asset, Getting started with Assistant Designer Asset library, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Branch a Virtual Agent conversation with a Decision utility

Your conversations may need to branch depending on end user input or choices. Use the Decision utility to branch the conversation when certain conditions are met.

## Before you begin

For more information about the Decision utility, see [Decision utility](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/va-decision.md).

Role required: virtual\_agent\_admin or admin

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer**.

2.  Select the **Asset library** tab.

3.  Set the topic discovery type toggle switch to **LLM** or **NLU/Keyword** depending on your intended asset or topic.

4.  Open a topic and view the **Flow** tab.

5.  Drag the **Decision** utility onto the canvas.

    The **Decision** utility node added to the canvas has a single branch named **Always** by default.

    **Note:** If you insert a **Boolean** user input control, you're prompted to add a **Decision** utility directly after the Boolean node on the canvas. Selecting **Yes** on the Boolean node's Decision utility prompt automatically generates two branches named **True** and **False**. The two branches conditions are automatically set through the condition builder.

6.  Click the plus sign \(**+**\) under the node.

    A second branch named **Always** is added below the Decision utility node.

7.  Click the plus sign \(**+**\) under the node to add additional branches.

8.  Click a branch label, and then specify the branch properties in the form.

<table id="table_yjw_nj3_yrb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Unique name for the branch.

</td></tr><tr><td>

Condition

</td><td>

Expression logic to specify a condition for following this branch in the conversation. The condition must evaluate to true.-   **Condition**: Use the [Condition builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-user-interface/c_ConditionBuilder.md) to add or edit conditions.
-   **Script**: Use the script editor to create or edit a script that contains a condition statement.


</td></tr></tbody>
</table>9.  Define the properties for each branch in the Decision utility.

10. When you're finished with the topic, click **Save** in the topic header bar.


**Parent Topic:**[Create a Virtual Agent asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/create-virtual-agent-topic.md)

