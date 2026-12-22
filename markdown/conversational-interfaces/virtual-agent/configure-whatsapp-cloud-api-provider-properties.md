---
title: Configure WhatsApp Cloud API provider properties
description: You can customize the behavior of the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application by configuring its provider properties.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/configure-whatsapp-cloud-api-provider-properties.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Configure, Conversational Integration with WhatsApp \(WhatsApp Cloud API\), Integrate VA with messaging apps, Integrate VA with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Configure WhatsApp Cloud API provider properties

You can customize the behavior of the Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application by configuring its provider properties.

## Before you begin

Role required: admin

## Procedure

1.  In the filter navigator, enter `sys_cs_provider.list`.

2.  In the Connections list, select **VA WhatsApp Adapter Provider**.

3.  Select the **Provider Properties** tab.

4.  In the Custom Adapter Properties list, select the property that you want to update.

    **Note:** If a message appears about the application scope, select here to be able to edit the record.

5.  Update the **Value** field and select **Update**.

    For example, to show the original tracked links in synthesized response citations instead of shortened links, set **shorten\_citation\_links** to `false`.


## Result

The provider property is updated with the new value.

**Parent Topic:**[Configure Conversational Integration with WhatsApp \(WhatsApp Cloud API\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/messg-direct-whatsapp-configure.md)

**Related topics**  


[WhatsApp Cloud API provider properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/whatsapp-cloud-api-provider-properties.md)

