---
title: Brazil Patch 2 Hotfix 1
description: The Brazil Patch 2 Hotfix 1 release contains fixes to these problems.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/brazil-patch-2-hf-1-PO.html
release: brazil
topic_type: reference
last_updated: "2026-12-04"
reading_time_minutes: 1
breadcrumb: [Patches and hotfixes]
---

# Brazil Patch 2 Hotfix 1

The Brazil Patch 2 Hotfix 1 release contains fixes to these problems.

-   **Build information:**

    Build date: 12-01-2026\_1935

    Build tag: glide-brazil-08-25-2026\_\_patch2-hotfix1-11-26-2026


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

Virtual Agent Web Client

 PRB2142810

</td><td>

The legacy NLU web client renders links within the web client iframe instead of opening a new tab

</td><td>

 

</td><td>

1.  Enable the legacy NLU web client.
2.  Create an NLU topic with a script that returns a link.
3.  Navigate to /esc \(or whichever portal has the legacy NLU client\).
4.  Run the topic.
5.  Select the link in the response.

 Expected behavior: The link brings the user to a new tab.

 Actual behavior. The link opens up in web client iframe.

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Brazil Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-2.md)
-   [Brazil Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-1.md)
-   [Brazil security and notable fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-security-notables.md)
-   [All other Brazil fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-all-other-fixes.md)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/available-versions.md)

