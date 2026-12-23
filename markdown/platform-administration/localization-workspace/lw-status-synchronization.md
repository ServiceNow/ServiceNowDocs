---
title: Language Governance Center Home and translation job status
description: Start a translation request and monitor the current status of your translation requests from the Language Governance Center Home screen.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/platform-administration/localization-workspace/lw-status-synchronization.html
release: zurich
product: Localization Workspace
classification: localization-workspace
topic_type: concept
last_updated: "2026-12-07"
reading_time_minutes: 2
breadcrumb: [Exploring Language Governance Center, Language Governance Center \(formerly Localization Workspace\), Translation and localization, Configure core features, Administer]
---

# Language Governance Center Home and translation job status

Start a translation request and monitor the current status of your translation requests from the Language Governance Center Home screen.

## Overview of Language Governance Center Home

The Home screen of Language Governance Center is where you can launch a new translation request. Also, in the Home screen's **My Requests** list, you can track the progress of translation requests in the system.

-   A translation request that has been saved but not submitted has the State of **Draft**.
-   A translation request that has been submitted to the translation service provider has a State of **In progress** \(after its project has been packaged\).

\[Omitted image "lw-status-synchronization-home-overview.png"\] Alt text: The Home screen of Localization Workspace including the My Requests list displaying one saved translation request and one submitted request. A tab for a localization project is highlighted.

**Note:** When displayed in the Requests list, the Cost is based on a rate rounded up to the decimal place that is set in your Display Value Currency field. However, the calculation of the informational cost estimate uses the actual rate that you have configured in Localization Workspace. The calculation does not use the currency's display value. For more information, see [Identify the FX Currency field and its display parameters](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/platform-administration/currency-administration/fx-currency-display-parameters.md).

Language Governance Center extends and builds upon projects in Localization Framework. From the My Requests list you can review details of the translation request's project by selecting the **LF Project** number.

\[Omitted image "lw-status-synchronization-project.png"\] Alt text: A localization project tab which has been opened from the Home screen. The project details can be reviewed and optionally updated.

For information about creating a translation request, see [Requesting translations in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/platform-administration/localization-workspace/requesting-translations-localization-workspace.md).

## Translation request states

The state of translation requests in Language Governance Center corresponds to Localization Framework projects as follows.

<table id="table_yrw_dtn_bgc"><thead><tr><th>

State

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Draft

</td><td>

The translation request is saved but not submitted. Corresponding Localization Framework status: Draft.

</td></tr><tr><td>

Submitted

</td><td>

The translation request has been moved to Localization Framework, where the project and its tasks are being created. Corresponding Localization Framework status: \(N/A\).

</td></tr><tr><td>

In progress

</td><td>

The translation project and its tasks have been successfully created in Localization Framework and sent to the selected translation provider.Corresponding Localization Framework status: In Progress.

</td></tr><tr><td>

Complete

</td><td>

The translation project is complete and all tasks within the project are complete and closed.Corresponding Localization Framework status: Closed Complete.

</td></tr><tr><td>

Closed: Project Incomplete

</td><td>

The translation project is incomplete when at least one of the tasks within the project has been marked as closed but isn’t complete.Corresponding Localization Framework status: Closed Incomplete.

</td></tr></tbody>
</table>The status of your translation request is displayed in the My Requests list in the **State** column.

**Related topics**  


[States of Localization Framework projects and tasks](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/platform-administration/localization-framework/localization-task-states.md)

[Requesting translations in Language Governance Center \(formerly Localization Workspace\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/platform-administration/localization-workspace/requesting-translations-localization-workspace.md)

