---
title: Integrating Customer Service Problem Management with southbound external systems
description: Integrate the Customer Service Problem Management with southbound systems such as external test and diagnostics systems to submit outbound service test run requests and receive their results back.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/telecom-media-technology/cspm-integrate-southbound.html
release: brazil
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Customer Service Problem Management, Telecommunications, Media, and Technology \(TMT\)]
---

# Integrating Customer Service Problem Management with southbound external systems

Integrate the Customer Service Problem Management with southbound systems such as external test and diagnostics systems to submit outbound service test run requests and receive their results back.

When the tests are executed, requests are sent to the external test and diagnostics systems by using the TeleManagement Forum \(TMF\) 653 Service Test Management Open API. These southbound systems then determine the test outcomes and identify any failures.

Using this integration, a Communications Service Provider \(CSP\) can do the following tasks:

-   Trigger outbound requests for one or more service test runs.
-   Notify the external system when a test run that already has an outbound request is changed while it is still running.
-   Manage the inbound response of the outbound requests for the test run.
-   Manage the errors and exceptions for the outbound requests and inbound responses.

**Note:** The outbound diagnostic flow is configured in Service Test Management application, not in Customer Service Problem Management.

## How the integration works

The ServiceNow AI Platform does not provide a prebuilt connection to any external test and diagnostics system. The Service Test Management application provides a dispatch layer and a flow template, and you build the connection itself as a spoke. A demo adapter is provided for sandbox use, which simulates a test run result without calling an external system.

Configure the following to integrate Customer Service Problem Management with the southbound systems:

1.  As the administrator, you activate the Test Specification Open API to capture the test runs from the service problem case.

    To learn more, see [Service Test Management Open API](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/api-reference/service-test-management-api.md).

2.  The integration now begins:
    1.  The test manager creates the test run in the test run table.
    2.  The generated payload is sent to the endpoint of the external fulfillment system.

        For more information on configuring external system endpoints by creating an integration request, see [Workflow Studio flow integrations](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/build-workflows/flow-designer-integrations.md).

        **Note:**

        -   If the test run is hierarchical in the decision table, the system sends all child service test runs to the external system configured in the application spoke selector.
        -   If the test run is non-hierarchical in the decision table, the systems send only the individual test run to the external system configured in the application spoke selector.
        To learn more about spokes, see [Building spokes using Spoke Generator](https://www.servicenow.com/docs/access?context=spoke-builder&version=vancouver).

3.  If the fulfillment request is successful, a response is received from the external system and is captured in the Test Run table \(sn\_st\_mgmt\_test\).

    **Note:** The customer must fill the id field of the test measures.


**Related topics**  


[Service Test Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/stm-landing-page.md)

[Diagnose and resolve a service problem case](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/telecom-media-technology/work-on-service-problem-case.md)

