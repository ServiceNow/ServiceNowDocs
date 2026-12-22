---
title: Create a product offering using the product offering AI agent
description: Create a product offering and complete it with fields, characteristics, a category, images, and relationships by asking the product offering AI agent in natural language.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/create-offering-product-catalog-agent.html
release: brazil
topic_type: task
last_updated: "2026-12-09"
reading_time_minutes: 7
keywords: [create, product offering, product offering agent]
breadcrumb: [Creating product offerings, Configuring product offerings and catalogs, Product Catalog Management, Lead-to-cash foundation apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Create a product offering using the product offering AI agent

Create a product offering and complete it with fields, characteristics, a category, images, and relationships by asking the product offering AI agent in natural language.

## Before you begin

Role required: sn\_prd\_pm.product\_catalog\_manager or sn\_prd\_pm.product\_catalog\_admin, and now\_assist\_panel\_user

## About this task

Type each request in the message box of the ServiceNow Otto panel, and select the send icon. You can describe the task, or name the agent, for example `Use the product offering agent to create a product offering`.

## Procedure

1.  In the workspace header, select the ServiceNow Otto icon.

    To complete an existing offering, open it first. The panel shows the offering number above the message box, so you can refer to it as this offering.

2.  Start a new conversation by selecting the new conversation icon.

3.  Ask the agent to create a product offering, and give it the name, display name, description, and start date.

    |Detail|Limit|
    |------|-----|
    |Name|Required, up to 80 characters|
    |Display name|Required, up to 120 characters|
    |Description|Required, up to 4000 characters|
    |Start date|Required, in YYYY-MM-DD format|
    |Configurable|Optional|

    If you leave out a required detail, the agent asks for the missing details.

    The agent creates the offering in Draft status. The reply names the offering by its number and display name, for example `PRDOF00001 - Laptop bundle`, and the number opens the offering record. If you repeat the details after the offering is created, the agent doesn't create it again.

4.  Ask the agent to set other fields on the offering, such as the family, catalog, owner, product specification, pricing method, or end date.

    The agent can change the name, display name, description, code, family, catalog, owner, product specification, product model, distribution channels, sub-type, sellable, configurable, allow multiple configurations, transient, pricing method, periodicity, charges, ramps, contract, end date, and offering type. It removes a field value only when you ask.

    On a Draft offering, you can also set the code and the offering type. You can set the code only on the first version before the offering is synced to the CPQ Configurator, and it must be unique for the version. An offering can't change from Product to Entitlement while any of its child offerings isn't an Entitlement.

    The offering must be Draft or Published. On a Published offering, the agent can change only the name, display name, description, sellable, allow multiple configurations, and the transient flags. You can only turn on allow multiple configurations and transient flags. You can't change the offering type of a Published offering. A change to a Published offering is a minor update that doesn't create a new version. If the offering is configurable, the agent reminds you to sync it.

    If a change fails validation 3 times, the agent stops trying and ends the request with a message.

    The agent applies the product offering form rules and asks you to approve the changes before it saves. Its reply lists any changes the rules added. The agent refuses the change while the offering is syncing to the configurator, or when its product specification is Retired or Archived.

5.  Review the proposed change, and select **Yes** to approve it.

    If you change the product specification, product model, create contract, or transient, the agent warns you before you approve that characteristics or relationships might be removed, as on the form. For an offering type change, the approval request includes this warning when the offering has characteristics or relationships.

    The approval request names the offering by its number and display name. If you select **No**, the agent drops the change.

    The agent saves the change and confirms it, for example `PRDOF00001 - Laptop bundle is updated: end date is set to 2027-12-31.`

6.  Ask the agent to add an existing characteristic to the offering.

    If you don't name the characteristic or its options, or a name doesn't match, the agent shows a list to choose from. To add options to a characteristic that's already on the offering, ask the agent to add them. If the offering has a product specification, tell the agent which specification the characteristic belongs to. Separate options with semicolons, up to 20 options. A value for a text, number, or date characteristic is optional and can be up to 40 characters. Only one option can be the default.

    For the field descriptions, see [Add characteristic and characteristic options to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/add-characteristics-to-product-offering.md).

    The offering must be Draft or Published. A Published offering of type simple or simple with model can't take new characteristics. The agent can't create a characteristic, change its definition, or remove one.

    The agent saves the characteristic without asking for approval.

7.  Ask the agent to assign the offering to a category.

    If you don't name a category, or the name doesn't match, the agent lists the Draft or Published categories with no subcategories that the offering isn't in yet.

    The category must be Draft or Published and have no subcategories. Retired or Archived offerings can't take a category. The agent can't remove a category.

8.  Ask the agent to add a unit of measure to the offering.

    The agent lists the units of measure the offering doesn't have yet, so you can pick one. The first unit you add becomes the default. You can also ask the agent to make an active unit the default, or to activate or deactivate a unit. For the field descriptions, see [Add a unit of measure to a product offering](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-unit-of-measure.md).

9.  Select the plus icon \[Omitted image "plus-outline-24.svg"\] Alt text:, and attach the image file.

    The image must be a PNG, JPEG, GIF, or WebP file up to 5 MB.

    Attach the image in the same message as your request to add it to the offering.

10. Ask the agent to add the image to the offering's product visuals.

    You can give the image a name of up to 100 characters. If you don't, the agent uses the file name. The first image you add becomes the primary image. You can also ask the agent to set the primary image, or to activate or deactivate an image. The agent can't remove an image. For the form, see [Add product visuals](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-add-visuals.md).

11. Ask the agent to add a relationship to another offering, or to a relationship group.

    A unit of measure is required to add a relationship. If you don't give one, or it doesn't match, the agent shows a list of units to choose from. On a Published offering, a new relationship group takes only a name, description, and order. Set its minimum and maximum options on the offering form. For the field descriptions, see [Create product offering relationships](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/som-product-config-offering-relationships.md).

    When you add a new relationship to a published product offering, the agent asks for a future effective date.

    The source offering must be Draft or Published, and the related offering must be Draft, In Test, Staged, or Published. An offering with a product model can't take relationships through the agent. An Entitlement offering can't have a Product offering as its related offering. The agent can't remove a relationship.


## Result

The product offering is created in the Draft state.

## What to do next

To publish the offering, see [Manage product offerings using the product offering AI agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/publish-offering-product-catalog-agent.md).

**Parent Topic:**[Creating product offerings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/creating-product-offerings.md)

**Related topics**  


[Create and deploy configuration rules conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-rule-product-catalog-agent.md)

[Create and deploy configuration fields conversationally](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/create-config-field-product-catalog-agent.md)

