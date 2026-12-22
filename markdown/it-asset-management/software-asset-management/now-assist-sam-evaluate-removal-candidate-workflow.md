---
title: ServiceNow Otto for Software Asset Management \(SAM\) AI agent collection to evaluate software removal candidate agentic workflow
description: Use the Evaluate software removal candidate agentic workflow to assess installed or subscription-based software for potential removal by analyzing their usage over a specified period and determining the total number eligible for removal. After user confirmation, the workflow initiates the eligible removal candidate for reclamation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/now-assist-sam-evaluate-removal-candidate-workflow.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Use agentic workflows, Using AI in Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# ServiceNow Otto for Software Asset Management \(SAM\) AI agent collection to evaluate software removal candidate agentic workflow

Use the Evaluate software removal candidate agentic workflow to assess installed or subscription-based software for potential removal by analyzing their usage over a specified period and determining the total number eligible for removal. After user confirmation, the workflow initiates the eligible removal candidate for reclamation.

## Evaluate software removal candidate overview

Use the Evaluate software removal candidate agentic workflow to identify and evaluate genuine software removal candidates and recommend software installations for reclamation. You can start the workflow from the Removal candidates page or from the reclamation summary list. After you confirm, the workflow initiates reclamation of the eligible removal candidates.

You must have the following prerequisites for running the Evaluate software removal candidate agentic workflow:

-   Your organization has a software asset management system integrated with AI agents.
-   Access to the ServiceNow Otto panel.
-   AI agents have access to reclamation rules, removal candidates, products, and license metric results.

## Evaluate software removal candidate agentic workflow

By automatically examining and verifying software removal candidates, the Evaluate software removal candidate agentic workflow helps in reducing manual effort, minimizing compliance risk, and unlocking measurable license cost savings.

Any removal candidates that is in the **Ready** state can be reclaimed

To initiate the agentic workflow, perform the following steps:

1.  In the Software Asset Workspace, follow one of the following navigation options:

    -   1.  Navigate to **License usage** &gt; **Reclamation**.
2.  Select the Otto icon \[Omitted image "icon-otto-outline-24.svg"\] in front of a record to assess installed or subscription-based software for potential removal.

    This action triggers the Software removal candidate evaluation AI agent that analyzes usage over a specified period and determines the total number of eligible removal candidates.

    -   1.  Navigate to **License usage** &gt; **Publishers**.
2.  Select a publisher and then select the **Removal candidates** tab.
3.  Select **Evaluate removal candidates**.
    The panel prompts you to select a product for evaluating software removal candidates.

    The prompt changes based on the page from where you initiated the agentic workflow:

    -   If you start from the Removal candidates page, you're prompted to choose a product from all the available publishers.
    -   If you start from the Publisher details page, the products are narrowed down to the specific publisher.
    -   If you start from the software model results tab within the Publisher details page, you're prompted to select removal candidates only for that particular product.
2.  Select a product from the product suggestion list for reclamation of removal candidates.

    The AI agent initiates several checks using multiple criteria, such as the product ID, whether it's installed or subscription-based software, and its last usage, among other metrics. If any check fails, the panel displays an error message indicating that the workflow can't continue. If all the checks are successful, a message appears indicating the number of removal candidates identified for the particular product. The AI agent then prompts you if you would like to reclaim the software. If you confirm, the reclamation process begins. After the process is complete, the agent informs you about all the removal candidates that were successfully reclaimed for the specific product.

    After a removal candidate is reclaimed by the agentic workflow, the **Activity** tab in the removal candidate record is updated with relevant work notes.


## AI agents used in the Evaluate software removal candidate agentic workflow

|AI agent|AI agent role|
|--------|-------------|
|Software removal candidate evaluation AI agent|Identifies or proposes removal candidates from a software product by assessing their usage within a set time frame. The agent ensures that the total number of eligible candidates for reclamation is notified to the user, while excluding any VIP users.|

**Parent Topic:**[Using agentic workflows in ServiceNow Otto for SAM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/using-now-assist-sam-ai-agents-usecases.md)

