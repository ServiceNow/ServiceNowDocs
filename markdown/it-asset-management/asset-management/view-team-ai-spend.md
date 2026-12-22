---
title: View your team's AI spend
description: View AI spend and usage for yourself and everyone who reports to you, directly or indirectly, so that you can track your team's AI costs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/asset-management/view-team-ai-spend.html
release: brazil
product: Asset Management
classification: asset-management
topic_type: task
last_updated: "2026-11-17"
reading_time_minutes: 2
keywords: [team spend, manager hierarchy]
breadcrumb: [Monitoring your AI spend and usage, AI Cost Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# View your team's AI spend

View AI spend and usage for yourself and everyone who reports to you, directly or indirectly, so that you can track your team's AI costs.

## Before you begin

The AICM user role must be assigned to you. See [Assign the AI Cost Management user role](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/asset-management/assign-aicm-user-role.md) for more information.

Role required: sn\_itam\_aicm.user

## About this task

Your team is you plus everyone who reports to you, directly or indirectly, through the **Manager** field on user records. AI Cost Management rolls up AI spend through this reporting chain, so you can see your team's spend even when your organization doesn't define departments.

You see the same Home and Spend views as AI cost administrators, limited to your team. Areas that cover the whole organization, such as cost centers, departments, and settings, aren't available to you.

By default, the data for a users team displays only when the user is six or higher levels from the top of the user hierarchy. If you're below that level, you see only your own usage data. An AI cost admin can change this default using the `sn_itam_aicm.team_rollup_max_depth` system property.

**Note:** Cloud \(AWS\) spend is available only to the AI Cost admin role \(sn\_itam\_aicm.ai\_cost\_admin\).

## Procedure

1.  Navigate to **All** &gt; **AI Cost Management** &gt; **Home**.

2.  Review your team's AI spend in the Home view widgets.

    Every widget, such as total spend, spend trends, top spenders, and the breakdowns by model and product, shows only spend for you and your reports. If no one on your team has AI spend, the widgets show an empty state.

    The **Top action items** widget shows only user spend-limit alerts for you and your reports.

    The **Subscriptions** widget shows the seats assigned to you and your reports. Purchased, available, and unassigned seats and subscription costs aren't shown.

3.  In the navigation panel of the AI Cost Management application, select **Spend**.

4.  Select the **Account**, **Product**, **Model**, or **User** tab to view your team's spend by that entity type.

    The **User** tab lists you and each direct and indirect report who has AI spend. The totals on each tab match your team's total in the Home view. The **Cost center** and **Department** tabs aren't available to you.

5.  Select a user's name to view that person's spend by account, product, and model.

    The details stay limited to your team. For example, a product's model breakdown includes only your team's spend.


If your team's totals look incomplete, ask your administrator to check the **Manager** field on the user records of the people who report to you. Gaps in the reporting chain, such as a user with no manager, a manager who has left the organization, or a circular reporting chain, can leave spend out of your team's totals.

