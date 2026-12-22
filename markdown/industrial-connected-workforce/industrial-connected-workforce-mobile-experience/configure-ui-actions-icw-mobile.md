---
title: Configure UI actions in the Now Mobile Agent application
description: Enable or disable the desired UI actions to reduce the load on mobile devices. In some factory areas, the internet connection can be slow or unstable. To keep the app working smoothly, you can set it up to load only the most important information.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/industrial-connected-workforce/industrial-connected-workforce-mobile-experience/configure-ui-actions-icw-mobile.html
release: australia
product: Industrial Connected Workforce Mobile Experience
classification: industrial-connected-workforce-mobile-experience
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Configure the Now Mobile Agent application, Set up the Industrial Connected Workforce Mobile Agent, Configure, Industrial Connected Workforce Mobile Experience, Industrial Connected Workforce]
category: translation-type:source
---

# Configure UI actions in the Now Mobile Agent application

Enable or disable the desired UI actions to reduce the load on mobile devices. In some factory areas, the internet connection can be slow or unstable. To keep the app working smoothly, you can set it up to load only the most important information.

## Before you begin

Role required: sn\_icw.application\_admin

## Procedure

1.  In the desktop application navigator, enter `sys_sg_button_instance.list` and press **Enter**.

2.  Set the filter condition on the Function Instances form to **\[Application\]\[is\] \[Industrial Connected Workforce\]**.

3.  Select and hold \(or right-click\) the **Function** field and select **Group**.

4.  Set the **Active** field to false for the buttons that you want to disable in the Industrial Connected Workforce Mobile Experience mobile interface.


**Parent Topic:**[Configure the Now Mobile Agent application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/industrial-connected-workforce/industrial-connected-workforce-mobile-experience/configure-now-mobile-agent-application-icw-mobile.md)

