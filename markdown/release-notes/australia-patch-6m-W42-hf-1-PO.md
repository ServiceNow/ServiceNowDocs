---
title: Australia Patch 6m W42 Hotfix 1
description: The Australia Patch 6m W42 Hotfix 1 release contains fixes to these problems.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/australia-patch-6m-W42-hf-1-PO.html
release: australia
topic_type: reference
last_updated: "2026-12-09"
reading_time_minutes: 2
breadcrumb: [Patches and hotfixes]
---

# Australia Patch 6m W42 Hotfix 1

The Australia Patch 6m W42 Hotfix 1 release contains fixes to these problems.

-   **Build information:**

    Build date: 12-04-2026\_1024

    Build tag: glide-australia-02-11-2026\_\_patch6mw42-hotfix1-12-02-2026


**Important:** For more information about how to upgrade an instance, see .

For more information about the release cycle, see the [ServiceNow Release Cycle](https://support.servicenow.com/kb_view.do?sysparm_article=KB0547244).

**Note:** This ServiceNow AI Platform® major family release is now available in ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

## Fixed problem

<table id="all-other-fixes"><thead><tr><th>

Problem

</th><th>

Short description

</th><th>

Description

</th><th>

Steps to reproduce

</th></tr></thead><tbody><tr><td>

Horizon Component Library

 PRB2019006

</td><td>

Memory leak issue with the now-icon event handler

</td><td>

After opening and closing many tabs in the Service Operations Workspace \(SOW\) List page, the memory grows by 70 to 80MB.

</td><td>

1.  Open the SOW List page.
2.  Open 10 tabs and close all of them.
3.  Re-open the same tabs and close all of them.
4.  Open Dev Tools.
5.  Navigate to Memory &gt; Take a heap snapshot.

 Notice that the memory grows by 70 to 80MB.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2101604

</td><td>

Column filters issue in the Presentational List

</td><td>

The filter stays applied even after the user has removed the filter.

</td><td>

1.  Open any list built on the Presentational List \(now-list\), for example **Service Operations Workspace \(SOW\)** &gt; **Incidents** &gt; **All**.
2.  Open the column filter on a text column, such as 'Short description'.
3.  Type a value \(for example, 'email'\) and press **Enter**.

Observe that the list filters to matching records.

4.  Open the same column filter.
5.  Delete the text so the box is empty, and press **Enter**.

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Australia Patch 6m W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225386)
-   [Australia Patch 5](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-5.md)
-   [Australia Patch 4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-4.md)
-   [Australia Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-3.md)
-   [Australia Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-2.md)
-   [Australia Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-1.md)
-   [Australia security and notable fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-security-notables.md)
-   [All other Australia fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-all-other-fixes.md)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/available-versions.md)

