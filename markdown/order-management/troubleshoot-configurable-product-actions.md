---
title: Troubleshoot configurable product actions
description: Understand common errors that can occur with configurable product actions and how to resolve them.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/troubleshoot-configurable-product-actions.html
release: brazil
topic_type: reference
last_updated: "2026-11-27"
reading_time_minutes: 2
keywords: [troubleshoot, configurable product action error, blueprint error, admin]
breadcrumb: [Setting up Solution configuration, ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Troubleshoot configurable product actions

Understand common errors that can occur with configurable product actions and how to resolve them.

## Common errors with configurable product actions

Errors related to configurable product actions typically occur when configuration or deployment is incomplete. The following table lists the most common errors, their causes, and resolution steps.

|Error|Cause|Resolution|
|:----|:----|:---------|
|Configurable product is not found|The Product ID specified in the configurable product action does not exist in your product catalog.|Verify that the Product ID is correct and that the product exists in your catalog. Check for typos or incorrect product identifiers.|
|Configurable product does not have a blueprint associated with it|The configurable product exists but no blueprint has been assigned to it.|In the product configuration, assign the appropriate blueprint to the configurable product, then save and redeploy.|
|Configurable product does not have a deployed blueprint|The blueprint associated with the configurable product exists but has not been deployed.|Deploy the blueprint associated with the configurable product. Solution configurations cannot be created with undeployed blueprints.|
|Blueprint does not exist|The Blueprint field in the configurable product action references a blueprint that does not exist.|Verify that the blueprint name or ID is correct. Create the blueprint if it does not exist, or update the configurable product action to reference an existing blueprint.|
|Blueprint is not deployed|The blueprint specified in the configurable product action exists but has not been deployed.|Deploy the child blueprint. All blueprints referenced in a solution configuration must be deployed before the action can execute.|
|Blueprint has changed|The blueprint was modified after the configurable product action was configured. This may cause unexpected behavior in existing solutions.|Review the blueprint changes to ensure they do not break the solution configuration. If needed, redeploy the blueprint or update the configurable product action to work with the new blueprint structure.|

## Verification tips

-   Verify enablement: Confirm that solution configuration is enabled in your environment. See [Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md).
-   Check Product ID format: Ensure the Product ID in the configurable product action matches the exact format in your product catalog.
-   Confirm blueprint deployment: Both the parent blueprint and child blueprint must be deployed before the configurable product action will execute.
-   Review field mappings: If field mappings are defined, ensure that source and target fields exist on the respective blueprints and have matching types.
-   Test in sandbox: Create a test blueprint and configurable product action in a sandbox environment before deploying to production.

**Related information**  


[Enable solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/enable-solution-configuration.md)

[Create a configurable product action](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-configurable-product-action.md)

[Define field mappings for a solution configuration](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/define-field-mappings-sol-config.md)

