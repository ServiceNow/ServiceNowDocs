---
title: Topic categories
description: Use the Category page in the Conversational Analytics dashboard to view the performance of Virtual Agent \(VA\) topics by the selected topic category.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/yokohama/conversational-interfaces/virtual-agent/category-page-pae.html
release: yokohama
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2025-01-30"
reading_time_minutes: 1
keywords: [Virtual Agent, topic, categories, Conversational Analytics, dashboard]
breadcrumb: [Topics tab, Using the Conversational Analytics Dashboard, Conversational Analytics dashboard in Platform Analytics experience, Analyzing Virtual Agent performance, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Topic categories

Use the Category page in the Conversational Analytics dashboard to view the performance of Virtual Agent \(VA\) topics by the selected topic category.

Topic categories group related conversation topics. Topics can belong to more than one category. Select the drop-down list to show the categories that you can display in the visualizations. The visualizations show the aggregate performance of Virtual Agent conversations that ran in the topics belonging to a category.

\[Omitted image "dashboard-category-page-2-pae.png"\] Alt text: Virtual Agent Analytics Category subtab.

For more information about creating or modifying VA categories, see [Create or modify custom categories](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/create-topic-category.md).

<table id="table_mpj_xvy_j4b"><thead><tr><th>

Visualization

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Conversation end state

</td><td>

The number of users that reached a specific node in a topic in the VA category. In the example, six users reached the node labeled, **System closed VA - Auto Closed**. Use this field to see where topics stopped working for users.For definitions of each conversation end state, see [Virtual Agent interaction records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/va-interactions.md).

</td></tr><tr><td>

Transfer to live agent

</td><td>

The number of users that transferred from VA to a live agent in that VA category. A high number indicates that the topic is not meeting user needs.

</td></tr><tr><td>

Topic usage trend

</td><td>

Number of topics users used in a specified topic category over the course of the date range. The example shows the number of topics per day users used in the IT category. Use this field to monitor updates to topics.

</td></tr><tr><td>

Channel

</td><td>

The application the user used to chat with VA in that topic category, for example, Slack or chat widget.

</td></tr><tr><td>

Channel usage trend

</td><td>

Number of users using a specified channel over the course of the date range for topics in that VA category.

</td></tr></tbody>
</table>**Parent Topic:**[Topics tab](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/yokohama/markdown/yokohama/conversational-interfaces/virtual-agent/topics-tab-pae.md)

