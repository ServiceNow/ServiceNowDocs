---
title: Integrate with SaaS applications
description: Create an integration profile to view software usage information and reclaim unused licenses to reduce software costs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/saas-license-management/create-integration-profile.html
release: australia
product: SaaS License Management
classification: saas-license-management
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [saas integrations, saas applications, third-party integrations, saas license management]
breadcrumb: [SaaS License Management, Software Asset Management, IT Asset Management, Asset Management]
---

# Integrate with SaaS applications

Create an integration profile to view software usage information and reclaim unused licenses to reduce software costs.

A SaaS integration profile pulls your company's software usage information from the software vendor. This information includes a list of all users and identifies which users haven't recently used the software.

## SaaS integration workflow

\[Omitted image "mmasset0021802-saas-integration.svg"\] Alt text: SaaS integration workflow: Initiate the connection in the software admin account, create an integration profile, add a software entitlement, and review the reclamation rule.

1.  Create an application in the software vendor's admin account to initiate a connection with your ServiceNow instance.
2.  Create an integration profile in Software Asset Management to view software usage information.
3.  Review the reclamation rule that the integration creates automatically.

    **Note:** The SaaS integration automatically creates a software model and a reclamation rule for the software. Always [review the reclamation rule](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/add-reclamation-rule-sub.md) to make sure that reclamation candidates are identified using the criteria you want.

4.  Create a software entitlement to track purchased licenses and cost. For more information, see, [Create a software entitlement](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/create-entitlements-workspace.md).
5.  Reclaim unused licenses to reduce software costs. For more information, see [Reclaim software](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/reclaiming-software-sam.md).

## Supported SaaS applications and reclamation rules

Each direct integration defines user activity differently. For each application, see [Reclamation rules for SaaS and SSO applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/reclamation-rules.md) to find the following information:

-   **Supported applications**

    The applications that have a direct integration, with a link to the setup topic for each.

-   **Activity considered for reclamation:**

    The user activities that count toward the reclamation time limit. A subscription is reclaimed when none of the listed activities occurs within that limit.

-   **Automated reclamation**

    Whether the subscription is reclaimed automatically, and what happens to the user's account afterward.


## Custom integration

-   If you want to integrate with a SaaS application that isn't listed with the supported applications, you can create a custom integration profile. For more information, see [Create a custom integration profile](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/saas-license-management/create-integration-custom.md).
-   You can also integrate with SaaS applications using the Configuration Console for Software Asset Management. For more details about the Configuration Console, see [Configuration Console for Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/config-console-sam.md).

**Related topics**  


[Configuration Console for Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/config-console-sam.md)

[Configuration Console overview](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/config-console-overview.md)

[Configure Software Asset Management using the Configuration Console](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/configure-sam-from-config-console.md)

