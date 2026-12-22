---
title: Use Autonomous Engineer to implement an application
description: Use Autonomous Engineer \(powered by Build Agent\) to generate a plan from your requirements and build all work items in parallel, without creating each artifact individually. Autonomous Engineer uses agent packs to give background agents the knowledge to build custom applications on the platform.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/application-development/use-autonomous-engineer.html
release: australia
topic_type: task
last_updated: "2026-12-14"
reading_time_minutes: 6
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI, Autonomous Engineer, agent packs, Build Agent, implementation plan, work items, parallel execution, agile user stories, ATF tests, update set, ServiceNow Studio, plan dashboard, MCP server, application development, requirements interview]
audience: programmer
breadcrumb: [Use, Autonomous Engineer, Agentic development on the ServiceNow AI Platform, Building applications]
category: AI-assisted application development
---

# Use Autonomous Engineer to implement an application

Use Autonomous Engineer \(powered by Build Agent\) to generate a plan from your requirements and build all work items in parallel, without creating each artifact individually. Autonomous Engineer uses agent packs to give background agents the knowledge to build custom applications on the platform.

## Before you begin

**Note:** You must install the Autonomous Engineer app from the ServiceNow Store. Check your entitlements to see whether you can use Autonomous Engineer.

Role required: admin

## About this task

An agent pack is a bundle of domain knowledge, tools, and skills that background agents use to build accurate artifacts. Autonomous Engineer loads the agent packs it needs, so you don't install or select them. For more information, see [Agent packs for Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).

## Procedure

1.  Navigate to **All** &gt; **App Development** &gt; **ServiceNow Studio**.

2.  In the chat panel, open the mode selector and select **Autonomous Engineer**.

    \[Omitted image "ba-sns-select-plan-mode.png"\] Alt text: Autonomous Engineer option selected from the Build Agent mode drop-down.

    **Note:** Select **Autonomous Engineer** specifically to access the planning and parallel execution workflow described in this topic.

3.  Provide your requirements using one of the following methods.

    |Method|Steps|
    |------|-----|
    |**Describe your requirements in plain language**|Enter a description of what you plan to implement in the chat panel. Include as much detail as available. See [Example prompts](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/build-agent-example-prompts.md) for some ideas.|
    |**Upload a file of requirements**|Attach a file, such as a CSV of user stories, to the chat panel.|
    |**Provide more than one source**|Use more than one source of requirements, such as a product requirements document \(PRD\) and a backlog.|
    |**Read requirements from a connected tool**|Ask Autonomous Engineer in the chat panel to read the requirements from a connected MCP server, such as a project management tool. To connect a server, see [MCP connections and Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-mcp-connections.md).|

4.  Answer any interview questions that Autonomous Engineer asks to clarify your requirements.

    \[Omitted image "ae-plan-questions.png"\] Alt text: Guided questions asking what the app should manage, with selectable options.

    The interview questions remain in your chat history.

    Autonomous Engineer processes your requirements and searches your instance to identify existing artifacts such as tables, roles, fields, and catalog items. If anything is ambiguous or incomplete, Autonomous Engineer asks follow-up questions. For each question, select an answer option or type a response. Autonomous Engineer then generates a brief from which to draft a plan.

5.  Tell Autonomous Engineer whether you approve of the brief or want to make any changes.

    Review and update the acceptance criteria and test criteria for each work item as needed.

    Accurate acceptance criteria and test criteria improve execution quality and help Autonomous Engineer build and validate each work item correctly.

    Autonomous Engineer generates a plan with work items for your review. Work items are structured in an Agile user story format and include acceptance criteria and test criteria. They are grouped into logical sections and sequenced using a dependency graph so that each work item executes only after any items it depends on are complete.

6.  Select the plan in the chat panel to review its contents and work items in a new window.

    \[Omitted image "ae-plan-generated.png"\] Alt text: Autonomous Engineer chat alongside an Employee Onboarding plan in Ready to execute status, with Review, Execute, and Finalize stages displayed.

7.  Select the **Show work items** button to review the work items in the plan.

    \[Omitted image "ae-work-items-tab-2.png"\] Alt text: Employee Onboarding Application plan with work items grouped into categories. For details, refer to the work items list in the surrounding text.

8.  Review each work item.

9.  Edit the content in the work item directly.

    1.  Select a work item to open it.

    2.  Select the more options icon \[Omitted image "ba-spec-more-icon.png"\] Alt text:.

    3.  Select **Open record**.

        \[Omitted image "ae-work-item-open-record-2.png"\] Alt text: Work item record in In Progress status, with the Open record button highlighted in the header.

        The record for the work item opens in a new browser tab.

    4.  Make any changes to the work item record and select **Update.**

10. Complete any required manual steps, if the plan includes them, before you run the plan.

    Work items that depend on an incomplete manual step may fail.

11. Select the **Execute plan** button on the **Plan** tab to approve the plan and start execution.

    \[Omitted image "ae-execute-plan-button.png"\] Alt text: Execute plan button on the Plan tab.

    A plan can have no work items if work item generation failed or you cancelled all of the work items. In that case, you should cancel the plan or chat with Autonomous Engineer to continue planning.

    The **Plan** tab view becomes a dashboard where you can track the plan progress. Autonomous Engineer generates a background agent for each work item and builds all work items in parallel.

    The dashboard displays the status of each work item as it progresses. For a description of each status, see [Autonomous Engineer plan and work item states](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown).

12. Monitor progress and respond to items that require your attention.

    The plan dashboard shows a count of work items by status. If a work item reaches a blocked or error state, it appears in the dashboard and a notification appears in the chat panel.

    To see more detail on a work item, open it from the dashboard or ask Autonomous Engineer in the chat panel. To retry a blocked work item after reviewing or editing it, ask Autonomous Engineer to retry that item. If you must undo changes for a specific work item, ask Autonomous Engineer to roll back that item.

    \[Omitted image "ae-work-items-dash-dec-26.png"\] Alt text: Dashboard showing work item execution progress and status counts. For details, refer to the surrounding description.

13. Cancel a plan or work item that you no longer need.

    Select **Cancel** on an active plan or work item and confirm the action. When you cancel a plan, Autonomous Engineer also cancels the active work items in the plan. Work items that are complete or in the **Needs validation** state aren't affected. When you cancel a work item, the confirmation lists the dependent work items that are also cancelled.

    **Note:** You can't undo a cancellation.

    \[Omitted image "ae-work-item-cancel.png"\] Alt text: Work item more actions menu with the Cancel option highlighted.

14. When a work item reaches the Needs validation status, open it to verify the results and mark it complete.

    A work item in Needs validation status shows a validation section with Test Agent \(ATF\) test results and a list of the artifacts that were created.

    If the results look correct, select **Mark as complete**. To make changes, edit the work item content and ask Autonomous Engineer to retry.

    **Note:** All ATF tests for a work item must be passing to be completed.


## Result

When all work items are complete, Autonomous Engineer generates an update set for the plan. Export the update set and deploy it to your UAT or production environment.

For information on deploying update sets, see [Deploying what you built with Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-deployment.md).

**Parent Topic:**[Using Autonomous Engineer](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/application-development/ae-using-autonomous-engineer.md)

