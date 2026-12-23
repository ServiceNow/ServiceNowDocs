---
title: Workflow Studio - Designer release notes
description: Version history for the Workflow Studio - Designer application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-platcap-rn-flow-designer-designer.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 6
breadcrumb: [ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes, ServiceNow Store - ServiceNow AI Platform Capabilities version history release notes, ServiceNow Store version history release notes]
---

# Workflow Studio - Designer release notes

Version history for the Workflow Studio - Designer application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 30.2.2 - December 2026 \(Brazil\)**
    -   Fixed:
        -   This release includes defect fixes
        -   PRB2139571  - Disable Try Enhanced view and skip welcome modal when the required LUX experience is unavailable
        -   PRB2139719  - Alberta permanent daylight time causes 1-hour offset in Flow Designer UI
        -   PRB2139561  - Cannot Drag and Drop sys ID data pill to look up record action due to error: "Sys ID \(GUID\) is not allowed here"
        -   PRB2096542  - adding data pill after upgrade removes condition only data pill is visible caused by predicate builder
        -   PRB2128322  - Workflow Studio blank screen when opening any Flow, Subflow due to duplicate order values
-   **Version 29.8.5 - December 2026 \(Australia\)**
    -   Fixed:
        -   This release includes defect fixes
        -   PRB2139571  - Disable Try Enhanced view and skip welcome modal when the required LUX experience is unavailable
        -   PRB2139719  - Alberta permanent daylight time causes 1-hour offset in Flow Designer UI
        -   PRB2139561  - Cannot Drag and Drop sys ID data pill to look up record action due to error: "Sys ID \(GUID\) is not allowed here"
        -   PRB2096542  - adding data pill after upgrade removes condition only data pill is visible caused by predicate builder
        -   PRB2128322  - Workflow Studio blank screen when opening any Flow, Subflow due to duplicate order values
-   **Version 30.2.0 - November 2026 \(Brazil\)**
    -   Fixed:
        -   This release includes fixes to critical PRBs including: PRB2099889: Flow actions ran but still showing as Not Run.
        -   PRB2065961: Changing branch in make a decision action causes operations view to fail.
        -   PRB2091255: Action inputs for active currency are getting cleared when the flow is activated.
-   **Version 29.8.1 - November 2026 \(Australia\)**
    -   Fixed:
        -   This release contains critical fixes for multiple PRBs including: PRB2086858: Using the data pill of a catalog variable of type List Collector gives error "List is not allowed here"
        -   PRB2099889: Flow actions ran but still showing as not run in execution details.
        -   PRB2091255: Action inputs for active currency are getting cleared when the flow is activated.
-   **Version 30.1.0 - October 2026 \(Brazil\)**
    -   Changed: Updated the application branding to ServiceNow Otto.
    -   Fixed:
        -   Restored the Copy Subflow action.
        -   Decision tables now report the reason for failure when execution fails.
        -   Execution details now allow direct navigation to specific For Each loop iterations.
-   **Version 29.7.0 - October 2026 \(Australia\)**
    -   Changed: Updated the application branding to ServiceNow Otto.
    -   Fixed: The Flow Designer condition builder now allows all field types, including GUID fields, to be used in the pill picker for Look Up Record conditions. This resolves errors that previously prevented selection of non-GUID fields after the Australia upgrade.
-   **Version 28.0.18 - October 2026 \(Zurich\)**

    Fixed: Updated the API used by flow recommendations.

-   **Version 30.0.7 - September 2026**
    -   Changed: Rebranded application to use ServiceNow Otto.
    -   Fixed:
        -   PRB2064057 - Copy Subflow action not working
        -   PRB1939360 - Decision tables fail without reporting the reason for failure
        -   PRB2035802 - Workflow execution logs cannot jump directly to specific "For Each" loop iterations
-   **Version 29.6.4 - September 2026 \(Australia\)**

    New: Introduced enhanced Flow Designer UI, which is a faster, more modern version of the Flow Designer UI.

-   **Version 29.5.2 - August 2026 \(Australia\)**

    Changed: Rebranded UI for ServiceNow Otto.

-   **Version 28.6.4 - August 2026 \(Zurich\)**

    Changed: Rebranded UI for ServiceNow Otto.

-   **Version 28.5.1 - July 2026 \(Zurich\)**

    Fixed: PRB2021871: \[Security\] Removed JavaScript reference qualifiers.

-   **Version 29.4.1 - July 2026 \(Australia\)**
    -   Fixed:
        -   PRB2021871: \[Security\] Removed JavaScript reference qualifiers.
        -   PRB2031633: Australia Upgrade Issues - Flow Designer Data Pills not operating as expected
        -   PRB2033536: Flow Designer freezes when testing a subflow that includes dependent inputs such as Table, Conditions, and Field List.
-   **Version 29.3.1 - June 2026 \(Australia\)**
    -   New:
        -   Flow Execution Analysis
        -   Map and Transform Data Step
    -   Fixed:
        -   PRB2009829 - Sub-flow 'Default value' for reference fields are not working as expected
        -   PRB1948914 - A flow variable was removed from the flow at some point, but it still appears in the flow executions
        -   PRB2025388 - Missing "Changes" operation in flow designer triggers, and
        -   PRB2017822
        -   PRB2015512
-   **Version 28.4.0 - June 2026 \(Zurich\)**

    New: Support for increasing the upper limit of dynamic inputs, which was previously capped at 40. You can use the system property "sn\_flow\_designer.max\_dynamic\_input\_items" to set this value up to recommended limit of 500.

-   **Version 29.2.2 - May 2026 \(Australia\)**
    -   New: Flow Execution Analysis enables users to summarize and analyze flow execution details to identify errors and suggest potential fixes.
    -   Fixed: Fixed critical defects such as PRB1976087 \(Nested Go Back To Flow Logic causing flow execution blank screen\) and PRB2005619 \(We are missing "Changes" operation in flow designer\).
-   **Version 28.3.1 - May 2026 \(Zurich\)**
    -   New: Support for triggers as a service.
    -   Fixed: Critical defect fixes including PRB1977516 \(Data is not being save or not passing to the flow execution for the Array.string data type\) &amp; PRB1970275 \(List Collector cannot be used as an input to a For Each flow logic block\).
-   **Version 29.1.0 - April 2026**
    -   New:
        -   Test conversational subflows and actions during design.
        -   Run a flow with high-security roles.
    -   Changed: Uplift UI for flow recommendations in dark and light theme.
    -   Fixed:
        -   PRB1957192: JIRA Spoke: Issue Type ID not loading even after selecting the Project Id
        -   PRB1982236: Flows not saving "Determines uniqueness" changes to Create and Update Record action.
-   **Version 29.0.5 - March 2026 \(Australia\)**

    Fixed: Critical defect fixes for the Australia release.

-   **Version 28.2.5 - March 2026 \(Zurich\)**
    -   Fixed:
        -   This release includes critical defect fixes. Some of them include:
        -   PRB1962475: Incorrect dates displayed in Flow Designer History tab after Zurich Patch 1 Hot Fix 1
        -   PRB1938489: Unable to expand the script when using a "Make a decision" action
        -   PRB1966361: Buttons in Find bar within inline script editor do not render
        -   PRB1926039: Values of tables such as sc\_task and incident are not rendered in UI for 'Look Up Record' / 'Create Record' step in action
        -   PRB1970275: List Collector cannot be used as an input to a For Each flow logic block
        -   PRB1928650: Getting error while publishing the Remote Process Sync Outbound subflow
        -   Other critical PRBs including PRB1949291, PRB1970167, PRB1965643, PRB1974070 and PRB1971893 were also fixed in this release
-   **Version 27.5.1 - March 2026**
    -   Fixed:
        -   Configure Connection in flow does not update in actions after upgrading to Yokohama
        -   Lines overlapping in flow components
        -   Assign Subflow Outputs action displays duplicated variable outputs
-   **Version 27.5.0 - January 2026 \(Yokohama\)**
    -   New: Made compatible with Yokohama Patch 11+
    -   Fixed: Fixed issue where clicking Cancel after editing an IF flow logic would delete the IF block and its children
    -   Removed: Removed requirement for the now.assist.creator role for flow recommendations
-   **Version 25.1.4 - March 2024**

    Fixed: Optimized the efficiency of opening, updating, creating flows within Workflow Studio. This change significantly reduces the time required for both initial access and subsequent interaction.

-   **Version 25.1.3 - February 2024**
    -   Flow Designer is a ServiceNow AI Platform feature that enables process owners to automate work. Build multi-step flows from reusable components without having to code.
    -   Flow Designer is the default ServiceNow AI Platform process automation builder used to create flows. Flow Designer replaces the legacy Workflow graphical editor.

**Parent Topic:**[ServiceNow Store - Other ServiceNow AI Platform Capabilities applications version history release notes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/store/markdown/store-release-notes/store-platcap-rn-other-landing.md)

