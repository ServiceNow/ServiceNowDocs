---
title: Customize Scan Engine definitions
description: You can modify an existing definition to further customize and refine its scanning criteria or deactivate a definition.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/view-modify-scan-engine-properties.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 4
keywords: [scan engine definitions, customize, active, override, deactivate]
breadcrumb: [Scan Engine properties, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Customize Scan Engine definitions

You can modify an existing definition to further customize and refine its scanning criteria or deactivate a definition.

## Pre-defined definitions

There are various types of definitions available as a baseline in the Impact Scan Engine. For a complete list of category definitions and their weights in the Instance Health Score, see [Scan Engine definitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-definitions.md).

## Before you begin

A list of specific Scan Engine definitions are available in your instance and vary based on instance setup.

Scan Engine admins can toggle the Active field on any definition without using the override function. To modify other definition properties, you must use the Override Definition option. Any user with the Scan Engine user role can view definitions.

Role required: Scan Engine admin \(`sn_se.scan_engine_admin`\).

## About this task

Choose the action you need in the table, then follow the steps for that action.

|Action|What it does|Steps|
|------|------------|-----|
|Deactivate a definition|Stops the definition from running in any scan type. No override is needed.|Clear the **Active** checkbox, then select **Update**.|
|Override a definition|Turns the base system definition into an editable copy so you can change its required and optional fields.|Select **Override Definition**.|
|Edit an overridden definition|Changes the properties of an overridden definition.|Edit the fields, then select **Update**.|
|Manage applicable tables|Sets the tables a definition scans and the conditions that table records must meet.|From the **Applicable Tables** related list, select **New**.|
|Assign suites|Groups a definition into suites for scanning and reporting.|From the **Scan Engine Suites** related list, select **Edit**.|
|Restore the base definition|Deletes an override and re-enables the base system definition.|Delete the overridden definition.|

## Procedure

1.  Navigate to **ALL** &gt; **Impact** &gt; **Platform Health** &gt; **Definitions**.

2.  Select a definition number to open its details.

3.  Deactivate a definition
4.  To deactivate a definition without requiring an approval override, deselect the **Active** checkbox.

    The Active field is editable without requiring an override. This field deactivates the definition so it will no longer run in any scan type. No other changes to the definition are needed.

    **Note:** Minimum versions required are Scan Engine version 4.0.3 \(Zurich 11\) or Australia AP5.

5.  Select **Update**.

    **Note:** After you deactivate a definition, the next full, delta, or on-demand instance scan deletes its existing findings. Its exception reasons change to No Longer Required and become inactive, and this can't be undone. If you reactivate the definition, its findings return with later scans, and you must request and approve its exceptions again. Findings from application and update set scans are kept.

6.  Override a definition and modify its properties
7.  To modify other definition properties, select **Override Definition**.

    When a definition is overridden, the base system definition will no longer be used in any scan type \(real-time, scheduled, update set, application, or on demand\). All fields in the overridden definition become editable. You can then modify the required and optional fields. Refer to [Create custom Scan Engine definitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/create-scan-engine-definitions.md) for complete field details.

8.  When updating an overridden definition, review the override field information.

    -   The **Override** field is only visible if a base definition has been overridden using **Override Definition**.
    -   Deleting an overridden definition re-enables the base system definition.
    -   Overridden definitions are considered custom definitions. As a result, they are included in the count of 10 active custom definitions limit for Guided customers.
9.  Select **Update**.

    Related lists appear at the bottom of the definition screen.

10. Manage applicable tables
11. In the **Applicable Tables** related list, select **New**.

    In the New Applicable Table form, define the potential tables to scan:

    -   **Definition**: The definition that applies to this record. For the table defined in this record, if the condition matches, the definition in this field will record a finding.
    -   **Table**: Specific table that the definition runs against.
        -   **Configuration tables**: Definitions run against tables that extend the application file \(sys\_metadata\). Scans of these tables can be monitored in real time.
        -   **Non-configuration tables**: Definitions run against all other tables. Scans of these tables cannot be monitored in real time and will only be seen in the results of an update set, application, or other on-demand scan.
    -   **Global Scope**: Some global tables have a type of restricted access, called Caller Restriction. Special handling is required to access these tables from the Scan Engine scope.

        See [Restricted Caller Access](https://www.servicenow.com/docs/access?context=restricted-caller-access-privilege) for more information.

    -   **Conditions**: Defines the conditions that table records must meet to be scanned.
12. Assign suites to a definition
13. In the **Scan Engine Suites** related list, select **Edit**.

    In the **Edit Members** form, assign one or more suites to the definition:

    -   **Collection**: List of available suites that can be assigned to a definition.
    -   **Scan Engine Suites List**: Assigned suites for the current definition.
    Suites are used in reporting within the Analytics Dashboard. For more information, see [Scan Engine definition suites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/create-scan-engine-definition-suites.md).


## What to do next

Findings for this definition appear in the **Findings For This Definition** related list after an on-demand or scheduled scan. Resolved findings appear in **Resolved Finding Histories**.

-   **[Create custom Scan Engine definitions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/create-scan-engine-definitions.md)**  
The Scan Engine contains preexisting base system definitions and you can create your own.
-   **[Scan Engine definition suites](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/create-scan-engine-definition-suites.md)**  
Follow these steps to create or modify Scan Engine definition suites.
-   **[Create policies for Scan Engine](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/working-policies-scan-engine.md)**  
Policies let you determine how specific definition findings appear on analytics dashboards; you can ignore them completely or place them in a prioritized view.

**Parent Topic:**[Scan Engine properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-properties-overview.md)

