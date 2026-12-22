---
title: Configure a Work scheduler card heading component
description: Customize the Work scheduler heading component to display the title based on your needs.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/work-sched-card-based-header-wfo-cs.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Create a Work scheduler card using the Next Experience UI Builder, Setting up Work scheduler, Optimize workforce operations, Extend capabilities, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Configure a Work scheduler card heading component

Customize the Work scheduler heading component to display the title based on your needs.

## Before you begin

**Important:**

Starting with the Brazil release, Work scheduler is no longer deployed, enhanced, or supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

Role required: admin, workspace\_admin, or ui\_builder\_admin​

## About this task

For more information about the Card Base Header, see the [Components](https://horizon.servicenow.com/workspace/components) section in the Horizon design system website.

## Procedure

1.  In the **Content** section, select **+Add component**.

2.  In the **Components** pop-up screen select **Card Base Header**.

    The selected container displays in the right pane.

3.  Configure the header component.

    1.  In the **Config** tab, hover over the **Dropdowns** section and select the Dynamic data binding icon \[Omitted image "dynamic-data-binding-icon.png"\] Alt text: Dynamic data binding icon.

    2.  From the **Dropdowns** menu, select **@state.cardProps.dropdowns**.

    3.  Hover over the **Heading** section and select the Dynamic data binding icon \[Omitted image "dynamic-data-binding-icon.png"\] Alt text: Dynamic data binding icon.

    4.  From the **Heading** menu, select **@state.cardProps.heading**.

    5.  Hover over the **Tagline** section and select the Dynamic data binding icon \[Omitted image "dynamic-data-binding-icon.png"\] Alt text: Dynamic data binding icon.

4.  Add **Handle card action clicked** to the **Card header action clicked** event.

    1.  Select the **Events** tab.

    2.  In the **Card header action clicked** section, select **+Add a new event handler**.

    3.  From the **Tagline** menu, select **@state.cardProps.tagline**.

    4.  In the **Event handler preview** pop up screen, from the **Scripts** section, select **Handle card action clicked**.

    5.  Click **Add**.

5.  Click **Save**.

    Here's a demo on how to configure a Work scheduler card heading.


## What to do next

[Configure a display type component for a Work scheduler card](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/work-sched-stacked-component.md)

**Parent Topic:**[Create a Work scheduler card using the Next Experience UI Builder](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/create-workscheduler-card-wfo-cs.md)

