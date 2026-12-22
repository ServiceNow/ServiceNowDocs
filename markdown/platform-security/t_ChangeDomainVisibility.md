---
title: Expand domain scope
description: By default, processes are limited to just the ones physically present when a user is on the 'global' domain. A user can see the processes from all the domains to understand how they are overridden. This UI action will bring in the overridden processes from all the domains.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-security/t\_ChangeDomainVisibility.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [View domain relationships, Setup and administration, Domain separation for service providers, Access Management]
---

# Expand domain scope

By default, processes are limited to just the ones physically present when a user is on the 'global' domain. A user can see the processes from all the domains to understand how they are overridden. This UI action will bring in the overridden processes from all the domains.

## Before you begin

Role required: admin

## Procedure

1.  Change the **glide.sys.restrict\_global\_domain\_processes** property to **true**.

2.  To view records from all domains, click **Expand Domain Scope** under Related Links.

3.  To return to viewing records from the global domain only, click **Collapse Domain Scope**.


