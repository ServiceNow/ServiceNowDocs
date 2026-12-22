---
title: Preserve Scan Engine data during a clone
description: Add the Scan Engine preservers and exclusions to your clone profile so that Scan Engine data on the target instance is kept after a clone.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/impact/scan-engine-clone-preserve-task.html
release: brazil
topic_type: task
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Activate Scan Engine and review settings, Guided Setup \(Legacy\), Configuring Impact, Impact]
---

# Preserve Scan Engine data during a clone

Add the Scan Engine preservers and exclusions to your clone profile so that Scan Engine data on the target instance is kept after a clone.

## Before you begin

Complete the following prerequisites:

-   Scan Engine is installed on the source instance. If you clone from a production instance, you can deactivate Scan Engine there, but it must remain installed so that its preservers and exclusions stay available.
-   You can identify the clone profile to use for clone requests.

Role required: clone\_admin

## About this task

Scan Engine ships with predefined preservers and exclusions. These records protect Scan Engine tables on the target instance from being overwritten during a clone.

Perform this task during the configuration stage, on the source instance, before you request a clone. Repeat the steps if you use a new clone profile or if the Scan Engine records change in a later release.

**Warning:** If you don't add these records to your clone profile, a clone that uses the System Profile overwrites the Scan Engine tables on the target instance, and the data is lost. Check the target instance for a backup before you run a clone.

## Procedure

1.  Navigate to **All** &gt; **Clone Admin Console** &gt; **Clone Home**.

2.  Select **Definitions** from the secondary navigation bar.

3.  Select the **Preservers** tab.

4.  Add each Scan Engine preserver listed in [Scan Engine clone profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-clone-preserve-reference.md) .

    **Note:** Select **New** for each record and enter the name exactly as shown.

5.  Select the **Exclusions** tab, then add each Scan Engine exclusion listed in [Scan Engine clone profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/scan-engine-clone-preserve-reference.md).

6.  Add all of the Scan Engine preservers and exclusions to the clone profile used for clone requests.

    Add the records to a custom clone profile instead of the System Profile to preserve Scan Engine data.


## Result

The Scan Engine preservers and exclusions are active in your clone profile, and a clone request keeps Scan Engine data on the target instance.

**Parent Topic:**[Activate Scan Engine and review settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/impact/configure-initial-scan-engine-settings.md)

**Related topics**  


[Clone Admin Console overview](https://www.servicenow.com/docs/r/xanadu/platform-administration/Clone-UI.html)

[Create a clone preserver](https://www.servicenow.com/docs/r/australia/platform-administration/create-new-clone-preserver.html)

