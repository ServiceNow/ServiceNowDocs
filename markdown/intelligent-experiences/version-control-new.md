---
title: Version control for agentic AI assets
description: Version control lets you save, compare, and switch between versions of the instructions that guide an agentic AI asset.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/version-control-new.html
release: australia
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 1
keywords: [version control ai agent]
breadcrumb: [Configure AI Agent Studio, AI Agent Studio, Enable AI experiences]
---

# Version control for agentic AI assets

Version control lets you save, compare, and switch between versions of the instructions that guide an agentic AI asset.

When you build an agentic AI asset, small changes to instructions and tools can noticeably change how the asset behaves. Version control gives you a way to manage those changes over time.

With version control, you can:

-   Save a snapshot of your asset as a named version before you make a change.

-   Experiment with different approaches without losing earlier work.

-   Switch back to a previous version if a change doesn't perform as expected.

-   Review the history of a version, including who modified it and any notes, from the version details **Activity** tab.


Each version stores the information in the **Expected behavior**, **Tools**, and **Access rules** sections. Saving to a new version does not capture triggers, channels, evaluation/test data, or model/provider configuration.

## Where to find version control

When you open an agentic AI asset in the node map, the name of the current version is visible in the header along with the name. If you open the setup view of the asset for editing, the version control dropdown is the first setting. The current version is highlighted and active.

## Managing versions

Selecting **Version details** shows you additional information about the version, such as description and tags. You can also view the activity of version history.

Only the current version of an asset is editable. Previous versions are read-only until they are made the new current version.

For steps to manage versions, see [Create a version of an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/create-version-new.md) and [Change the version of an agentic AI asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/switch-version-new.md).

