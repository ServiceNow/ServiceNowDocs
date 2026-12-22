---
title: ServiceNow CPQ telemetry data usage calculation
description: ServiceNow CPQ usage metrics track how users interact with ServiceNow CPQ Configurator and Sales Customer Relationship Management \(Sales CRM\) features.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/cpq-telemetry-metrics-calculation.html
release: brazil
topic_type: concept
last_updated: "2026-06-02"
reading_time_minutes: 2
breadcrumb: [ServiceNow CPQ Configurator, Configure, price, quote apps, Configure, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# ServiceNow CPQ telemetry data usage calculation

ServiceNow CPQ usage metrics track how users interact with ServiceNow CPQ Configurator and Sales Customer Relationship Management \(Sales CRM\) features.

## How usage is measured

Configurator usage is measured in two ways. Fulfiller users are licensed per person, and the configurations they create are covered by that license. Everyone else is charged per configuration. Every user is either counted as a Fulfiller or charged for the configurations they create.

Configurations are counted as follows:

-   Configurations are counted over a rolling 365-day period.
-   Only configurations on production instances are counted.
-   Every configuration a user starts is counted, whether it is completed or abandoned.

## How common situations are counted

The following scenarios describe what happens in each situation and why. The reasons are included because they explain how the counting rules apply.

## Users who sign in to the Configurator

A user who signs in to the Configurator and configures products is counted as a Fulfiller, and their configurations aren't charged separately. This applies when the user opens the Configurator from Salesforce and even if their ServiceNow role is Requester.

Why: A named person working in the Configurator is Fulfiller usage.

## Configurations made through an API key

Every configuration made with an API key is charged, even if the key is linked to a named Fulfiller.

Why: An API key can be shared by several people or used by a system, so the Configurator cannot identify which person made each configuration.

## Users who configure both by signing in and through an API key

A user who configures both by signing in and through an API key linked to their account isn't counted as a Fulfiller. All of their configurations, from both methods, are charged.

Why: Otherwise, one Fulfiller license could cover an unlimited number of automated configurations.

**Note:** Link API keys to a dedicated integration account rather than to a person's account. If a key is linked to a person, that person's own sign-in configurations also become chargeable.

## Fulfillers who are no longer active

A Fulfiller who is no longer active isn't counted as a Fulfiller user. The configurations they created in the last 365 days are charged instead.

Why: Inactive users aren't counted as licensed Fulfillers, so their configurations are charged per configuration.

What active means: For users in ServiceNow, the ServiceNow user record must be active. For users who exist only in the Configurator, they must have signed in within the last 90 days.

## Users who exist in the Configurator but not in ServiceNow

These users are classified by how they use the Configurator. Signing in makes a user a Fulfiller. If a user only uses an API key, their configurations are charged.

## ServiceNow users with a ServiceNow CPQ or Sales Customer Relationship Management role who haven't used the Configurator

These users are counted according to their ServiceNow role, as long as their account is active and they have signed in to ServiceNow within the last 365 days.

## Why a user's configuration count changed or a user no longer appears after an upgrade

The Configurator records how each configuration was created. Configurations created before that release can't be classified, so they're no longer counted.

A user whose only activity was before that release no longer appears in the usage counts, unless their ServiceNow role qualifies them to be counted.

