---
title: Edit a tag-based service family in the Service Mapping Workspace
description: Change the name, description, update setting, or tag categories of a tag-based service family in the Service Mapping workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/service-mapping/edit-tag-based-family-workspace.html
release: australia
product: Service Mapping
classification: service-mapping
topic_type: task
last_updated: "2026-11-04"
reading_time_minutes: 2
breadcrumb: [Using Service Mapping, Service Mapping, ITOM Visibility, IT Operations Management]
---

# Edit a tag-based service family in the Service Mapping Workspace

Change the name, description, update setting, or tag categories of a tag-based service family in the Service Mapping workspace.

## Before you begin

Access to tag-based service mapping in the Service Mapping workspace requires the installation of Service Mapping Plus version 1.16.3. For more information, see [Install Service Mapping Plus](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/install-service-mapping-plus.md).

Role required: service\_mapping\_admin

## About this task

Changing the tag categories of a family that has mapped services detaches those services from the family and deletes the current service candidates. The detached services still exist.

The following limits apply to the tag categories of a family:

-   A family must keep at least one tag category.
-   By default, a family can have up to three tag categories.
-   You can't rename a tag category that is assigned to a service family.

## Procedure

1.  Navigate to **Workspaces** &gt; **Service Mapping**, then select the Tag-based Service Mapping icon \[Omitted image "tag-outline-24.svg"\] Alt text: from the navigation pane.

2.  Select the Service families with categories widget.

3.  Select the service family to edit.

4.  On the **Details** tab, update the family fields.

    |Field|Description|
    |-----|-----------|
    |Service family name|The name of the family.|
    |Service family description|A description of the family.|
    |Regularly update service candidates|Option to update the service candidates of the family on a schedule.|

5.  Under **Tag categories**, change the tag categories of the family.

    -   To change the tag values of a category, select the **edit tag values** icon, update the values in the **Define tag values** window, and select **Save**.
    -   To clear the tag values of a category, select the **delete all tag values** icon.
    -   To remove a category from the family, select the **remove this tag category** icon.
    -   To change the order of the categories, select the **move up** or **move down** icon.
    -   To add an existing category, enter its name in the **Search existing tag categories** field and select it from the list.
    -   To add a category that doesn't exist yet, select **Create a new category**, enter the **Tag category name** and the **Tags**, and select **Save**.
6.  Select **Save**.

    If the family has mapped services, a message explains that modifying a tag category detaches all mapped services and deletes the current service candidates. Select **Close**.

7.  If you changed the tag categories, select the **Service candidates** tab.

8.  Select **Update candidates** to generate a new list of service candidates.


## What to do next

To map the new candidates, see [Map your service instances using tags in the Service Mapping Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/map-tag-based-services-workspace.md).

**Parent Topic:**[Using Service Mapping](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/service-mapping/using-service-mapping.md)

**Related topics**  


[Deleting tag-based items in the Service Mapping Workspace]()

