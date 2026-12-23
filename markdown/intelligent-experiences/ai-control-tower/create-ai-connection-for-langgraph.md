---
title: Create an AI connection for LangGraph
description: Create an AI connection for LangGraph in Super Intelligence Control Tower using the  AI Service Graph Connector for LangGraph \(version 1.1.1\).
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/intelligent-experiences/ai-control-tower/create-ai-connection-for-langgraph.html
release: zurich
product: AI Control Tower
classification: ai-control-tower
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [LangGraph, Service Graph Connectors for AI Control Tower, AI connections, Explore, Super Intelligence Control Tower \(legacy\), Enable AI experiences]
---

# Create an AI connection for LangGraph

Create an AI connection for LangGraph in Super Intelligence Control Tower using the  AI Service Graph Connector for LangGraph \(version 1.1.1\).

## Before you begin

Role required: sn\_ai\_disc.discovery\_admin and sn\_cmdb\_int\_util.sgc\_admin

## Procedure

1.  Navigate to **Super Intelligence Control Tower** &gt; **Configurations** &gt; **AI connections**.

2.  Select **LangGraph** from the available connectors and then select **Create connection**.

3.  Review setup instructions page displays.

    **Note:** Verify to follow all the prerequisite steps.

4.  Enter the details on Create and test connection:

    1.  Enter the **Connection Name**.

    2.  Enter the **Connection URL for LangSmith API**.

    3.  Enter the **Connection URL for LangSmith Host API**.

        **Note:** For sub-steps b and c, you don't have to change the default value unless LangSmith is hosted.

    4.  Enter the **API Key**.

        **Note:** Log in to LangGraph instance and navigate to settings and select API Keys and create an API Key.

    5.  To use a MID Server, select the MID Server check box.

    6.  Select **Create and test connection**.

    7.  Select **Continue**.

5.  Configure import schedule:

    1.  Verify that both the parent-scheduled jobs, Discovery and Execution are active as they’re shipped out inactive.

        **Note:** Ensure to execute the Discovery-scheduled job first.

    2.  Set the run frequency.

    3.  To run frequency by demand, select **Execute now**.

        **Note:** This is an optional step as the schedule imports run according to the schedule.

    4.  Select **Continue**.

6.  Select the **Confirm connection setup** activity to verify whether the connection was configured.


## Result

Select **View all connections** to review the connection details. The created connection appears in the Installed connections list.

