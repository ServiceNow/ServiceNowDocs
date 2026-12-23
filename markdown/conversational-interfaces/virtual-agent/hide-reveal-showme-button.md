---
title: Hide or reveal the Show me everything button
description: Set properties to hide or reveal the Show me everything button in Virtual Agent conversations that use LLM \(large language model\) and NLU/Keyword \(Natural Language Understanding\) topic discovery.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/conversational-interfaces/virtual-agent/hide-reveal-showme-button.html
release: zurich
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2025-07-31"
reading_time_minutes: 1
breadcrumb: [Working with setup topics, Customizing a chat experience, Configure, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Hide or reveal the Show me everything button

Set properties to hide or reveal the **Show me everything** button in Virtual Agent conversations that use LLM \(large language model\) and NLU/Keyword \(Natural Language Understanding\) topic discovery.

## Before you begin

Role required: vitual\_agent\_admin or admin

## About this task

By default, the greeting portion of a Virtual Agent conversation includes a **Show me everything** button, which brings up the entire list of available Virtual Agent topics and a search filter. Use the following steps to toggle the **Show me everything** button for LLM and NLU/Keyword topic discovery, respectively.

## Procedure

1.  Use either of the following methods, depending on whether you are working with LLM or NLU topics.

<table id="choicetable_dwk_ccn_b1c"><thead><tr><th align="left" id="d149879e85">

Topic discovery type

</th><th align="left" id="d149879e88">

Method

</th></tr></thead><tbody><tr><td id="d149879e94">

**LLM**

</td><td>

1.  Navigate to **All** &gt; **Assistant Designer**.
2.  Select the **Asset library** tab.
3.  Set the topic discovery type toggle switch to **LLM**.
4.  Select one of the default greeting topics used in LLM topic discovery such as **Now Assist - Greeting** or **Now Assist Panel - Greeting**.
5.  On the **flow** tab, select the **Send skill picker** Script action utility node.
6.  In the **Action expression** property, open the script field.
7.  Input the following script.

    ```
var hideShowMeEverything = String(vaInputs.now_assist_topics_skill_active_value.value) === "false";
    ```

8.  In the script window, select **Save**.
9.  On the Flow tab, select **Save**.


</td></tr><tr><td id="d149879e175">

**NLU**

</td><td>

1.  Navigate to **All** &gt; **__sys\_properties.list__**.
2.  Under **glide.cs.disable.show\_me\_everything**, set the value to `TRUE`.


</td></tr></tbody>
</table>
## Result

The **Show me everything** button is removed from the greeting messages in your Virtual Agent conversations.

**Parent Topic:**[Working with setup topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/conversational-interfaces/virtual-agent/working-setup-topics.md)

