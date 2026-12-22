---
title: Properties installed with Web Embeddables
description: Configure the system properties that control how Web Embeddables behaves.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/customer-self-service-and-omnichannel-engagement/properties-installed-with-web-embeddables.html
release: brazil
product: Customer Self-service and Omnichannel Engagement
classification: customer-self-service-and-omnichannel-engagement
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Activate Web Embeddables, Configure Web Embeddables, Set up self-service, Configure, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Properties installed with Web Embeddables

Configure the system properties that control how Web Embeddables behaves.

Properties are added with the activation of the Web Embeddables plugin. All system properties are located in the System Properties \[sys\_properties\] table. To access table, navigate to **All** &gt; **System properties** or enter `sys_properties.list` in the navigation filter.

|Property|Description|Default|
|--------|-----------|-------|
|\[glide.uxf.lib.embeddables.enabled\]|Enables the rendering of web components and assets in an embeddables context. You must enable this sys property to allow Web Embeddables to function on third-party website. If you set it to false, Web Embeddables doesn’t function on third-party websites.|true|
|\[sn\_cb\_experiences.uib.enable.cb\]|Enables the component builder experience in UI Builder.|true|

