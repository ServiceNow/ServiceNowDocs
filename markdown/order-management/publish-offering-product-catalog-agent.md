---
title: Manage product offerings using the product offering AI agent
description: Copy a product offering, create a new version, sync its configuration, and move it to a new status, including publishing it, by asking the product offering agent in natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/publish-offering-product-catalog-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 3
keywords: [publish, product offering, product offering agent]
breadcrumb: [Publishing and managing catalog entity versions, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Manage product offerings using the product offering AI agent

Copy a product offering, create a new version, sync its configuration, and move it to a new status, including publishing it, by asking the product offering agent in natural language.

## Before you begin

To sync the configuration data to ServiceNow CPQ, advanced configuration must be turned on and the CPQ Integration app must be installed.

Role required: sn\_prd\_pm.product\_catalog\_manager or sn\_prd\_pm.product\_catalog\_admin, and now\_assist\_panel\_user

## About this task

The copy, version, and sync steps are optional and independent of each other. The last two steps move the offering to a new status.

Type each request in the message box of the ServiceNow Otto panel, and select the send icon. You can describe the task, or name the agent, for example `Use the product offering agent to copy this offering`.

## Procedure

1.  In the workspace header, select the ServiceNow Otto icon.

    To work on an existing offering, open it first. The panel shows the offering number above the message box, so you can refer to it as this offering.

    The ServiceNow Otto panel opens on the right.

2.  Start a new conversation by selecting the new conversation icon.

3.  To start from an existing offering, ask the agent to copy it.

    The agent creates a new Draft offering with the source offering's characteristics, units of measure, categories, and relationships, the same as the **Copy** action on the form. The source offering doesn't change.

4.  To change a Published offering, ask the agent to create a version.

    This works only for a Published offering that is the latest published version. For more about versions, see [Creating and publishing product offering versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-publishing-new-versions-product-offerings.md).

    The agent creates the new version in Draft status, the same as the **Create New Version** action in the UI.

5.  If the offering is configurable, ask the agent to sync its configuration.

    The agent runs the same checks as the **Create configuration** and **Update configuration** actions on the form. A Published offering with no configuration can only be updated, not created.

    The could take about a minute to complete the synchronization. Ask the agent for the status, or check **Configuration Status** on the offering.

6.  Ask the agent to move the offering to a new status, and name the offering and the status.

    The statuses you can move to depend on whether the extended life cycle is turned on. To turn on the extended life cycle, see [Enable extended life cycle states for product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-extended-lifecycle-states.md).

    |Current status|Moves allowed with extended life cycle on|Moves allowed with extended life cycle off|
    |--------------|-----------------------------------------|------------------------------------------|
    |Draft|In Test|Published|
    |In Test|Staged|Published|
    |Staged|Published or Retired|Published|
    |Published|Retired|Retired|
    |Retired|Archived|Archived|

7.  Review the status change, and select **Yes** to approve it.

    For a move to In Test or Staged, the agent tells you that the offering will be available in the sales catalog. Whether catalog consumers can see an offering in In Test or Staged depends on the prepublish visibility property. For the property, see [Product Catalog Management properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-management-properties.md).

    The approval request names the offering and the new status, for example `Approve changing PRDOF00001 - Laptop bundle to status In Test.` If you select **No**, the agent drops the change.

    If the catalog rules reject the change, the agent tells you that the status wasn't changed, but not which rule failed. Check the offering on the form. A missing category is a common cause.

    If publishing is rejected, publish the offering from the product offering form.


**Parent Topic:**[Publishing and managing catalog entity versions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publishing-managing-catalog-entity-versions.md)

