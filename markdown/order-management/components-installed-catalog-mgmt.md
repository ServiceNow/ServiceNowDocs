---
title: Components installed with Product Catalog Management
description: Several types of components are installed with activation of the Product Catalog Management plugin, including tables and user roles.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/components-installed-catalog-mgmt.html
release: brazil
topic_type: reference
last_updated: "2026-11-23"
reading_time_minutes: 5
breadcrumb: [Product Catalog Management reference, Lead-to-cash foundation, Reference, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Components installed with Product Catalog Management

Several types of components are installed with activation of the Product Catalog Management plugin, including tables and user roles.

## Roles installed

<table id="table_roles_pcm"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Characteristics viewer

 \[sn\_prd\_pm.characteristics\_viewer\]

</td><td>

Reads characteristics and characteristic values.

</td><td>

None

</td></tr><tr><td>

Characteristics writer

 \[sn\_prd\_pm.characteristics\_writer\]

</td><td>

Granular role for creating characteristics and characteristic values.

</td><td>

sn\_prd\_pm.characteristics\_viewer

</td></tr><tr><td>

External product viewer

 \[sn\_prd\_pm.external\_product\_viewer\]

</td><td>

Reads Product Specification Name and Product Offering Name at the field level.

</td><td>

sn\_prd\_pm.characteristics\_viewer

</td></tr><tr><td>

Product catalog admin

 \[sn\_prd\_pm.product\_catalog\_admin\]

</td><td>

Creates, reads, and updates products, resources, services, product, service, and resource categories, characteristics, and characteristic options.

 Exports and imports catalog entities and set up any catalog-related system properties.

</td><td>

-   sn\_prd\_pm.characteristics\_writer
-   sn\_prd\_pm.product\_catalog\_manager
-   import\_admin
-   sn\_gd\_core.decision\_tree\_author
-   sn\_gd\_guidance.guidance\_manager
-   decision\_table\_admin
-   cmdb\_read
-   sn\_export\_entities.export\_user
-   ais\_admin
-   category\_manager

</td></tr><tr><td>

Product catalog manager

 \[sn\_prd\_pm.product\_catalog\_manager\]

</td><td>

Creates, reads, and updates product specifications, resource specifications, and service specifications.

</td><td>

-   sn\_tmt\_core.inbound\_queue\_read
-   decision\_table\_admin
-   sn\_prd\_pm.product\_catalog\_viewer
-   model\_manager
-   sn\_configrule\_mgt.rule\_writer
-   sn\_customerservice.customer\_data\_viewer
-   sn\_csm\_ctxrul\_mgt.rule\_matrix\_writer

</td></tr><tr><td>

Product catalog viewer

 \[sn\_prd\_pm.product\_catalog\_viewer\]

</td><td>

Views products, resources, services, product, service, and resource categories, characteristics, and characteristic options.

</td><td>

-   canvas\_user
-   decision\_table\_reader
-   sn\_prd\_pm.product\_model\_characteristic\_viewer
-   sn\_prd\_pm.characteristics\_viewer

</td></tr><tr><td>

Product model characteristic granular viewer

 \[sn\_prd\_pm.product\_model\_characteristic\_granular\_viewer\]

</td><td>

Views records in the Product Model Characteristics table where the product model's Customer Visible field is true.

</td><td>

None

</td></tr><tr><td>

Product model characteristic viewer

 \[sn\_prd\_pm.product\_model\_characteristic\_viewer\]

</td><td>

Granular role for viewing records in the Product Model Characteristics table.

</td><td>

None

</td></tr></tbody>
</table>## Catalog access by persona

Persona roles get catalog access through roles that other applications grant, not through roles that Product Catalog Management installs. The following table lists the catalog role that each persona role contains.

<table id="table_persona_access_pcm"><thead><tr><th>

Persona \[role\]

</th><th>

Catalog role

</th></tr></thead><tbody><tr><td>

Customer contact

 \[sn\_customerservice.customer\]

</td><td>

None

</td></tr><tr><td>

Consumer

 \[sn\_customerservice.consumer\]

</td><td>

None

</td></tr><tr><td>

Partner

 \[sn\_customerservice.partner\]

</td><td>

None

</td></tr><tr><td>

Customer service agent

 \[sn\_customerservice\_agent\]

</td><td>

sn\_prd\_pm.product\_catalog\_viewer

</td></tr><tr><td>

Consumer agent

 \[sn\_customerservice.consumer\_agent\]

</td><td>

sn\_prd\_pm.product\_catalog\_viewer

</td></tr><tr><td>

Sales agent

 \[sn\_sales\_common.sales\_agent\]

</td><td>

sn\_prd\_pm.product\_catalog\_viewer

 Inherited through the sn\_opty\_mgmt\_core.opportunity\_writer and sales\_agreement\_writer roles.

</td></tr><tr><td>

Sales restricted agent

 \[sn\_sales\_common.sales\_restricted\_agent\]

</td><td>

sn\_prd\_pm.product\_catalog\_viewer

</td></tr><tr><td>

Partner B2B deal registration initiator

 \[sn\_prm\_dr.partner\_b2b\_deal\_reg\_initiator\]

</td><td>

sn\_prd\_pm.product\_catalog\_viewer

</td></tr><tr><td>

Partner B2C deal registration initiator

 \[sn\_prm\_dr.partner\_b2c\_deal\_reg\_initiator\]

</td><td>

sn\_prd\_pm.product\_catalog\_viewer

</td></tr></tbody>
</table>No persona role contains the External product viewer \[sn\_prd\_pm.external\_product\_viewer\] role. The Product model characteristic granular viewer \[sn\_prd\_pm.product\_model\_characteristic\_granular\_viewer\] role is contained by the sn\_install\_base.customer\_install\_base\_viewer role.

## Scheduled jobs installed

The following table lists the jobs that can be scheduled or run on demand.

<table id="table_scheduled_jobs_pcm"><thead><tr><th>

Scheduled job

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Scheduled job to publish stopwords dictionary, search profiles and index tables

</td><td>

Publishes the stopwords dictionary, search profiles, and index tables that catalog search uses.

</td></tr><tr><td>

Migrate prod chars values to char options

</td><td>

Migrates product characteristic values to characteristic options.

</td></tr><tr><td>

Channel availability sweep for product offerings

</td><td>

Recomputes which sales channels a published product offering is available on, based on its channel-specific release dates. Runs nightly and can also be run on demand.

</td></tr><tr><td>

Scheduled job with an upgrade script to set 'allow\_multiple\_configurations' to true on an Offering

</td><td>

Upgrade script that sets the allow\_multiple\_configurations field to true on product offerings.

</td></tr><tr><td>

Set Customer Visible on Service Models

</td><td>

Sets the Customer Visible field on service models.

</td></tr><tr><td>

Schedule job to populate code field on master entities

</td><td>

Populates the Code field on catalog master entity records.

</td></tr><tr><td>

Schedule job to modify code field on characteristic records that contain special characters

</td><td>

Modifies the Code field on characteristic records whose code contains special characters.

</td></tr><tr><td>

Scheduled job to populate product\_offering\_categories glide list for product offerings

</td><td>

Populates the product\_offering\_categories list field on product offerings.

</td></tr><tr><td>

Schedule Job with upgrade script to populate code

</td><td>

Upgrade script that populates the Code field on catalog records.

</td></tr><tr><td>

Schedule job to populate name field on product offering characteristics

</td><td>

Populates the Name field on product offering characteristic records.

</td></tr><tr><td>

Populate offer\_type\_variant and default\_uom for product offerings

</td><td>

Populates the offer\_type\_variant and default\_uom fields on product offerings.

</td></tr></tbody>
</table>## Tables installed

<table id="table_tables_pcm"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Catalog To Category Relationship

 \[sn\_prd\_pm\_catalog\_category\_relationship\]

</td><td>

Stores relationships between catalogs and categories.

</td></tr><tr><td>

Category To Category Relationship

 \[sn\_prd\_pm\_category\_category\_relationship\]

</td><td>

Stores relationships between categories.

</td></tr><tr><td>

Characteristic

 \[sn\_prd\_pm\_characteristic\]

</td><td>

Stores characteristics, including the input type, minimum and maximum cardinality, and default value.

</td></tr><tr><td>

Characteristic Option

 \[sn\_prd\_pm\_characteristic\_option\]

</td><td>

Stores the options available for a characteristic.

</td></tr><tr><td>

Quantity Mapping

 \[sn\_prd\_pm\_characteristic\_option\_quantity\_mapping\]

</td><td>

Stores quantity mapping records for characteristic options.

</td></tr><tr><td>

Characteristic Relationship

 \[sn\_prd\_pm\_characteristic\_relationship\]

</td><td>

Stores relationships between characteristics.

</td></tr><tr><td>

Characteristic Group

 \[sn\_prd\_pm\_configuration\]

</td><td>

Stores characteristic groups, which are ordered lists of characteristics.

</td></tr><tr><td>

Distribution Channel

 \[sn\_prd\_pm\_distribution\_channel\]

</td><td>

Stores distribution channel records.

</td></tr><tr><td>

Needs Template

 \[sn\_prd\_pm\_needs\_template\]

</td><td>

Stores needs template records.

</td></tr><tr><td>

Needs Template Relationship

 \[sn\_prd\_pm\_needs\_template\_relationship\]

</td><td>

Stores relationship records for needs templates.

</td></tr><tr><td>

Product Price

 \[sn\_prd\_pm\_pricing\]

</td><td>

Stores monthly recurring charges \(MRC\) and non-recurring charges \(NRC\) for product offerings and product models.

</td></tr><tr><td>

Product Characteristics

 \[sn\_prd\_pm\_product\_characteristics\]

</td><td>

Stores characteristics associated with a product.

</td></tr><tr><td>

Product Model Characteristic

 \[sn\_prd\_pm\_product\_model\_characteristic\]

</td><td>

Stores characteristics associated with a product model.

</td></tr><tr><td>

Product Offering

 \[sn\_prd\_pm\_product\_offering\]

</td><td>

Stores product offerings, including the offering type, pricing method, life cycle status, linked product specification, and version history.

</td></tr><tr><td>

Product Offering Catalog

 \[sn\_prd\_pm\_product\_offering\_catalog\]

</td><td>

Stores product offering catalogs and the cached category hierarchy of each catalog.

</td></tr><tr><td>

Product Offering Category

 \[sn\_prd\_pm\_product\_offering\_category\]

</td><td>

Stores product offering categories. Leaf categories contain product offerings directly.

</td></tr><tr><td>

Product Offering Category Relationship

 \[sn\_prd\_pm\_product\_offering\_category\_relationship\]

</td><td>

Stores relationships between product offering categories.

</td></tr><tr><td>

Product Offering Channel Override

 \[sn\_prd\_pm\_product\_offering\_channel\_override\]

</td><td>

Stores the channel-specific release date for a published product offering. One row overrides one channel.

</td></tr><tr><td>

Product Offering Characteristic

 \[sn\_prd\_pm\_product\_offering\_characteristic\]

</td><td>

Stores the characteristics associated with a product offering, including whether customer input is required.

</td></tr><tr><td>

Product Offering Family

 \[sn\_prd\_pm\_product\_offering\_family\]

</td><td>

Stores product offering families.

</td></tr><tr><td>

Needs Based Offering Recommendation

 \[sn\_prd\_pm\_product\_offering\_recommendation\]

</td><td>

Stores recommendation records for product offerings based on customer needs.

</td></tr><tr><td>

Product Offering Relationship

 \[sn\_prd\_pm\_product\_offering\_relationship\]

</td><td>

Stores relationships between product offerings, including the minimum, maximum, and default quantities.

</td></tr><tr><td>

Product Offering Relationship Characteristic

 \[sn\_prd\_pm\_product\_offering\_relationship\_characteristic\]

</td><td>

Stores the characteristic values set on a child product offering in a bundle.

</td></tr><tr><td>

Product Offering Relationship Group

 \[sn\_prd\_pm\_product\_offering\_relationship\_group\]

</td><td>

Stores groups of product offering relationships, including the minimum and maximum number of options a user can select from each group.

</td></tr><tr><td>

Product Offering Unit of Measure

 \[sn\_prd\_pm\_product\_offering\_uom\]

</td><td>

Stores the units of measure available for a product offering, including the default unit of measure.

</td></tr><tr><td>

Product Specification

 \[sn\_prd\_pm\_product\_specification\]

</td><td>

Stores product specification records.

 The Product Specification \[sn\_prd\_pm\_product\_specification\] table extends the Specification \[sn\_prd\_pm\_specification\] table.

</td></tr><tr><td>

Resource Specification

 \[sn\_prd\_pm\_resource\_specification\]

</td><td>

Stores resource specification records.

 The Resource Specification \[sn\_prd\_pm\_resource\_specification\] table extends the Specification \[sn\_prd\_pm\_specification\] table.

</td></tr><tr><td>

Service Specification

 \[sn\_prd\_pm\_service\_specification\]

</td><td>

Stores service specification records.

 The Service Specification \[sn\_prd\_pm\_service\_specification\] table extends the Specification \[sn\_prd\_pm\_specification\] table.

</td></tr><tr><td>

Specification

 \[sn\_prd\_pm\_specification\]

</td><td>

Base table for specifications. Stores the specification code, life cycle status \(Draft, Published, Archived, or Retired\), version history, and characteristic group.

</td></tr><tr><td>

Specification Category

 \[sn\_prd\_pm\_specification\_category\]

</td><td>

Stores specification categories and links each one to a CMDB model category.

</td></tr><tr><td>

Specification Product Instance Mapping

 \[sn\_prd\_pm\_specification\_char\_product\_instance\_mapping\]

</td><td>

Stores mapping records between specification characteristics and product instances.

</td></tr><tr><td>

Specification Characteristic

 \[sn\_prd\_pm\_specification\_characteristic\]

</td><td>

Stores the characteristics associated with a specification, including whether each one is mandatory and its default value.

</td></tr><tr><td>

Specification Relationship

 \[sn\_prd\_pm\_specification\_relationship\]

</td><td>

Stores relationships between specifications, such as composed of or bundles, including quantities and an associated configuration rule.

</td></tr><tr><td>

Template

 \[sn\_prd\_pm\_template\]

</td><td>

Stores template records.

</td></tr><tr><td>

Template Characteristic

 \[sn\_prd\_pm\_template\_characteristic\]

</td><td>

Stores characteristic records for templates.

</td></tr><tr><td>

Template Characteristic Option

 \[sn\_prd\_pm\_template\_characteristic\_option\]

</td><td>

Stores characteristic option records for templates.

</td></tr><tr><td>

Unit of Measure

 \[sn\_prd\_pm\_uom\]

</td><td>

Stores units of measure. Each unit of measure belongs to a unit of measure class.

</td></tr><tr><td>

Unit of Measure Class

 \[sn\_prd\_pm\_uom\_class\]

</td><td>

Stores unit of measure class records.

</td></tr><tr><td>

Product Visuals

 \[sn\_prd\_pm\_visuals\]

</td><td>

Stores images and thumbnails for product offerings, including the primary visual.

</td></tr><tr><td>

Product Offering Translation

 \[sn\_prd\_pm\_product\_offering\_translation\]

</td><td>

Stores the locale-specific product offering Configuration JSONs.

</td></tr><tr><td>

Product Offering Catalog Translation

 \[sn\_prd\_pm\_product\_offering\_catalog\_translation\]

</td><td>

Stores locale-specific product catalog hierarchy Configuration JSONs.

</td></tr></tbody>
</table>**Parent Topic:**[Product Catalog Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/product-catalog-management-reference.md)

