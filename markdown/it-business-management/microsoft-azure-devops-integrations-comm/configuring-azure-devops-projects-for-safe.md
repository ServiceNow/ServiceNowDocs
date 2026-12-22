---
title: Configuring Azure DevOps projects for SAFe
description: Set up SAFe related configuration in Azure DevOps projects and understand the workflow of SAFe PI and Sprint integration with Azure DevOps.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-business-management/microsoft-azure-devops-integrations-comm/configuring-azure-devops-projects-for-safe.html
release: australia
product: Microsoft Azure DevOps Integrations Comm
classification: microsoft-azure-devops-integrations-comm
topic_type: concept
last_updated: "2026-12-12"
reading_time_minutes: 2
breadcrumb: [Configuring Azure DevOps integration with SAFe, Setting up the integration between Microsoft Azure DevOps and Agile Development 2.0, Microsoft Azure DevOps Integration for Agile Development, Strategic Portfolio Management]
---

# Configuring Azure DevOps projects for SAFe

Set up SAFe related configuration in Azure DevOps projects and understand the workflow of SAFe PI and Sprint integration with Azure DevOps.

After creating map configuration for SAFe entities, [import areas, teams, and iterations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/microsoft-azure-devops-integrations-comm/import-areas-teams-azure-agile.md) for your Azure DevOps projects and update the following fields. These fields appear and are mandatory when **Sync Sprints** is selected and the process mapping has a table map for SAFe stories.

-   **Agile Release Train**: Select an agile release train \(ART\).
-   **ART Iteration Path**: Select an iteration that is an equivalent to the parent of PI.

    **Note:** If the ART Iteration Path lookup \(\[Omitted image "lookup\_icon.png"\] Alt text: Lookup icon\) does not return any records, [import areas, teams, and iterations from Azure DevOps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/microsoft-azure-devops-integrations-comm/import-areas-teams-azure-agile.md) and try again.

    For the example shown in the following screenshot, **Fabrikam** must be selected as the ART Iteration path.


The application will then automatically identify PI 1 as the program increment. Sprint 1, Sprint 2, and so on, are identified as the corresponding SAFe sprints in the ServiceNow instance.

\[Omitted image "safe-pi-sprint.png"\] Alt text: Azure DevOps SAFe project example.

**Important:**

-   To create [team integration settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/microsoft-azure-devops-integrations-comm/set-up-import-export-azure-agile.md) for a project, the SAFe teams must be a part of the project's ART.
-   All teams of an ART must share the same sprint cycle.

## SAFe sprint and PI integration workflow

\[Omitted image "SAFe-Sprint-ADO-Import-Sprints.jpg"\] Alt text: Import Sprints workflow between SAFe and Azure DevOps.

## Requirements for exporting PIs and SAFe sprints

The system exports a PI to Azure DevOps only when all of the following are true:

-   On the Azure DevOps project, **Export Work Items** and **Sync Sprints** are selected.
-   The Azure DevOps instance is connected.
-   The project has an **Agile Release Train** and an **ART Iteration Path**.
-   The process mapping of the project has a table map for SAFe stories.
-   The PI is in the Draft, Planning, or Current state.

The system exports a SAFe sprint only after it exports the PI that the sprint belongs to.

The system links the sprints of a SAFe team to an Azure DevOps team only when a Team Integration Settings record exists for that team. For more information, see [Associate Azure DevOps projects with assignment groups in Agile Development 2.0](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-business-management/microsoft-azure-devops-integrations-comm/set-up-import-export-azure-agile.md).

The rules that export a PI or sprint when you change or delete it run only for changes made in the UI. After you select **Export Work Items** and **Sync Sprints** on a project, or change its ART, the system exports the PIs of that ART that it didn't export before.

