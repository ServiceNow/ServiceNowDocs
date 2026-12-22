---
title: Installs without a matching subscription
description: Use the Installs Without a Matching Subscription report to view all the software installs that don't have a corresponding user subscription and support SaaS governance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/software-asset-management/installs-without-matching-subs-report.html
release: brazil
product: Software Asset Management
classification: software-asset-management
topic_type: reference
last_updated: "2026-12-01"
reading_time_minutes: 1
breadcrumb: [Software Asset Management references, Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Installs without a matching subscription

Use the Installs Without a Matching Subscription report to view all the software installs that don't have a corresponding user subscription and support SaaS governance.

**Important:** To view the Installs Without a Matching Subscription report, you must have the following:

-   The latest version of the Software Asset Management - SaaS License Management application from the [ServiceNow Store](https://store.servicenow.com/). For more information, see [Request SaaS License Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/saas-license-management/request-saas-license-management.md).
-   Latest data on software installs and user subscriptions.

You can filter and export the report data to address SaaS governance and inventory cleanup. This report lists software installs that couldn't be matched to a user subscription. An install appears in this list when it meets the following conditions:

-   it has no assigned user
-   the assigned user has no matching subscription
-   the subscription user isn't resolved
-   the product or edition of the software install doesn't match the subscription

View this report by navigating to **Software Asset Workspace** &gt; **License usage** &gt; **Reports**.

|Field|Description|
|-----|-----------|
|Display name|Name of the software install.|
|Publisher|Publisher of the software install.|
|Version|Version of the software install.|
|Discovery model|Discovery model to which this software install belongs.|
|Installed on|The date of installation of the software product.|
|Assigned to|The user to which this software product is assigned.|
|Install type|The type of software install such as licensable SaaS, non-licensable, or hybrid software product.|

**Parent Topic:**[Software Asset Management references](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/references.md)

**Related topics**  


[License usage view](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/sam-workspace-workbench.md)

