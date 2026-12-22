---
title: Jira integration script leading practices
description: The following leading practices are guidelines for creating Jira integration scripts.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/jira-integration-script-best-practices.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure Jira integration, User story integration, Scan Engine integrations, Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Jira integration script leading practices

The following leading practices are guidelines for creating Jira integration scripts.

## Script variables

The Jira field mapping script runs on the ServiceNow instance at the time a work item is created. Use the following variables to populate Jira fields from finding data.

|Variable|Description|
|--------|-----------|
|`payload`|The field mapping object sent to your Jira project. Set properties on this object to populate Jira fields.|
|`grFinding`|GlideRecord of the finding. Use this to read finding data for field mapping.|
|`workItemType`|The work item type selected for this integration.|
|`Key`|The Jira project key configured for this integration.|

## Leading practices

-   **Map finding fields to Jira fields via payload**

    Set properties on the `payload` object that correspond to your Jira project's field structure. Consult your Jira project configuration or the Jira REST API documentation to confirm the exact field keys expected by your project.

-   **Use grFinding to pull finding context**

    Access finding details using standard GlideRecord methods on `grFinding`. For example, use `grFinding.getValue('short_description')` to read the finding's short description and map it to a Jira summary field.

-   **Use Key and workItemType for dynamic routing**

    If your Jira environment has multiple projects or issue types, use `Key` and `workItemType` to conditionally route work items to the correct destination rather than hard-coding project keys in your script.

-   **Enable ES12 mode for modern JavaScript**

    To use modern JavaScript syntax, enable **ECMAScript 2021 \(ES12\) mode** in Scan Engine Properties before writing your mapping script.


**Parent Topic:**[Configure Jira integration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-jira-integration-options.md)

