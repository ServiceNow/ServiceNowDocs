---
title: Multi-component models and assets in Enterprise Asset Management
description: Multi-component models and multi-components assets help you track the maintenance of your enterprise assets.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/it-asset-management/enterprise-asset-management/complex-models.html
release: zurich
product: Enterprise Asset Management
classification: enterprise-asset-management
topic_type: concept
last_updated: "2025-07-31"
reading_time_minutes: 6
breadcrumb: [Explore, Enterprise Asset Management, IT Asset Management]
---

# Multi-component models and assets in Enterprise Asset Management

Multi-component models and multi-components assets help you track the maintenance of your enterprise assets.

## Multi-component model

An enterprise model that is associated with one or more model components is defined as a multi-component model. Each model component can be a consumable or enterprise model. The same model can be listed more than once as a model component.

You can add model components to a parent multi-component model only when it has a status of Build. In addition, each model component must have a status of In Production.

Every model component has three mutually-exclusive properties that define the relationships between the parent multi-component assets that are associated with the parent multi-component models and the child assets of each parent multi-component asset. You can configure these properties for each model component on the **Model Components** tab of the parent multi-component model record.

**Note:** For more information on the relationship between multi-component models and assets, refer to the [Multi-component asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/enterprise-asset-management/complex-models.md) section of this topic.

<table id="table_bv3_2xz_hjcf"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Required

</td><td>

Indicates if the child assets that are associated with the given model component are required for the parent multi-component asset to function.-   If you set this property to **true**, the child assets are required and can't be removed. The parent multi-component asset can move to the In Use state only after you add all required child assets to it.
-   If you set this property to **false**, the child assets are optional and can be removed.

</td></tr><tr><td>

Hot swappable

</td><td>

Indicates if the child assets that are associated with the given model component can be swapped while the parent multi-component asset is operational.-   If you set this property to **true**, the child assets can be swapped when the state of the parent multi-component asset is set to In Use.
-   If you set this property to **false**, the child asset can be swapped only when the state of the parent multi-component asset isn't set to In Use.

</td></tr><tr><td>

Repairable

</td><td>

Indicates if the child assets that are associated with the given model component can be repaired when they fail.-   If you set this property to **true**, the child assets can be repaired and reused.
-   If you set this property to **false**, the child assets can't be repaired.

</td></tr></tbody>
</table>The Enterprise Asset Management application supports two types of multi-component models: pre-assembled and user-assembled. You can convert a pre-assembled or user-assembled model to a simple model by removing all of its associated model components while it is in the Build state. For more information about pre-assembled and user-assembled models, see .

## Multi-component asset

Multi-component assets are created from a multi-component model.

If a consumable model component is listed more than once in a multi-component model, they are merged into a single record regardless of whether the **Required**, **Hot Swappable**, or **Repairable** fields are the same or not.

There are two kinds of assets: consumable assets and serialized assets.

For enterprise model components, serialized child assets are created that are based on the model component. For example, Child Asset B is the child asset created for Model Component B.

The model component relationship defined with the multi-component model is extended and visible in the child asset records. Swapping of child assets can only be performed with the same model component. A child asset can't be swapped with a different model component.

\[Omitted image "eammodel-asset.png"\] Alt text: Multi-component model and multi-component asset

## Pre-assembled and user-assembled assets

Assets associated with pre-assembled and user-assembled multi-component models are referred to as pre-assembled and user-assembled multi-components assets, respectively.

-   Pre-assembled asset: when the parent asset is created, the child assets are automatically created. Child assets are created in the same stockroom where the parent asset is created. The child assets inherit the parent asset's properties such as stockroom, state, sub status. No asset tag or serial tag is attached to the child asset when it's created. You can add additional child assets, add-ons, even if it's not defined in the model component. When an add-on asset is added, the **Asset type** field displays the value **Pre-assembled with add-on**.
-   User-assembled asset: assemble assets using assets present in the parent asset stockroom.
    -   Assemble the assets yourself by using the **Assemble** button in the asset record. For details, see [Select assets for user-assembled asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/enterprise-asset-management/assemble-assets-eam.md).
    -   Automatically assemble assets via the **Auto-assemble** button to trigger a process to automatically select assets from a stockroom and associate the assets to a parent asset. If the required quantity of assets isn’t available in the stockroom, an error appears and you can't automatically assemble assets. Use the **Assemble** button to assemble the assets on your own.
    -   Release all child and add-on assets from the parent asset. For details on releasing assets, see [Release assets from the parent asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/enterprise-asset-management/release-assets-eam.md).

You can swap child assets for any multi-component asset that is in one of the following states:

-   In-Use
-   In-Maintenance
-   In Stock Defective
-   In Stock Pending Repair

**Note:** For more details on swapping assets, see [Swap assets for parent multi-component asset](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/it-asset-management/enterprise-asset-management/swap-assets-eam.md).

## Multiple model components for an enterprise model

You can add multiple model components to an enterprise model at one go by specifying the quantity. The **Quantity** field in the Add model components dialog lets you create multiple serialized components and consumable components for a single enterprise model.

-   For serialized components: each row in the Add model components dialog box is split into multiple model components based on the quantity. For example, if the Quantity field has a value of 10 for a row, then 10 model component records are created.
-   For consumable components: one model component is created per row. For example, if the quantity field has a value of 10 for a row, then only one model component record is created with the quantity as 10.

For consumable child models, one child asset is created per component, with a quantity equal to the quantity of the component. For serialized child models, assets are created per component.

When you create assets, the consumable assets do not merge. Consumable assets are individual assets with a quantity. For example, model component A record has a quantity value of two and the model component B record has a quantity value of three. So two assets are created. One asset record with quantity two and the other asset record one with quantity three.

The add on assets of consumables are however merged as they are not linked to a model component. For example, model A has two components of consumable model C. When you create a complex asset from that model, two child assets get created of that same model C.

## Component number usage for consumable components

Since consumables don't have an asset tag or serial numbers, the **Component number** field in the model component form helps you to identify and keep track of child consumables. While creating a consumable component record, ensure to enter a value in the **Component number** field.

For consumable components, the component number gets propagated to the display name of the child asset as a prefix.

## Component number usage for serialized components

For serialized components, it's optional to enter a component number. You can specify a component number if the value you enter in the **Quantity** field is 1. If you enter a value of more than one in the **Quantity** field, then the **Component number** field is disabled. However, the component numbers are automatically generated by the system. You can go to the model component form and change the component number if you want.

For serialized components, if an asset tag isn't mentioned, then the component number is propagated as the asset tag. If you later decide to add an asset tag, the component number gets overridden by the asset tag.

