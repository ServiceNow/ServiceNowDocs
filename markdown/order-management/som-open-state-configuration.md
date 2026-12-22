---
title: Use extension points for open state management
description: Control the options displayed in the product configurator by using extension points in Open state management.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/som-open-state-configuration.html
release: brazil
topic_type: concept
last_updated: "2026-12-13"
reading_time_minutes: 1
breadcrumb: [Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Use extension points for open state management

Control the options displayed in the product configurator by using extension points in Open state management.

You can use extension points to call custom scripts for managing the product configurator.

As an admin, access the available open state management extension points, by navigating to **All** &gt; **Scripted Extension Points** and in the Extension Points list, select the appropriate extension point to view it.

|Extension points|Description|
|----------------|-----------|
|ConfigInstanceAPIImpl|Fetches open state execution for config instances during change and on load commands.|
|OpenStateValidation|Returns open state execution on config instances during change and on load.|
|SetOpenStateResponse|Updates the open state config instance to a config instance.|
|OpenStateModelExtension|Runs custom open state logic in the product configurator. The sn\_prd\_pm.OpenStateModelExtension extension point belongs to the Product Catalog Management Core application and has the canProcess\(configInstance, additionalParams\) and process\(event, configInstance, modifiedNodes, additionalParams\) methods. The **modifiedNodes** parameter contains the nodes that the user changed.|

The product configurator runs every active implementation of the OpenStateModelExtension extension point, in order. An implementation runs when its canProcess\(\) method returns true. An implementation without a canProcess\(\) method always runs, including when the rules engine implementation also runs.

The Configuration Rules Engine uses the same extension point. When Product Conditions Core is installed, it adds an active rules engine implementation of this extension point, OOBRulesEngineImplementation, with an order of 100. Its canProcess\(\) method returns true when the configuration has a product offering. Configuration rules don't run when a user changes a complex characteristic.

**Note:** All implementations modify the same configuration. For each node, changes from the later implementation take precedence. If a later implementation returns an empty response, it overwrites the rules engine response, resulting in the loss of rule changes, errors, and the rule session.

To run your implementation only for the product offerings that you choose, add a canProcess\(\) method that returns true only for those offerings. Don't edit OOBRulesEngineImplementation, because it's read-only and your edits aren't upgrade-safe. If you deactivate its extension instance, configuration rules turn off for all product offerings.

Configuration rules apply in the product configurator only from rulesets whose **Scope** field is set to Configurator and whose **Entity** field is set to Product Offering.

