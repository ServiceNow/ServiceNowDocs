---
title: Enable Config Converse
description: Turn on Config Converse for your instance and for a layout so that users can create configurations by using natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-enable-config-converse.html
release: brazil
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Enable Config Converse

Turn on Config Converse for your instance and for a layout so that users can create configurations by using natural language.

## Before you begin

AI features must be enabled for ServiceNow CPQ. If they are not enabled, request them as described in the first step.

A blueprint layout must exist for the layout that you want to enable Config Converse on.

Role required: admin

## About this task

Config Converse uses artificial intelligence to make creating new configurations easier and faster. You enable it for the instance first, and then for each layout that users configure with it.

## Procedure

1.  Submit a support request to enable AI features for ServiceNow CPQ.

    To submit a support request, use the [ServiceNow Support portal](https://support.servicenow.com). For more information, see [Create a case on Now Support for CPQ Customers](https://support.servicenow.com/kb?sys_kb_id=d67d3e71475d7a90f64de825126d4326&id=kb_article_view).

    You receive a message confirming that the features are enabled. When they are, continue with the next step.

2.  In ServiceNow CPQ Admin, select **Utilities**.

3.  On the Utilities page, open the settings.

4.  Set **Enable Smart Predict**.

5.  Set **Enable Config Converse**.

6.  In ServiceNow CPQ Admin, open a blueprint.

7.  Open a layout for editing, and then click the gear icon to access the layout properties.

8.  In the Layout Properties window, scroll down to the **Config Converse** section, and then set **Enable Config Converse**.

9.  If you want a default landing page for Config Converse in this layout, click **Use Landing Layout**.

    When the landing page is enabled, users see a window where they can enter a configuration request in natural language. Depending on the landing page settings, they may also see other options, such as a menu of configuration scenarios. Users can select **Skip** to go to the regular configuration page.




## Result

Config Converse is enabled for the instance and for the layout, and users can create configurations with it.

**Related topics**  


[Config Converse](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-config-converse.md)

[Create a configuration with Config Converse](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/cpq-create-a-configuration-with-config-converse.md)

