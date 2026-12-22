---
title: Add web or installed application form
description: The Add web or installed application form contains the fields for adding an application to monitor for compliance or performance metrics.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/admin-new-app-form.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: reference
last_updated: "2026-12-10"
reading_time_minutes: 3
breadcrumb: [Administration cards, DEX Application and Device Health reference, Reference, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Add web or installed application form

The Add web or installed application form contains the fields for adding an application to monitor for compliance or performance metrics.

## Web applications

<table id="table_qqf_kv4_qdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Select an application service

</td><td>

List of application services that reference the Service \(cmdb\_ci\_service\) table to select an application service added for monitoring.You can open the list of available services by selecting the magnifying glass icon \(\[Omitted image "icon-magnifying-glass-blue.png"\] Alt text:\).

</td></tr><tr><td>

What domains should be monitored?

</td><td>

Web address that is used to launch the application and access its features and functions.You can add a domain by selecting **+ Add**. Add one or more domains, separated by a comma. You can enable metrics monitoring on each domain name you add.

</td></tr><tr><td>

Enable page-level monitoring

</td><td>

Specific pages to monitor within the domain.You can add a specific page to monitor after adding and saving the application to monitored applications. In the Application management table, select the added application to set up one or more pages. For instructions on setting up page-level monitoring, see [Set up page-level monitoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/set-up-page-level-monitoring.md).

</td></tr><tr><td>

Enable usage tracking \(optional\): SAM product

</td><td>

Option to add a Software Asset Management \(SAM\) product to enable tracking of the usage and last access time.When the SAM plugin \(com.snc.samp\) is installed, the **SAM product** field changes into a drop-down list that references the samp\_sw\_product table. If you can't find an application in the drop-down list, you can add it by selecting the **+ New SAM product** button.

This field appears only when you're editing a web application.

For a comparison of application monitoring with DEX and SAM, see [Using DEX or SAM for application monitoring](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/using-dex-or-sam-for-app-monitoring.md).

</td></tr></tbody>
</table>## Installed applications

<table id="table_qqf_kv4_qdi"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Select an application service

</td><td>

List of application services that reference the Service \(cmdb\_ci\_service\) table to select an application service added for monitoring.You can open the list of available services by selecting the magnifying glass icon \(\[Omitted image "icon-magnifying-glass-blue.png"\] Alt text:\).

</td></tr><tr><td>

What processes should be monitored?

</td><td>

Processes to monitor.This field has the following subfields:

-   **Windows: Enter the process name \(ex. process.exe\)**: A unique identifier for the primary running instance of the Windows application.
-   **Windows: Secondary processes separated by a comma**: A unique identifier for the secondary running instance of the Windows application.
-   **Mac: Enter the process name \(ex. process.dmg\)**: A unique identifier for the primary running instance of the macOS application.
-   **Mac: Secondary processes separated by a comma**: A unique identifier for the secondary running instance of the macOS application.
-   **Web Endpoint Connection**: A comma-separated list of domains used for measuring network latency. Example: company-name.zoom.us, company-name.outlook.com.

**Note:** Typically, you fill in this field for the applications you have installed that connect to the cloud.


**Note:** For compliance, DEX reports the application as compliant only when all primary processes that you list for the device operating system are running on the device at the time of the check. Secondary processes aren't evaluated for compliance. If a process runs only on demand, such as a helper or session process, enter it as a secondary process. To track processes that run independently of each other, add a separate application for each process. Only applications that have **Compliance** turned on count toward the device compliance rating.

</td></tr><tr><td>

Monitoring

</td><td>

Toggle switch to turn on or turn off monitoring for the application performance and system compliance.This field has the following options:

-   **Compliance**: Enables reporting on whether this application is running on your organization's devices.
-   **Metrics**: Enables performance reporting for this application.

Move the monitoring toggle switch \(\[Omitted image "icon-toggle-button-enabled.png"\] Alt text:\) to turn the reporting on or off.

**Note:** You can also enable monitoring for multiple applications simultaneously. From the Application management page, use the bulk check box to select multiple applications, and adjust your selection as needed with the individual check boxes for each app.

This field appears only if you're editing an installed application.

This field doesn't appear when you're onboarding Application and Device Health.

</td></tr><tr><td>

Advanced monitoring

</td><td>

Option available for the Microsoft Configuration Manager \(MCM\) application.Select the MCM app from the drop-down list to enable advanced monitoring.

</td></tr></tbody>
</table>**Parent Topic:**[Administration cards](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/administration-cards.md)

