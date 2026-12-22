---
title: Add a custom alert source name
description: Configure the AIOps AI specialist to run observability investigations on alerts with custom source names. This task applies only if your observability tools use non-default alert source names.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/it-operations-management/add-custom-alert-source-names.html
release: australia
topic_type: task
last_updated: "2026-12-10"
reading_time_minutes: 2
keywords: [alert source, AI specialist, observability, investigation, system property]
breadcrumb: [Onboard the AIOps specialist, AIOps AI specialist, ITOM AIOps specialists, AI in ITOM AIOps, ITOM AIOps, IT Operations Management]
---

# Add a custom alert source name

Configure the AIOps AI specialist to run observability investigations on alerts with custom source names. This task applies only if your observability tools use non-default alert source names.

## Before you begin

-   Observability tools must be configured to work with the AIOps AI specialist. See [Configure observability tool connections for ITOM AI](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/configure-integration-agents-for-now-assist.md).
-   **Investigate with observability tools** must be turned on in the Investigation task module. See [Configure task modules for the AIOps AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/configure-task-modules-ai-specialist.md).

Role required: admin

## About this task

The AIOps AI specialist runs an observability investigation on an alert only if the alert's source value matches an eligible source. If your connector or integration populates the **Source** field with a custom name, such as `dynatrace-production` instead of `Dynatrace`, the investigation is skipped.

To enable investigations on those alerts, customize the list of eligible alert source names.

By default, these alert sources are eligible: Dynatrace, New Relic, Kentik, SolarWinds, Prometheus, AWS, ThousandEyes, Datadog, Splunk-TA, GoogleMonitor, AzureMonitor, and LogicMonitor.

**Important:** If you use Meraki, you must add your Meraki source name to the list. Because Meraki doesn't have an Event Management connector, Meraki alerts always have a custom source name.

## Procedure

1.  Identify the custom source value.

    1.  Select **All** and enter `em_alert.list` in the navigation filter.

    2.  Select an alert that should have been investigated and note the value in the **Source** field.

2.  Select **All** and enter `sys_properties.list` in the navigation filter.

3.  Select **New**.

4.  On the form, fill in the fields.

<table id="table-custom-alert-source-fields"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Name

</td><td>

`sn_aiops_ai_agents.sre_available_sources`

</td></tr><tr><td>

Application

</td><td>

AI Agents for AIOps. If the **Application** field isn't on the form, personalize the form to add it.

</td></tr><tr><td>

Description

</td><td>

Description of the property. For example, `Eligible alert sources for AIOps AI specialist observability investigations`.

</td></tr><tr><td>

Type

</td><td>

string

</td></tr><tr><td>

Value

</td><td>

Comma-separated list of all eligible alert sources, including the default sources that you want to keep and your custom sources. The source names aren't case sensitive, but spelling, spaces, and hyphens must match.

 **Important:** Your list replaces the default list of eligible alert sources. Include any default source names that you want to keep. If a later release introduces new default sources, you must add them manually.

 For example:

 ```
dynatrace,new relic,kentik,solarwinds,prometheus,aws,thousandeyes,datadog,splunk-ta,googlemonitor,azuremonitor,logicmonitor,dynatrace-production
```

</td></tr></tbody>
</table>5.  Select **Submit**.


## Result

The AIOps AI specialist runs observability investigations on alerts from the sources in your list.

## What to do next

Test the AIOps AI specialist with an alert from your custom source and confirm that the observability investigation runs instead of being skipped. See [Test and activate the AIOps AI Specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/test-activate-ai-specialist.md).

**Parent Topic:**[Onboard the AIOps specialist](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/it-operations-management/onboard-ai-specialist.md)

