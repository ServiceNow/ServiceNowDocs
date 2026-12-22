---
title: State closure in the request fulfillment execution plan
description: State closure for a catalog item request depends on the state of its catalog tasks, requested items, and request. It applies only to execution flows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/servicenow-platform/service-catalog/state-closure-request.html
release: brazil
product: Service Catalog
classification: service-catalog
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Service Catalog request fulfillment, Configuring Service Catalog, Service Catalog, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# State closure in the request fulfillment execution plan

State closure for a catalog item request depends on the state of its catalog tasks, requested items, and request. It applies only to execution flows.

## State closure dependency between a catalog task and RITM

-   If all catalog tasks are closed as **Closed Complete**, the requested item \(RITM\) is closed as **Closed Complete**.
-   If there is at least one catalog task closed as **Closed Incomplete**, the RITM is closed as **Closed Incomplete**.
-   If all catalog tasks are closed as **Closed Skipped**, the RITM is closed as **Closed Skipped**.

## State closure dependency between a RITM and request

-   If all RITMs are closed as **Closed Complete**, the request is closed as **Closed Complete**.
-   If there is at least one RITM closed as **Closed Incomplete**, the request is closed as **Closed Incomplete**.
-   If all RITMs are closed as **Closed Skipped**, the request is closed as **Closed Skipped**.

**Parent Topic:**[Service Catalog request fulfillment](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/servicenow-platform/service-catalog/request-fulfillment.md)

