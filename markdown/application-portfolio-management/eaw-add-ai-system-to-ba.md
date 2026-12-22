---
title: Add an existing AI system to a business application
description: Associate an existing Super Intelligence Control Tower AI system with a business application from the Enterprise Architecture Workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-portfolio-management/eaw-add-ai-system-to-ba.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [AI system, business application, associate, Super Intelligence Control Tower, enterprise architecture workspace, portfolio management, governance]
breadcrumb: [Working with an application portfolio, Working with Portfolio list view, Manage, Enterprise Architecture Workspace, Enterprise Architecture]
solution_area: IT
solution_area_id: SOLU055
---

# Add an existing AI system to a business application

Associate an existing Super Intelligence Control Tower AI system with a business application from the Enterprise Architecture Workspace.

## Before you begin

\[Omitted video\] Description: Add an existing AI system to a business application

Role required:

-   To add an existing AI system to a business application: sn\_apm.apm\_user
-   To view the AI system details in the Super Intelligence Control Tower: sn\_aig.ai\_steward or sn\_aig.ai\_asset\_owner

## About this task

This task adds an existing AI system from Super Intelligence Control Tower to a business application record.

You can also add a business application to a new AI System. For information, see [Request an AI use case form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/request-ai-system-form.md).

## Procedure

1.  Navigate to **Workspaces** &gt; **Enterprise Architecture Workspace**.

2.  Open the Portfolio List view by selecting the Portfolio icon \(\[Omitted image "portfolio-icon.png"\] Alt text: Portfolio icon\).

3.  Select the expand row icon \(\[Omitted image "ExpandIcon.png"\] Alt text: Expand Row icon\) next to **Application Portfolio**.

4.  Select **Business Applications**.

5.  Select the business application that you want to add existing AI systems to.

6.  Select the **AI systems**.

7.  In the **Managed** or **Unmanaged** section, select **Add**.

    The **Add AI system** pop-up window appears.

    **Note:**

    -   **Managed** AI systems are AI systems that an AI Steward has reviewed or is under review. Managed systems are actively governed and tracked through their lifecycle in Super Intelligence Control Tower.
    -   **Unmanaged** AI systems are AI systems created in Super Intelligence Control Tower that have not yet been submitted for AI Steward review and have not entered the governance lifecycle.
8.  In the search field, type the name of the AI system and select it from the results.

    AI systems already associated with this business application do not appear in the search results.

9.  Select **Add**.

    The AI system appears in the **AI systems** tab.

    \[Omitted image "ai-system-ba.png"\] Alt text: AI systems tab highlighted in the business applications related list.

    The association also appears under **Workspaces** &gt; **Super Intelligence Control Tower** &gt; **AI Assets** &gt; **AI systems** &gt; **Select an AI system** &gt; **Details** &gt; **Business applications**.


**Parent Topic:**[Working with an application portfolio](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-work-with-application-portfolio.md)

**Related topics**  


[Super Intelligence Control Tower integration with Enterprise Architecture](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-portfolio-management/eaw-aict.md)

[Home](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-control-tower-home-page.md)

