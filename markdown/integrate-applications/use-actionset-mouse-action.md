---
title: Use the ActionSet Mouse action
description: Do various mouse device actions on the desktop, Windows applications, and web pages on the Internet Explorer browser using the ActionSet Mouse action in RPA Desktop Design Studio.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/integrate-applications/use-actionset-mouse-action.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Use the ActionSet component, Actions \(UI\), Automation components, RPA Desktop Design Studio, Robotic Process Automation \(RPA\) Hub, Workflow Data Fabric]
solution_area: Data and Analytics
solution_area_id: SOLU028
---

# Use the ActionSet Mouse action

Do various mouse device actions on the desktop, Windows applications, and web pages on the Internet Explorer browser using the ActionSet Mouse action in RPA Desktop Design Studio.

## Before you begin

Role required: none

## About this task

Configure the properties for the ActionSet Mouse action. For more information about these properties, see [ActionSet-Mouse Action properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/actionset-actions-properties.md).

## Procedure

1.  Right-click the anchor.

    To know about the anchor, see [Anchor](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/anchor.md).

2.  Click **Mouse Action**.

3.  Drag and place the green plus icon \(\[Omitted image "green-plus-icon.png"\] Alt text: Green plus icon.\) to the location on the captured image where the component will perform an action.

4.  To specify a mouse device action, select the action from the Type list in the PROPERTIES pane.

    The default action is LeftClick.

5.  Close the ACTIONSET SETTINGS window.

6.  Connect the data port of the ActionSet Mouse action to the corresponding port of the other components as described in the following table.

    |Port type|Port name|Data type|Purpose of connection|Mandatory?|Notes|
    |---------|---------|---------|---------------------|----------|-----|
    |Data In|MouseAction|Boolean|If True, the Mouse action is performed, else, it is not performed.|No. Connecting the port is optional.|This port is exposed if the Expose Port option is enabled in the PROPERTIES pane.|

7.  To test the component, under the **DESIGN** tab, click **Run**.


**Parent Topic:**[Use the ActionSet component](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/integrate-applications/use-actionsui-actionset.md)

