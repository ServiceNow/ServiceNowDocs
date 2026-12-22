---
title: Plugins installed with Customer Dispute Management
description: Review the plugins that Customer Dispute Management requires.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/cdm-plugins.html
release: brazil
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 1
breadcrumb: [Get started, Configure, Customer Dispute Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Plugins installed with Customer Dispute Management

Review the plugins that Customer Dispute Management requires.

## Required plugins

|Plugin ID|Description|
|---------|-----------|
|com.sn\_appss|Provides the application services that Service Test Management depends on.|
|com.sn\_tmt\_core|Provides the shared telecommunications, media, and technology framework.|

|Application|What CDM uses it for|
|-----------|--------------------|
|Case Playbook for Complaints \(com.sn\_csm\_complaint\_caseflow\)|Provides the complaint case that the dispute table extends, and the playbook engine that runs the four stages.|
|Telecommunications core \(com.sn\_tmt\_core\)|Provides the telecom data foundation shared across TMT applications.|
|Install Base \(com.snc.install\_base\)|Identifies the customer's installed products and services.|
|Product Catalog and Advanced Product Management \(com.sn\_prd\_pm, com.sn\_prd\_pm\_adv\)|Supplies the product offering categories recorded as impacted inventory.|
|Lead to Cash core \(com.snc.l2c\_core\)|Connects the dispute to the commercial record of the customer's products.|
|Configuration Rule, Attribute Propagation, and Property, and Compatibility Management \(com.sn\_configrule\_mgt, com.sn\_attr\_prp\_mgmt, com.sn\_compt\_mgmt\)|Resolve product configuration, attributes, and compatibility behind the affected inventory.|
|Context Rule Management \(com.sn\_csm\_ctxrul\_mgt\)|Drives the conditional behavior on the dispute forms.|
|Export Entities \(com.sn\_export\_entities\)|Supports exporting dispute data.|

