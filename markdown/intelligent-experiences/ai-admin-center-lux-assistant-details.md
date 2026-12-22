---
title: Assistant details page in AI Admin Center \(Lux UI\)
description: Use the assistant details page to analyze the conversations, adoption, self-service performance, sentiment, assist usage, and detected intents of a single assistant.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/ai-admin-center-lux-assistant-details.html
release: australia
topic_type: concept
last_updated: "2026-12-15"
reading_time_minutes: 9
keywords: [AI Admin Center, Now Assist Center, assistant analytics, intent, performance]
breadcrumb: [Performance dashboard \(Lux UI\), View AI assets usage and performance \(Lux UI\), Monitor, AI Admin Center, Enable AI experiences]
---

# Assistant details page in AI Admin Center \(Lux UI\)

Use the assistant details page to analyze the conversations, adoption, self-service performance, sentiment, assist usage, and detected intents of a single assistant.

**Note:** This topic describes the AI Admin Center feature based on the Lux user interface \(UI\). If you're using the Next Experience UI for AI Admin Center, see the Next Experience UI version of this topic.

## Opening the assistant details page

On the **Assistants** sub-tab of the Performance dashboard, select an assistant name to open the assistant details page. The page includes the following tabs: **Overview**, **Usage**, **Adoption &amp; Engagement**, **Self-Solved Performance**, **Sentiment**, **Assists**, **Individual conversations**, and **Intent**. Select **Back to all assistants** to return to the list. For more information about the list, see [Performance dashboard in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.md).

Use the **Date** filter at the top of the page to set the time range for every tab except **Individual conversations**. The default time range is **Last 3 months**. Trend charts include a toggle to group data by **Monthly**, **Weeks**, or **Days**.

## Overview

-   **Conversations**

    The number of conversations handled by the assistant in the selected period.

-   **Avg CSAT**

    The average inferred customer satisfaction score for conversations, on a scale of 1 through 5. This value uses the same calculation as the **Average inferred CSAT \(Session\)** gauge on the **Sentiment** tab.

-   **Resolved Rate**

    The percentage of conversations resolved with no further follow-up needed.

-   **Deflection rate**

    The percentage of conversations resolved without escalating to a live agent. The rate is the total resolved deflections divided by the total deflection events across the whole selected period.

-   **Cumulative AI-Assisted actions**

    The running total of automated actions carried out for users. The count includes AI actions from agentic executions.

-   **Average distinct users**

    The average number of unique users who used the assistant.

-   **Sum of all conversational assists**

    The total number of assists consumed by the assistant, including assists consumed by agentic executions.

-   **Trending sum of all assists**

    A trend chart of the assists consumed by the assistant over time.


The effort score appears on the **Self-Solved Performance** tab and in the **Individual conversations** table.

## Usage

-   **Total conversations by assistant**

    A trend chart of the total number of conversations handled by the assistant.

-   **Conversations by Channel**

    A trend chart of conversations broken down by the channel they came through.

-   **Conversation State Flow**

    A trend chart of the volume of conversations as they move between states over time.

-   **Result Types Offered**

    The distribution of conversation outcomes by result type. Result types with no conversations in the selected period aren't shown.


## Adoption &amp; Engagement

-   **Average active user**

    The average number of unique users who actively engaged with the assistant.

-   **New Users**

    The number of users who used the assistant for the first time.

-   **Average conversation per user**

    The average number of conversations that a single user had with the assistant.

-   **Assist Usage, Actions &amp; Ratio**

    A trend chart of the **Sum of all conversational assists**, the **Cumulative AI-Assisted actions**, and the **Assist to Action Ratio** between the two.

-   **Conversations**

    A trend chart of the total number of conversations handled by the assistant.

-   **New Users Over Time**

    A trend chart of users who started using the assistant for the first time.

-   **Conversations by State**

    A trend chart of conversations broken down by their current state.


## Self-Solved Performance

-   **Total deflection events**

    The number of deflection events recorded for the assistant.

-   **Total deflections**

    The total number of conversations deflected away from a live agent.

-   **Total live agent transfers**

    The number of conversations handed off to a live agent.

-   **Deflection rate**

    The percentage of conversations resolved without escalating to a live agent. The rate is the total resolved deflections divided by the total deflection events across the whole selected period.

-   **Deflection rate over time**

    A trend chart of the deflection rate.

-   **Effort score**

    A trend chart of the perceived effort that users needed to get their issue resolved.

-   **Deflection types offered**

    A breakdown of the self-service deflection types that the assistant offered.

-   **Deflection outcome distribution**

    A breakdown of outcomes for deflection attempts.


## Sentiment

-   **Conversation insights processed**

    The number of conversations run through sentiment analysis.

-   **Overall sentiment**

    A summary score for the overall emotional tone detected across conversations.

-   **High empathy rate**

    The percentage of analyzed conversations rated as showing high empathy. The rate is calculated from the totals for the whole selected period.

-   **Conversations with negative emotions**

    The percentage of analyzed conversations where negative emotions, such as frustration, were detected. The rate is calculated from the totals for the whole selected period.

-   **Avg inferred CSAT over time**

    A trend chart of the customer satisfaction score inferred from conversations.

-   **Transfers and escalations over time**

    A trend chart of the conversations transferred or escalated to a live agent.

-   **Average inferred CSAT \(Virtual agent\), Average inferred CSAT \(Live agent\), and Average inferred CSAT \(Session\)**

    Gauges that show the estimated satisfaction for conversations handled entirely by the virtual agent, by a live agent, and for the full session.

-   **Assistant recommended next steps**

    A breakdown of the follow-up actions that the assistant recommended most often.

-   **Conversation insight inferred resolution state**

    A breakdown of how conversations were resolved, inferred from the conversation transcript.

-   **Empathy levels distribution over time**

    A trend chart of the empathy levels detected in conversations.

-   **Negative emotion feedback over time**

    A trend chart of the conversations where frustration or confusion was detected, with a separate series for each.


## Assists

-   **Sum of all conversational assists**

    The total number of assists consumed by the assistant, including assists consumed by agentic executions.

-   **Trending sum of all assists**

    A trend chart of the assists consumed by the assistant, broken down by channel.


## Individual conversations

The **Individual conversations** tab lists each conversation that the assistant handled. The tab has its own **Date** filter. The default is **Last 7 days**, and a custom range can't exceed 7 days. Use the **Result Type Offered**, **Conversation End State**, **Deflection Outcome**, and **Deflection State** filters to narrow results. **Reset Filters** clears these filters and keeps the date range.

-   **Executed On**

    The date of the conversation.

-   **Result type Offered**

    The type of result that the assistant offered to resolve the conversation.

-   **Conversation End State**

    The final status of how the conversation ended.

-   **Inferred CSAT**

    The customer satisfaction score inferred from the conversation.

-   **Transfers and escalation**

    Whether the conversation was transferred or escalated to a live agent.

-   **Assist**

    The number of AI-assisted actions taken during the conversation.

-   **Deflection Outcome**

    The type of self-service response used to deflect the conversation.

-   **Deflection State**

    Whether the deflection attempt was resolved.

-   **Effort Score**

    The perceived effort that the user needed to get their issue resolved.


Select a conversation to open it in a side panel with its details and transcript.

## Intent

The **Intent** tab shows which intents users raised in chat conversations with the assistant, how those intents were handled, and what the conversations were like. The tab shows chat conversations only.

Intent data appears when the following conditions are met:

-   The sn\_awa\_ai.intent\_detection.enabled system property is set to true. The default value is false.
-   The Intent &amp; Resolution Detection skill is active.
-   Intents are created in the intent library, selected for the assistant, and the assistant is saved and published. For more information, see [Managing intents in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-managing-intents.md).

Users with the sn\_na\_analytics.viewer or sn\_na\_center.nac\_user role can open the tab.

If a condition isn't met, the tab still loads and a banner above the content describes what's missing.

-   When the skill isn't active, the banner reads: “Activate the Intent &amp; Resolution Detection skill in the AI Admin Center to start detecting intents in chat conversations.” Select **Open AI Admin Center** to go to the skills page.
-   When the skill isn't active and the property isn't set, the banner reads: “Activate the Intent &amp; Resolution Detection skill in the AI Admin Center and set the system property sn\_awa\_ai.intent\_detection.enabled to true to start detecting intents in chat conversations.” Both buttons appear.
-   When the skill is active and the property isn't set, the banner reads: “Set the system property sn\_awa\_ai.intent\_detection.enabled to true to start detecting intents in chat conversations.” Select **Open system property** to open the property.

In addition to the **Date** filter, the **Intent** tab includes the **Language** and **Channels** filters.

-   **Intents**

    A table with one row for each intent. Metrics are tracked per intent, not per conversation, so a single conversation can include several intents. An intent without a name in the intent library appears as **No intent detected**.

    -   **Intent name**: The name of the intent in the intent library.
    -   **Detected count**: The number of times the intent was detected.
    -   **Intent resolution rate**: The percentage of detected intents that were completed.
    -   **% resolved by AI**: The percentage of detected intents that were completed and handled by an AI agent.
    -   **Live agent transfer**: The percentage of detected intents that were handled by a live agent.
-   **Percent of conversation with multiple intents \(%\)**

    The percentage of chat sessions with at least one intent that have two or more different intents. The card also shows the change from the previous period of the same length.

-   **Percent of conversation with no intents detected \(%\)**

    The percentage of chat conversations with no detected intent. A lower value is better. The card also shows the change from the previous period of the same length.

-   **Conversation insights**

    Four charts of key sentiment signals from chat conversations, measured through large language model \(LLM\) transcript analysis. Each chart counts conversations and can be switched between a **Donut** and a **Bar** view.

    -   **User effort required with AI agents**: High, Medium, or Low.
    -   **AI agent empathy**: High, Medium, or Low.
    -   **User / AI agent confusion**: Yes or No.
    -   **User frustration with AI agents**: Yes or No.

Select **View source records** or **View related records** on a card to open the matching records in a new tab, with the same filters applied.

**Note:** The widgets on the **Intent** tab don't all count the same chats. The **Intents** table and the multiple-intents card count every chat that has a detected intent. The **Conversation insights** charts and the no-intents card count only chats that have conversation insights. When the two counts can't be compared, the no-intents card shows no value.

**Parent Topic:**[Performance dashboard in AI Admin Center \(Lux UI\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/ai-admin-center-lux-performance-explorer-dashboard.md)

