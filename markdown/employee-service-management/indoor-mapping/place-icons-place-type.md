---
title: Create Indoor Mapping icons and place types
description: To manage places and place types in Indoor Mapping Map Studio, start with creating icons for places, and then create a place type.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/employee-service-management/indoor-mapping/place-icons-place-type.html
release: brazil
product: Indoor Mapping
classification: indoor-mapping
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Manage places, Manage map objects and data, Indoor Mapping, Workplace Service Delivery, Employee Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create Indoor Mapping icons and place types

To manage places and place types in Indoor Mapping Map Studio, start with creating icons for places, and then create a place type.

## Before you begin

Indoor Mapping place icons are used for places and to define what you see on your map. The icons are also used to style your place types. Place type sure used to categorize places. You can show or decide not to display places in a view. Place types have the following:

-   Name
-   Icon
-   Color \(in case of a polygon\)

Role required: map admin, map editor, map editor limited

## Procedure

1.  Navigate to **All** &gt; **Indoor Mapping** &gt; **icons**.

    The Indoor Mapping icons page appears. To edit an existing icon select an icon and apply your edits.

2.  Select **New** to create new icons.

3.  Complete the following information on the new icon record page:

    1.  **Name**: Name of the icon.

    2.  **Image file**: Select and add an image file to be used as icon image.

    3.  **Title**: Image title to download the icon as a PNG file.

        The size of the image is automatically adjusted to right size and shape by the Indoor Mapping Map Studio.

    4.  **Active**: The icon must be active to appear in the studio and on your building to add value and differentiate your place types on the map.

4.  Click **Update**.

    The new icon for Indoor Mapping place type is created.

5.  After creating the icons, you need to create the Place Types.

    Place Types are displayed with your Icon on the Map Studio to differentiate places on the map.

6.  Navigate to **All** &gt; **Indoor Mapping** &gt; **Place Types**.

7.  Select **New** to create a new Place Type record.

    On the form, fill in the fields

<table id="table_rxc_kk5_fwb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

Define the name of the place type.

</td></tr><tr><td>

Default marker icon

</td><td>

Search and select the required icon from the list.

</td></tr><tr><td>

Default stroke color

</td><td>

Color you want the Place Type to display on the Map Studio.Put the hash \(\#\) symbol for the hexadecimal color for Map Studio to recognize and differentiate \(Only available for polygons\). For example: \#008000 for Green color.

</td></tr><tr><td>

Default stroke opacity

</td><td>

For the opacity, select a range between 0 and 1 \(Only available for polygons\)Here '0' denotes transparent and '1 'denotes opaque.

</td></tr><tr><td>

Default stroke width

</td><td>

The thickness of the outline or stroke of your place type.

</td></tr><tr><td>

Default polygon display

</td><td>

This option is enabled by default. Clear the selection if you want the place type to appear as a point on the map.A polygon will present the surface of a room, for example, meeting rooms or any other closed room. The point is used to represent a place that is not fixed or to represent a place that is not in a closed room like a resting place or a telephone.

</td></tr><tr><td>

Default title display

</td><td>

Option to display the title of the place type on the Map Studio.

</td></tr><tr><td>

Default marker display

</td><td>

Select this option to display the icon of your place type on the Map Studio.

</td></tr><tr><td>

Active

</td><td>

Option to activate or deactivate or turn off the place types on maps.Turning off the place type will not remove the place type. It will be just inactive on your map, and there will be no points of interest in the map.

</td></tr></tbody>
</table>8.  Click **Submit**.

    After the settings are saved, you can see the list of campuses and buildings for which the place type is active.

9.  To set up your new Place Type, navigate to **All** &gt; **Indoor Mapping** &gt; **Map Studio.**

10. Select a campus and select **Manage places** to add and edit places.

    For more information, see [Manage places](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/indoor-mapping/manage-buildings.md) and [Edit with view editor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/indoor-mapping/edit-with-view-editor.md).


**Parent Topic:**[Manage places](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/employee-service-management/indoor-mapping/manage-buildings.md)

