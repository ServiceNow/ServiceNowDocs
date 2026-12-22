---
title: WhatsApp Cloud API provider properties
description: Use provider properties to customize the behavior of the Conversational Integration with Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/whatsapp-cloud-api-provider-properties.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: concept
last_updated: "2026-12-08"
reading_time_minutes: 1
breadcrumb: [Configure, Conversational Integration with WhatsApp \(WhatsApp Cloud API\), Integrate VA with messaging apps, Integrate VA with other channels, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# WhatsApp Cloud API provider properties

Use provider properties to customize the behavior of the Conversational Integration with Conversational Integration with WhatsApp \(WhatsApp Cloud API\) application.

<table><thead><tr><th>

Property

</th><th>

Description

</th><th>

Default value

</th></tr></thead><tbody><tr><td>

**time\_format**

</td><td>

Controls the time format used in WhatsApp messages. Accepted values are `12` \(12-hour clock with a.m./p.m., for example 2:30 p.m.\) or `24` \(24-hour clock, for example 14:30\).

</td><td>

24

</td></tr><tr><td>

**date\_format**

</td><td>

Controls the date format used in WhatsApp messages. Supported formats: `MM/DD/YYYY`, `DD/MM/YYYY`, `YYYY-MM-DD`.

</td><td>

DD/MM/YYYY

</td></tr><tr><td>

**supports\_audio\_rich\_control**

</td><td>

Enables audio component rendering for audio file attachments. When this property is disabled, an audio attachment falls back to a link instead of an inline audio player.

</td><td>

True

</td></tr><tr><td>

**shorten\_citation\_links**

</td><td>

Controls the links that appear in the Sources block of a synthesized response. When set to `true`, citations show a shortened destination link instead of the tracked `va_link.do` link. Clicks on shortened links aren't recorded in Virtual Agent analytics, so link click metrics aren't available. To get link click metrics, set this property to `false` so that citations use the original tracked links.**Note:** This property is true by default, so after you upgrade, existing WhatsApp connections show shortened links and stop reporting link click metrics. If you customized your WhatsApp provider, set **shorten\_citation\_links** to `true` to show shortened links.

</td><td>

True

</td></tr></tbody>
</table>**Parent Topic:**[Configure Conversational Integration with WhatsApp \(WhatsApp Cloud API\)](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/messg-direct-whatsapp-configure.md)

**Related topics**  


[Configure WhatsApp Cloud API provider properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/configure-whatsapp-cloud-api-provider-properties.md)

