---
title: Create a library element
description: Convert an artifact and its children in a KPI tree into a KPI Composer cross-project library element.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/now-intelligence/performance-analytics/create-library-element.html
release: brazil
product: Performance Analytics
classification: performance-analytics
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Cross-project library elements, Design your indicator solution, Configure fundamentals, Performance Analytics \(Indicator data sources\), Platform Analytics]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Create a library element

Convert an artifact and its children in a KPI tree into a KPI Composer cross-project library element.

## Before you begin

You need an existing project with a KPI tree with at least one artifact.

**Important:**

This application is being prepared for future deprecation. It will be hidden and no longer available for activation but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://hi.service-now.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support knowledge base.

Role required: sn\_kpi\_composer.user \(own project\), sn\_kpi\_composer.admin \(any project\), admin. No role required for responsible user or user with edit access from project sharing.

## About this task

**Note:** You can nest library elements. In other words, you can create a library element from an artifact that includes another library element among its descendants. The elements of the original library element are included in the new, higher-level one. The original library element still exists and can be included in a KPI tree on its own.

## Procedure

1.  Open the Analysis tab of a KPI Composer project.

2.  Select an artifact in the tree.

    Select an artifact that you want to be able to reuse in other projects. If you want to reuse a group of artifacts, select the root artifact. All descendant artifacts of the root artifact will be included in the library element.

    In this example, you want to reuse the "Improve Customer Service Quality" critical success factor. You want to use it with its two child measurements "% of incidents resolved on time" and "% of major incident first call resolution."

    \[Omitted image "kpi-comp-block-reuse.png"\] Alt text: Artifacts in a KPI tree that you want to reuse in multiple projects.

3.  In the properties window of the artifact, select **Add this element to the library**.

    In this example, you have opened the properties of the "Improve Customer Service Quality" artifact and are about to click **Add this element to the library**.

    \[Omitted image "kpi-comp-add-element-library.png"\] Alt text: Properties window for an artifact showing the Add this element to the library link.


## Result

The selected artifact and its descendants are converted to a library element. A bookmark icon is added to each of their tiles to identify them as belonging to a library element. You can no longer edit them in the original project.

## "Improve Customer Service Quality" library element

This example shows the library element that results from the procedure steps. The root artifact is "Improve Customer Service Quality." The library element consists of it and the two measurements "% of incidents resolved on time" and "% of major incident first call resolution".

\[Omitted image "kpi-comp-library-element.png"\] Alt text: The library element from the example steps in the procedure.

## What to do next

A library element starts out as Personal in scope. Only the user who created it can add it to a KPI tree. If you have the admin or sn\_kpi\_composer\_admin role, you can change the scope of a library element to Global. All users can add Global library elements to their KPI trees.

You cannot edit a library element from inside a project.

**Parent Topic:**[Cross-project library elements](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/now-intelligence/performance-analytics/cross-project-artifact-libraries.md)

