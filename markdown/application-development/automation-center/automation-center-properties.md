---
title: Automation Center properties
description: You can access system properties for Automation Center by navigating to All Automation Center Administration Automation Properties .
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/automation-center/automation-center-properties.html
release: brazil
product: Automation Center
classification: automation-center
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 3
breadcrumb: [Reference, Automation Center, Discover, AI Workflow Factory Prime, Agentic app development, Building applications]
---

# Automation Center properties

You can access system properties for Automation Center by navigating to **All** &gt; **Automation Center** &gt; **Administration** &gt; **Automation Properties**.

<table id="table_fd2_bdj_lsb"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac.workspace.date.default\_num\_of\_days

</td><td>

Defines the default number of days that data is shown in the Automation Center workspace.-   Type: **integer**
-   Default value: **7**

</td></tr><tr><td>

sn\_ac.purge\_automation\_data\_in\_days

</td><td>

Defines the number of days the automation execution data, import error logs, action logs data, and automation insights information is retained.-   Type: **integer**
-   Default value: **14**

</td></tr><tr><td>

sn\_ac.reporting\_currency

</td><td>

Defines the currency that is used in the Automation Center dashboards and reports.-   Type: **integer**
-   Default value: **USD**

</td></tr><tr><td>

sn\_ac.savings\_averaging\_window

</td><td>

Calculates the moving average for cost and time saved per run.-   Type: **integer**
-   Default value: **4**

</td></tr></tbody>
</table><table id="table_m3d_cyx_qvb"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac.use.spotlight.score.for.requests

</td><td>

When turned on \(by setting the value to **True**\), Spotlight feature is enabled in the Automation Center workspace.-   Type: **True/False**
-   Default value: **True**

</td></tr><tr><td>

sn\_ac.use.spotlight.group.for.requests

</td><td>

Stores the spotlight group sys\_id to let the system know which spotlight group to use. -   Type: **string**
-   Default value: **e037711dc3a11110995486d91840dd03**

</td></tr></tbody>
</table><table id="table_ayt_v3p_dwb"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac.use\_recommended\_actions

</td><td>

When turned on \(by setting the value to **True**\), Recommended Actions application is enabled in the Automation Center workspace.-   Type: **True \| False**
-   Default value: **False**

</td></tr></tbody>
</table><table><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac.auto\_onboarding\_catalog\_items

</td><td>

Controls how catalog items are onboarded as automations. Users with sn\_ac.automation\_admin can edit the system property.-   Type: **True \| False**
-   Default value: **False**
    -   **True**: The Summary Configuration for Catalog item flow onboards catalog items automatically, and they appear on the automation dashboard. The dashboard doesn’t display time and cost savings for these items.
    -   **False \(default\)**: Catalog items aren’t onboarded automatically. Onboard them manually by using Automation Explorer, which provides time and cost savings for each item. When you change the value from true to false, the next flow run removes automatically onboarded records that have no savings. Records with savings and records onboarded in Automation Explorer are kept.

</td></tr><tr><td>

sn\_ac.onboarding\_cleanup.batch\_size

</td><td>

Specifies the number of auto-onboarded automations that cleanup reads and processes in each batch. The value must be a positive integer. If the value isn't valid, cleanup uses 500 \(default value\).-   Type: **Integer**
-   Default value: **500**

</td></tr><tr><td>

sn\_ac.onboarding\_cleanup.max\_batches

</td><td>

Specifies the maximum number of batches of auto-onboarded automations that cleanup runs in a single execution. The value must be a positive integer. If the value isn't valid, cleanup uses 50 \(default value\).-   Type: **Integer**
-   Default value: **50**

</td></tr></tbody>
</table><table id="table_ajs_lyf_q3c"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac.max\_number\_of\_actions

</td><td>

Sets the maximum number of actions to show in all actions section in action center.-   Type: **True\|False**
-   Default value: **False**

</td></tr><tr><td>

sn\_ac.max\_number\_of\_recent\_executions

</td><td>

Controls the number of action log cards we want to show in the recent section in action center.-   Type: **Integer**
-   Default value: **12**

</td></tr><tr><td>

sn\_ac.new\_action\_threshold

</td><td>

Controls the number of days the "New action" tag should appear for the newly created actions.-   Type: **Integer**
-   Default value: **12**

</td></tr></tbody>
</table><table id="table_vfq_czf_q3c"><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac.rpamigration.base.url

</td><td>

When you migrate UiPath automations to RPA Hub using Automation Center, this URL is used. When you generate a report using repository URL, in the **Base URL** field this value is populated.

 -   Type: **string**
-   Default value: **https://rpamigration-prod-default/**

</td></tr><tr><td>

sn\_ac.polling\_timeout\_migration\_report

</td><td>

Defines the maximum duration \(in milliseconds/seconds\) to wait while polling for the migration report status before the request times out. This ensures that long-running or stalled migration status checks do not block the process indefinitely.-   Type: **Integer**
-   Default value: **300**

</td></tr></tbody>
</table><table><thead><tr><th>

Property

</th><th>

Description

</th></tr></thead><tbody><tr><td>

sn\_ac\_assist.auto\_calculate\_savings

</td><td>

Defines the number of automations for which the time and cost savings will be automatically calculated.-   Feature: **Automation Explorer**
-   Type: **integer**
-   Default value: **2**

</td></tr><tr><td>

sn\_ac\_assist.enterprise\_dev\_hourly\_rate

</td><td>

Defines the value of development hourly rate for enterprise.-   Feature: **Automation Explorer**
-   Type: **integer**
-   Default value: **50**

</td></tr><tr><td>

sn\_ac\_assist.max\_calculate\_savings

</td><td>

Defines the maximum number of automations that can be selected at once for calculation of the time and cost savings.-   Feature: **Automation Explorer**
-   Type: **integer**
-   Default value: **10**

</td></tr><tr><td>

sn\_ac.pdi\_instance\_types

</td><td>

Controls which instance types are PDI \(Personal Developer Instances\). When creating an agent, you need an instance. When you create an instance, this property is used to decide which instance types are PDI.-   Type: **string**
-   Default value: **Demonstration, Shared-Demo, Developer, Subproduction**

</td></tr><tr><td>

sn\_ac.lens\_image\_batch\_size

</td><td>

Number of images sent per call to the lens skill for image processing. Suggested range is from 5 to 10.-   Type: **integer**
-   Default value: **8**

</td></tr></tbody>
</table>**Parent Topic:**[Automation Center reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/automation-center/automation-center-reference.md)

