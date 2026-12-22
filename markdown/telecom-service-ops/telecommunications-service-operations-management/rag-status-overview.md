---
title: Mobile private network health status
description: Health status classifies radio and core server components in a mobile private network \(MPN\) by condition and assigns error codes that identify detected issues.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/rag-status-overview.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: concept
last_updated: "2026-11-18"
reading_time_minutes: 1
keywords: [health status, MPN, Telecom Visibility]
breadcrumb: [Fault Management: Events and alerts, Telecom Assurance, Explore, Telecommunications Service Operations Management]
---

# Mobile private network health status

Health status classifies radio and core server components in a mobile private network \(MPN\) by condition and assigns error codes that identify detected issues.

## How health status is calculated

Each collected component is checked against a set of rules and assigned one of the following statuses:

-   **Red:** The component is unreachable or reports a critical condition, such as a major or critical alarm.
-   **Amber:** The component reports a condition that indicates a degraded but non-critical issue, such as a minor alarm or an indeterminate status.
-   **Green:** The component reports normal operating conditions across all evaluated fields.
-   **Unknown:** The component's status can't be determined from the available data.

The system checks the rules in a fixed priority order: red conditions first, then amber, then green. A component is marked green only when every green condition matches; if no rule matches, the status is unknown.

Rules are defined for two component types: radio and core server. The health status of the network is derived from the health status of its radio and core server components.

## Rule configuration

The active rule set is stored as a versioned system property, so you can trace which rule version produced a given status. The system provides a default rule set and supports an administrator-editable override.

The system uses the override when one is provided. If the override is empty or contains invalid data, the system automatically falls back to the default rule set so that health status calculation doesn't stop.

The rule set supports multiple vendors, each with its own component types and evaluation logic. Only the Nokia rule set is implemented.

