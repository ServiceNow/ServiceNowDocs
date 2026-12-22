---
title: Governed Change field
description: The Governed Change field records whether a demand or project requires enhanced governance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/governed-change-field.html
release: brazil
topic_type: reference
last_updated: "2026-12-15"
reading_time_minutes: 1
keywords: [Governed Change]
breadcrumb: [Reference, Enterprise Change Governance, Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Governed Change field

The **Governed Change** field records whether a demand or project requires enhanced governance.

## Field values

|Value|Description|
|-----|-----------|
|Governed|The change was assessed and meets the governance threshold.|
|Not governed|The change was assessed and does not meet the governance threshold.|
|Exempt|The change is in scope for governance but is explicitly excluded.|
|Empty|The change has not been assessed. An empty value is the default for new demands, and for records that existed before the application was installed.|

**Important:**

An empty value means the change has not been assessed yet. It does not mean the change is not governed. Reports and conditions that test only for values other than **Governed** count unassessed records as not governed. Test for an empty value explicitly where the difference matters.

## Setting the value

Users who can edit the record set the field manually. No automation sets the value from an assessment result out of the box.

To set the value from an assessment result, configure post-assessment automation on the Smart Assessment template. Automating the value is the recommended approach, so that the governance decision follows the assessment instead of a manual step.

## Inheritance from demand to project

When a demand is promoted to a project, the project inherits the **Governed Change** value. The field map that carries the value across is part of the Strategic Planning Workspace integration configuration. For more information, see [Configure governance field maps](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/enable-gvrnc-for-plng-items.md).

## Where the field appears

The field appears on the **Details** tab, in both the Default view and the Investment Currency view, in these places:

-   The project record in Project Workspace.
-   The planning item page in Strategic Planning Workspace.

The field is present on demand records and project records, and on their Alignment Planning equivalents.

