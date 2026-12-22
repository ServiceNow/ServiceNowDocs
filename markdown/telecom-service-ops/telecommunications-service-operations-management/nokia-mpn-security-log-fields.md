---
title: MPN security log fields
description: The Mobile Private Network \(MPN\) security log parser extracts structured fields from each raw security log document.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-service-ops/telecommunications-service-operations-management/nokia-mpn-security-log-fields.html
release: brazil
product: Telecommunications Service Operations Management
classification: telecommunications-service-operations-management
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Nokia MPN, Reference, Telecommunications Service Operations Management]
---

# MPN security log fields

The Mobile Private Network \(MPN\) security log parser extracts structured fields from each raw security log document.

## Structured log fields

The parser extracts the following fields from each raw security log document. Some fields, including the customer identifier, are extracted from unstructured message text using pattern matching when the raw document doesn't already contain a structured value for that field.

|Field|Description|
|-----|-----------|
|Timestamp|Time the log event occurred, parsed from the raw document.|
|Host|Host associated with the log event.|
|Severity|Severity assigned by the parser based on the detection type: Critical, Major, Minor, or OK.|
|External ID|Unique identifier for the log event. Uses the source event ID when available, or a generated identifier based on the timestamp and host.|
|Message|Summary of the log event built by the parser, not the raw message text. It starts with the customer identifier in the form `Customer: "<customer ID>"|`, followed by the detection type, activity, and user details. The customer identifier is empty if the parser can't extract it.|
|Source type|Log source subtype detected by the parser.|
|Activity|Activity or operation recorded in the log event.|
|Email ID|Email address of the user associated with the log event, when present.|
|Remote IP|Source IP address recorded in the log event.|
|User UUID|Unique identifier of the user associated with the log event.|
|Customer ID|Customer identifier extracted from the log event.|
|Resource|Resource or endpoint accessed in the log event.|
|Category|Category assigned to the log event.|
|Status|Outcome of the recorded activity.|
|Failure reason|Reason for a failed activity, when applicable.|
|Site ID|Identifier of the site associated with the log event.|
|Is failure|Flag that indicates whether the recorded activity failed.|
|Is unauthorized|Flag that indicates whether the log event represents unauthorized access.|
|Is off hours|Flag that indicates whether the log event occurred outside standard business hours.|
|Is sensitive access|Flag that indicates whether the log event represents access to a sensitive resource.|
|Detection type|Classification assigned by the parser, for example unauthorized audit access, sign-in access denied, off-hours sensitive access, or login failure.|
|Reasons|Supporting details for the assigned detection type.|

**Parent Topic:**[Telecommunications Service Operations Management reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/components-installed-with-tsom.md)

**Related topics**  


[Configure security log collection for MPN](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-service-ops/telecommunications-service-operations-management/configure-security-log-collection-for-mpn.md)

