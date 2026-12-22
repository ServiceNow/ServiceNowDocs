---
title: Suites management
description: A suite is a collection of individual checks and suites that can be used for a scan. Suites can be created for specific business needs. All child suites are executed when a parent suite is used in a scan.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/platform-administration/instance-scan/hc-suites-mgmt.html
release: brazil
product: Instance Scan
classification: instance-scan
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Exploring Instance Scan, Instance Scan, Maintain and monitor, ServiceNow AI Platform]
solution_area: Platform
solution_area_id: SOLU014
---

# Suites management

A suite is a collection of individual checks and suites that can be used for a scan. Suites can be created for specific business needs. All child suites are executed when a parent suite is used in a scan.

Navigate to **Instance Scan** &gt; **Suites**. Select one of the suites from the list. Select **Execute Suite Scan** to run a suite scan. See [Execute a suite scan](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/instance-scan/hc-execute-suite-scan.md) for more information.\[Omitted image "hc-suites.png"\] Alt text: Image showing a suite

**Note:** Some ServiceNow provided suites are protected suites and the checks in the suite are not modifiable. For example, if you have a suite from the app store, the suite is unmodifiable. You can't add a child suite to the unmodifiable suite. But you can add a parent suite because it doesn't affect the suite.

