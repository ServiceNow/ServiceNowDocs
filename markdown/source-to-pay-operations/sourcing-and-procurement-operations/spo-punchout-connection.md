---
title: Establishing the SPO and supplier punchout connection
description: SPO and the supplier punchout system use PunchOutRequest and PunchOutResponse payloads to establish the connection.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/source-to-pay-operations/sourcing-and-procurement-operations/spo-punchout-connection.html
release: brazil
product: Sourcing and Procurement Operations
classification: sourcing-and-procurement-operations
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Understanding punchout, Explore, Sourcing and Procurement Operations, Finance and Supply Chain]
solution_area: Finance and Supply Chain
solution_area_id: SOLU041
---

# Establishing the SPO and supplier punchout connection

SPO and the supplier punchout system use PunchOutRequest and PunchOutResponse payloads to establish the connection.

The PunchOut system returns a PunchOutResponse, which contains the start URL for the PunchOut session. The SPO endpoint parses this response and opens the URL in a new tab. This parsing can be implemented using the XML Parser action step.

**Note:** The PunchOutRequest and PunchOutResponse payloads are expected to follow the same structure across all PunchOut systems.

The following figure illustrates the connection flow:

\[Omitted image "punchout-establish-conn.png"\] Alt text: How SPO communicates with a punchout system.

**Parent Topic:**[Understanding punchout](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/source-to-pay-operations/sourcing-and-procurement-operations/punchout-overview.md)

