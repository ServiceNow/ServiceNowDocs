---
title: Components installed with the Qualys Integration
description: The following roles, scheduled jobs, and tables are installed with the Qualys Integration for Security Operations.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/configuration-compliance/cc-qualys-installed-with.html
release: brazil
product: Configuration Compliance
classification: configuration-compliance
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 7
breadcrumb: [Qualys, Integrate, Configuration Compliance, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Components installed with the Qualys Integration

The following roles, scheduled jobs, and tables are installed with the Qualys Integration for Security Operations.

**Note:** The Application Files table lists the components that are installed with this application. For instructions on how to access this table, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## View filtered lists for components installed with an application

Filter the Applications Files table so that only the roles, scheduled jobs, and tables that are installed with an application are displayed. The application you want to view these components for should be installed so that its files are loaded onto the instance and into the metadata table. Follow these steps to view filtered lists from the Applications Files table.

1.  In the filter navigator, enter **sys\_metadata.list** to navigate to the metadata table.
2.  Select the condition builder \(filter icon\), and select, **Application** &gt; **is** followed by the name of your application. For example, **Application** &gt; **is** &gt; **Vulnerability Response**.
3.  In the condition builder, to add a second filter, select **AND**, then select, **Class** &gt; **is a** and choose one of the following classes from the list: **Role**, **Scheduled job**, or **Table**.
4.  Select **Run**.

The results for the class you selected are displayed in a filtered list.

## Roles installed

|Role title \[name\]|Description|Contains roles|
|-------------------|-----------|--------------|

## Scheduled jobs installed

<table id="table_xqx_lty_dvb"><thead><tr><th>

Scheduled job

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Qualys PC Policies

</td><td>

Retrieves Policies from Qualys. The output is stored in the sn\_vulc\_policy table. The API used in this integration does not support pagination, so all policies are downloaded on a single page.

</td></tr><tr><td>

Qualys PC Policies Detail

</td><td>

Retrieves the complete policy details, such as technologies and sections, for example.

</td></tr><tr><td>

Qualys PC Controls

</td><td>

Retrieves compliance controls information for different control IDs from Qualys.

</td></tr><tr><td>

Qualys PC Results

</td><td>

Retrieves compliance posture records from Qualys. The output of this integration is Test Results. By default, the parameter details are passed to import host information, last scan dates/times, control ID, and evidence information.

</td></tr><tr><td>

Qualys PC Comprehensive Results

</td><td>

Retrieves compliance posture records from Qualys based on the last evaluation date for the test results that are not passed. This job runs once a week.

 The output of this integration is test results. By default, the parameter details are passed to import the host information, last scan dates/times, control ID, and evidence information.

</td></tr><tr><td>

Qualys PCRS Policy Host Integration

</td><td>

Retrieves host data from Qualys and processes it in your instance.When `posture_api_version` is set to 5.0, this integration uses the Start Time value as the StatusChangedSince parameter while fetching data.

The output of this integration is policy host IDs.

 The Qualys host data is imported in this integration.

**Note:**

-   This scheduled job appears only when Configuration Compliance is installed.
-   Configure the gateway\_url and pcrs\_page\_size integration instance parameters before running this integration.

These two integrations will be inactive OOB. If you activate either one of these integrations, the PC Results integrations will get deactivated. These two integrations are added based on the new streaming APIs from Qualys.

</td></tr><tr><td>

Qualys PCRS Test Results Integration

</td><td>

Retrieves the test results for each host ID. This integration uses the Start Time parameter in the Integration Details tab.**Note:**

-   This scheduled job appears only when Configuration Compliance is installed.
-   Configure the gateway\_url and pcrs\_page\_size integration instance parameters before running this integration.
-   If you choose to run the integration manually, run Qualys PCRS Test Results Integration after Qualys PC Policies, Qualys PC Policies Detail and Qualys PCRS Policy Host Integration.

</td></tr><tr><td>

Qualys Comprehensive PCRS Policy Host Integration

</td><td>

Retrieves host data from Qualys and processes it in your instance. The output of this integration is policy host IDs.**Note:**

-   This scheduled job appears only when Configuration Compliance is installed.
-   Configure the gateway\_url and pcrs\_page\_size integration instance parameters before running this integration.
-   This integration is inactive out of the box. When you set `posture_api_version` to 5.0, activate this integration if the corresponding Qualys PCRS Policy Host Integration is also active.

</td></tr><tr><td>

Qualys Comprehensive PCRS Test Results Integration

</td><td>

Retrieves test results for each host ID. This integration uses the Start Time parameter in the Integration Details tab.**Note:**

-   This scheduled job appears only when Configuration Compliance is installed.
-   Configure the gateway\_url and pcrs\_page\_size integration instance parameters before running this integration.
-   If you run the integration manually, run Qualys PCRS Test Results Integration after Qualys PC Policies, Qualys PC Policies Detail, and Qualys PCRS Policy Host Integration

</td></tr></tbody>
</table>**Note:** The Qualys PCRS Policy Host and Qualys PCRS Test Results integrations are inactive by default. These two integrations are based on the new streaming APIs from Qualys. If you activate any one of these integrations, the PC Results integration will be deactivated and vice versa.

## Policy compliance integration data sources and run order

Each policy compliance integration retrieves data from a Qualys API, stores the response in an import table, and then transforms it into the target table. The comprehensive and standard versions of an integration use the same import and target tables.

|Scheduled job|Source of the data|Import table|Target table|
|-------------|------------------|------------|------------|
|Qualys PC Policies|Policy list from the Qualys compliance policy API|sn\_vul\_qualys\_pc\_policy\_list\_import|sn\_vulc\_policy|
|Qualys PC Policies Detail|Policy export from the Qualys compliance policy API|sn\_vul\_qualys\_pc\_policy\_import|sn\_vulc\_policy|
|Qualys PC Controls|Control list from the Qualys compliance control API|sn\_vul\_qualys\_pc\_control\_import|sn\_vulc\_test|
|Qualys PC Results and Qualys PC Comprehensive Results|Posture information from the Qualys compliance posture API, requested once for each active Qualys policy|sn\_vul\_qualys\_pc\_result\_import|sn\_vulc\_result|
|Qualys PCRS Policy Host Integration and Qualys Comprehensive PCRS Policy Host Integration|Host IDs from the Qualys streaming \(PCRS\) API at the gateway\_url|sn\_vul\_qualys\_pcrs\_policy\_host\_import|sn\_vul\_qualys\_policy\_host\_id|
|Qualys PCRS Test Results Integration and Qualys Comprehensive PCRS Test Results Integration|Posture test results from the Qualys streaming \(PCRS\) API at the gateway\_url, requested for the host IDs stored in the Policy Host Id table|sn\_vul\_qualys\_pcrs\_results\_import|sn\_vulc\_result|

The standard and comprehensive PC Results integrations differ in the request that they send to Qualys.

PC Results runs daily and requests the results whose status changed since the Start Time value. PC Comprehensive Results runs weekly, uses the Start Time value as the evaluation date instead, and requests only the results with a status of Failed or Error, which are the results that did not pass. Activating either one of these integrations activates both.

The comprehensive PCRS Policy Host integration also runs weekly. Unlike the standard PCRS Policy Host integration, it does not filter host IDs based on when they last changed. The standard integration uses the Start Time value as the **StatusChangedSince** parameter when `posture_api_version` is set to 5.0. The comprehensive integration requests host IDs without this filter.

The PC and PCRS integrations are alternatives. The PCRS integrations use the Qualys streaming APIs.

Some integrations depend on data populated by other integrations, so the order in which they run matters:

-   **PC Results and PC Comprehensive Results**

    Require the policies and their controls to be available in your instance. Both integrations request data for each active, non-deprecated Qualys policy in the `sn_vulc_policy` table. If they run before the policies are imported, the run fails. Run PC Policies, PC Policies Detail, and PC Controls first.

-   **PCRS Test Results Integration**

    Requests data for the host IDs stored in the Policy Host Id table. Run PCRS Policy Host Integration first to populate the table.


The integrations are installed with the following default schedule. The PC integrations run in order of their start times. For the PCRS integrations, the Next integration field on the integration record starts the test results integration after the policy host integration. If you change a schedule, change the Next integration field, or copy an integration, maintain the run order described here.

|Scheduled job|Default schedule|Active by default|Next integration|
|-------------|----------------|-----------------|----------------|
|Qualys PC Policies|Daily at 09:00|Yes|None|
|Qualys PC Policies Detail|Daily at 09:30|Yes|None|
|Qualys PC Controls|Daily at 09:30|Yes|None|
|Qualys PC Results|Daily at 11:00|Yes|None|
|Qualys PC Comprehensive Results|Weekly|Yes|None|
|Qualys PCRS Policy Host Integration|Daily at 08:30|No|Qualys PCRS Test Results Integration|
|Qualys PCRS Test Results Integration|On demand|No|None|
|Qualys Comprehensive PCRS Policy Host Integration|Weekly at 08:00|No|Qualys Comprehensive PCRS Test Results Integration|
|Qualys Comprehensive PCRS Test Results Integration|On demand|No|None|

## Tables installed

<table id="table_thd_432_4xb"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Qualys PC Result Importsn\_vul\_qualys\_pc\_result\_import

</td><td>

Table extending the import set row. Field maps transformation is skipped and the response attachment is processed directly with the onComplete script.

</td></tr><tr><td>

Policy Host Idsn\_vul\_qualys\_policy\_host\_id

</td><td>

Table storing the mapping between the Policy and the host for which this policy was scanned. This table is used in the new Qualys PCRS integration.**Note:** This table is appears only when Configuration Compliance is installed.

</td></tr><tr><td>

Qualys PCRS Policy Host Importsn\_vul\_qualys\_pcrs\_policy\_host\_import

</td><td>

Table extending the import set row. Field map transformation is skipped and the response attachment is processed directly with the onComplete script.**Note:** This table appears only when Configuration Compliance is installed.

</td></tr><tr><td>

Qualys PC Policy Importsn\_vul\_qualys\_pc\_policy\_import

</td><td>

Table extending the import set row. Field map transformation is skipped and the response attachment is processed directly with the onComplete script.

</td></tr><tr><td>

Qualys PC Policy List Importsn\_vul\_qualys\_pc\_policy\_list\_import

</td><td>

Import table that stores the policy list that the Qualys PC Policies integration retrieves. The data is transformed into the sn\_vulc\_policy table.

</td></tr><tr><td>

Qualys PC Control Importsn\_vul\_qualys\_pc\_control\_import

</td><td>

Import table that stores the compliance controls that the Qualys PC Controls integration retrieves. The data is transformed into the sn\_vulc\_test table.

</td></tr><tr><td>

Qualys PCRS Test Results Importsn\_vul\_qualys\_pcrs\_results\_import

</td><td>

Import table that stores the test results that the Qualys PCRS Test Results integrations retrieve. The data is transformed into the sn\_vulc\_result table.

</td></tr></tbody>
</table>