---
title: Developer Sandboxes entitlements
description: Your company's entitlements determine whether you have access to Developer Sandboxes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/developer-sandboxes/dev-sbx-entitlements.html
release: brazil
product: Developer Sandboxes
classification: developer-sandboxes
topic_type: reference
last_updated: "2026-11-18"
reading_time_minutes: 2
keywords: [developer sandboxes, sandbox entitlements, sandbox license, sandbox license admin, license allocation, sandbox packs, free sandboxes, non-production instances, self-serve license assignment]
audience: administrator
breadcrumb: [Install and configure, Developer Sandboxes, Build, AI Workflow Factory Prime, Agentic app development, Building applications]
category: Developer Sandboxes
---

# Developer Sandboxes entitlements

Your company's entitlements determine whether you have access to Developer Sandboxes.

A free pack of four sandboxes is automatically available to all organizations. The free pack can be assigned to one non-production instance and can't be split across instances.

**Note:** Both the production and the non-production instances must be on Brazil to use the four free sandboxes.

You can use the four free sandboxes on the same instance as purchased sandboxes, for a maximum of 34 sandboxes on an instance.

The free sandboxes aren't enabled automatically on every Brazil instance. To use them, upgrade your production instance to Brazil and run the license management setup from that production instance. For details on installation, including the plugin that must be installed, see [Developer Sandboxes installation](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/developer-sandboxes/dev-sbx-installing.md). Don't run the license management setup from a development or other non-production instance. For more information, see [License assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/developer-sandboxes/dsb-license-allocation-about.md).

In addition to the free sandboxes, Developer Sandboxes entitlements include the following parameters:

-   Developer Sandboxes is a standalone product and isn't included with any other product.
-   Developer Sandboxes are packaged in increments of ten. One license is 10 sandboxes.
-   Developer Sandboxes packs are purchased at the organization level. After purchase, a sandbox license admin can distribute packs across non-production instances using the self-serve license assignment UI in App Engine Management Center \(AEMC\). Each instance must receive at least one full pack. For more information, see [License assignment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/developer-sandboxes/dsb-license-allocation-about.md).
-   Entitlements can be stacked, supporting up to 30 sandboxes per instance. For more information on suggested number of entitlements per instance, see [General guidelines and use cases for Developer Sandboxes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/developer-sandboxes/dev-sbx-general-guidelines.md).

For details on how to check your entitlements, see [Viewing instance-level entitlements in Subscription Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/viewing-instance-level-entitlements.md).

**Parent Topic:**[Developer Sandboxes installation and configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/developer-sandboxes/dsb-configuring-landing.md)

