---
title: Create a stockroom
description: Create stockrooms to assign places to assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/hardware-asset-management/view-create-stockroom.html
release: brazil
product: Hardware Asset Management
classification: hardware-asset-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Configure stockrooms, Configure, Hardware Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# Create a stockroom

Create stockrooms to assign places to assets.

## Before you begin

Role required: inventory\_admin

## About this task

Stockrooms are separate, standalone entities in the Asset Management application. When stock is low on a particular asset, stock rules can notify an asset manager, or automatically transfer inventory from one stockroom to another.

## Procedure

1.  Create a stockroom.

<table id="choicetable_njv_thg_kyb"><thead><tr><th align="left" id="d392120e95">

Interface

</th><th align="left" id="d392120e98">

Action

</th></tr></thead><tbody><tr><td id="d392120e104">

**Core UI**

</td><td>

1.  Navigate to **All** &gt; **Inventory** &gt; **Stock** &gt; **Stockrooms**.
2.  Select **New**.


</td></tr><tr><td id="d392120e140">

**Hardware Asset Workspace**

</td><td>

1.  Navigate to **All** &gt; **Hardware Asset Workspace** &gt; **Inventory**.
2.  Select **All stockrooms**.
3.  Select **New**.


</td></tr></tbody>
</table>2.  On the form, fill in the fields.

    |Field|Description|
    |-----|-----------|
    |Name|Display name of the stockroom type.|
    |Assignment group|Group that primarily uses the stockroom.|
    |Location|Physical location of the stockroom.|
    |Type|Type of stockroom, such as Field Agent or On site.|
    |Manager|Person in charge of the stockroom. Receives restocking notifications and requests for the stockroom's stock rules.|

3.  Select **Save**.


## Result

The stockroom is added to the list shown in the All stockrooms tab.

**Parent Topic:**[Configure stockrooms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/hardware-asset-management/configure-stockrooms-ham.md)

