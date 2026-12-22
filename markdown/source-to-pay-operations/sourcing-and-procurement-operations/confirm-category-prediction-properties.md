---
title: Confirm category prediction system properties
description: Confirm the system property that sets the confidence score threshold for product and spend category prediction.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/source-to-pay-operations/sourcing-and-procurement-operations/confirm-category-prediction-properties.html
release: australia
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: task
last_updated: "2026-11-26"
reading_time_minutes: 1
keywords: [system properties, confidence score threshold, category prediction, fallback logic]
breadcrumb: [Activate the Spend categorization agent, Configure AI capabilities for SPO, ServiceNow Otto for SPO, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
---

# Confirm category prediction system properties

Confirm the system property that sets the confidence score threshold for product and spend category prediction.

## Before you begin

The Product category predictor and Spend category predictor skills are active.

Role required: sn\_shop.procurement\_administrator

## About this task

|Property|Description|
|--------|-----------|
|**sn\_spend\_gen\_ai.spend\_category\_confidence\_score\_threshold**|Sets the confidence score threshold for product category or spend category prediction. Accepts a number from 0 through 100. The default value is 80.|

## Procedure

1.  Navigate to **All** &gt; **System Properties** &gt; **All Properties**.

2.  Search for the **sn\_spend\_gen\_ai.spend\_category\_confidence\_score\_threshold** property.

3.  Confirm that the value is a number from 0 through 100.

    The default value is 80. A higher value applies predictions only when confidence is higher, which reduces the number of automatic updates.

4.  If you change a value, save the property.

    The agent uses the updated property the next time it predicts a category.


## Result

The confidence score threshold is confirmed, and the agent applies it when it predicts product and spend categories.

**Parent Topic:**[Activate the Spend categorization agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/source-to-pay-operations/sourcing-and-procurement-operations/activate-spend-categorization-agent.md)

