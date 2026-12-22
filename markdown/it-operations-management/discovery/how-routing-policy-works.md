---
title: Routing policy details
description: Routing policies define specific criteria, such as CA and environment, for automated certificate management in TLS certificates.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/discovery/how-routing-policy-works.html
release: brazil
product: Discovery
classification: discovery
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Automated certificate management for TLS certificates, Configure, Certificate Inventory and Management, ITOM Visibility, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Routing policy details

Routing policies define specific criteria, such as CA and environment, for automated certificate management in TLS certificates.

There are three different scenarios for how routing policies work for automated certificate management for TLS certificates.

-   Scenario 1: A single routing policy matches and manual approval is required. The approver can verify the task details and approve the certificate request. Once approved, this triggers the automated flow.
-   Scenario 2: No routing policy matches OR there are multiple routing policies that match. The approver can verify the task details and select Choose Routing Policy &amp; Approve. The approver needs to manually select the routing policy. The updated routing policy then displays. The approver selects the routing policy which then triggers the automated flow.
-   Scenario 3: A single routing policy matches, manual approval is not required, and Approval Required flag is inactive. This triggers the automatic flow.

**Note:**

If the approver has rejected the certificate request task, the task is marked as Failed. A single approval is enough for triggering the automated flow progress.

