---
title: Configure SCCM for Software Asset Management
description: Set up Microsoft SCCM for Software Asset Management to populate the Software Installation \[cmdb\_sam\_sw\_install\] table with client software found in your environment. You can also set up SCCM for Client Software Distribution to reclaim unused and underused software.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-asset-management/software-asset-management/configure-sccm-sam.html
release: australia
product: Software Asset Management
classification: software-asset-management
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 2
keywords: [SCCM, Microsoft SCCM, Service Graph connector for Microsoft SCCM, Client Software Distribution, software reclamation, Software Installation]
breadcrumb: [Configuring Software Asset Management, Software Asset Management, IT Asset Management, Asset Management]
---

# Configure SCCM for Software Asset Management

Set up Microsoft SCCM for Software Asset Management to populate the Software Installation \[cmdb\_sam\_sw\_install\] table with client software found in your environment. You can also set up SCCM for Client Software Distribution to reclaim unused and underused software.

## Before you begin

**Tip:** Sign up for the [Software Asset Management: Integration with SCCM for Reclamation and Distribution](https://nowlearning.service-now.com/lxp?id=overview&sys_id=bfd3d509db9eb300de3cdb85ca961972&type=course) course to learn about SCCM setup, reclamation, and more.

Role required: sn\_client\_sf\_dist.csd\_admin or admin

## Procedure

1.  Request and install the Service Graph connector for Microsoft SCCM application from the [ServiceNow Store](https://store.servicenow.com/).

    For more information, see [Service Graph connector for Microsoft SCCM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/cmdb-integration-sccm.md).

2.  If you need to reclaim unused and underused software, set up SCCM for Client Software Distribution \(CSD\).

    1.  Request the [Client Software Distribution](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/t_ActivateClientSWDistribution.md) \(com.snc.orchestration.client\_sf\_distribution\) plugin.

        Client Software Distribution is dependent on [Orchestration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/r-orchestration.md).

    2.  In SCCM, create an application, install collection, and uninstall collection for any software that doesn't already have these items.

        After you create these items, you can then deploy the application for both the install and uninstall collection. For detailed instructions, see [Create and deploy an application with SCCM](https://docs.microsoft.com/en-us/configmgr/apps/get-started/create-and-deploy-an-application) and [Create collections in SCCM](https://docs.microsoft.com/en-us/configmgr/core/clients/manage/collections/create-collections) from the Microsoft SCCM product documentation.

        To reclaim software, an application, install collection, and uninstall collection must exist for the software. If you installed software manually or using an SCCM legacy package, you must still create these items so that you can reclaim the software.

        **Note:** If you installed software using an SCCM legacy package, you can use [Microsoft Package Conversion Manager](https://docs.microsoft.com/en-us/configmgr/apps/pcm/package-conversion-manager) to create the application.

3.  [Set up the MID Server](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/mid-server-installation.md).

4.  [Configure SCCM and the ServiceNow AI Platform](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/t_RetrieveSCCMDataClientSWDist.md).

5.  To offer an application from the Service Catalog, [create a catalog item](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/t_CreateCatItemSCCMApp.md).


## What to do next

After you configure SCCM and discovered your software applications, you can [create reclamation rules](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/create-reclamation-rule-sccm.md) to identify unused or underused software, [view software usage](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/view-sw-usage-workspace.md), and [reclaim software](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/t_AddAReclCandidate.md).

**Parent Topic:**[Configuring Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-asset-management/software-asset-management/Config-sam-workspace.md)

