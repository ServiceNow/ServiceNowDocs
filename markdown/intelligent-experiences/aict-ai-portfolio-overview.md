---
title: AI portfolio overview
description: Act on the AI governance work that matters most, review the state of your AI portfolio, and track the value your AI assets deliver on the Home page in Super Intelligence Control Tower.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/aict-ai-portfolio-overview.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 4
keywords: [ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Explore, Super Intelligence Control Tower, Establishing AI governance, Enable AI Experiences]
solution_area_id: SOLU014
solution_area: Platform
---

# AI portfolio overview

Act on the AI governance work that matters most, review the state of your AI portfolio, and track the value your AI assets deliver on the **Home** page in Super Intelligence Control Tower.

## Key benefits

-   Identify the highest-priority recommendations and lifecycle tasks that need your attention today.
-   Review the size and composition of your AI asset inventory and the split between managed and unmanaged assets.
-   Check the governance posture of your managed AI assets across quality, safety, security, compliance, and residual risk avoidance.
-   Track the total value your managed AI assets deliver and the trend over time.

The **Home** page provides a portfolio-level view of all AI assets across your organization. For a detailed view scoped to a single AI asset, see [Working with AI asset records](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/disc-managing-ai-assets.md).

**Note:** If you have the sn\_ai\_asset\_mgmt.ai\_asset\_owner role, the **Home** page displays details only for the AI assets that you're assigned to manage.

\[Omitted image "aict-home.png"\] Alt text: Access an overview of your AI portfolio on the Home tab.

## Required roles

The sn\_ai\_governance.aict\_executive, sn\_ai\_asset\_mgmt.ai\_asset\_owner, sn\_ai\_governance.ai\_steward, or sn\_ai\_governance.workspace\_admin role is required to access the **Home** page in Control Tower.

If you have the sn\_ai\_governance.aict\_executive role, the **Home** page shows summary widgets for the AI inventory, governance posture, regulatory risk, and AI value, without the recommendation, pending work, and lifecycle task widgets.

## Accessing the overview

Access an overview of your AI portfolio on the **Home** page in Control Tower by navigating to **All** &gt; **Super Intelligence Control Tower** &gt; **Home**.

## Use cases

-   Act on the recommendations Control Tower has surfaced for you from the **Your top recommendations** widget.
    -   Review each recommendation and resolve it using the primary action on the card.
    -   Select **See all Recommendations in Activity Center** to open the full list of recommendations for your portfolio. For more information, see [Recommendations and AI insights](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-recommendations-ai-insights.md).
-   Check how much work is waiting for you across Control Tower from the **Pending work items** widget.
    -   Review the total count of work items assigned to you or created by you, spanning recommendations, lifecycle tasks, and the other work types tracked in Activity Center.
    -   Select the widget to open **Activity Center** and work through the underlying items. For more information, see [Addressing your AI action items](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/aict-addressing-ai-action-items.md).
-   Review the size and composition of your AI inventory.
    -   If you have the sn\_ai\_governance.ai\_steward role, you can view the total number of AI assets in the **Inventory** widget. If you have the sn\_ai\_asset\_mgmt.ai\_asset\_owner role, you can view the total number of assets you own in the **Your inventory** widget.
    -   Break down your inventory by **By type**, **By status**, **By department**, or **By management status**, and identify where your assets are concentrated.
    -   Select the widget to open the **Inventory** page, where you can search, filter, and take action on individual assets.
-   Assess the governance health of your managed AI assets from the **Governance posture summary** widget.
    -   Review the distribution of managed AI assets across five dimensions: **Quality**, **Safety**, **Security**, **Compliance**, and **Residual risk**.
    -   Identify the dimensions where your portfolio has the most assets in the **Low** or **NA** category, and use those findings to prioritize governance work.
    -   If you have the sn\_ai\_asset\_mgmt.ai\_asset\_owner role, this widget reflects only the assets you own. The **Quality** and **Safety** dimensions remain interactive, but **Security**, **Compliance**, and **Residual risk** are summary-only.
-   Monitor the regulatory risk of your AI assets from the **Regulatory risk classification** widget.
    -   Review the number of AI assets classified as **Unacceptable**, **High**, **Medium**, or **Low** risk.
    -   Focus remediation efforts on assets in the higher-risk tiers, where misclassification or inadequate controls can have the most significant consequences.
    -   If you have the sn\_ai\_asset\_mgmt.ai\_asset\_owner role, this widget reflects only the assets you own, and does not link out to the full **Regulatory risk classification** page.
-   Track the value your AI assets deliver from the **AI Value** widget.
    -   Check the total return for all managed AI assets and the percentage change over the previous period. If you have the sn\_ai\_asset\_mgmt.ai\_asset\_owner role, this reflects only the assets you own.
    -   If you have the sn\_ai\_governance.ai\_steward role, select the widget to open the full Value page, where you can see per-asset contribution and filter the view by time period, team, or AI system.
-   Review your governance workload in the **Lifecycle tasks needing attention** table.
    -   Select **By inventory** to view a list of AI assets with the most pending tasks. Use this view to identify the assets that are consuming the most governance capacity. If you have the sn\_ai\_asset\_mgmt.ai\_asset\_owner role, this view is scoped to the assets you own.
    -   If you have the sn\_ai\_governance.ai\_steward role, select **By team** to view a list of tasks for team members. Use this view to identify team members who may be overloaded or falling behind.
-   If you have the sn\_ia\_config.ia\_user or admin role, use the **Get started with Super Intelligence Control Tower** widget to launch a guided setup experience that helps you configure Control Tower.
    -   Track your overall setup progress by the number of setup steps that are complete.
    -   Select **Complete setup** to open the configuration console, where you work through the setup steps.
    -   If you dismiss the widget and select **Set up later**, a setup recommendation appears in **Your top recommendations** until setup is complete.

