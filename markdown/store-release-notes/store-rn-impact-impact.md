---
title: Impact release notes
description: Version history for the Impact application on the ServiceNow Store.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/store-release-notes/store-rn-impact-impact.html
release: store
topic_type: reference
last_updated: "2026-12-17"
reading_time_minutes: 19
breadcrumb: [ServiceNow Store - Impact version history release notes, ServiceNow Store version history release notes]
---

# Impact release notes

Version history for the Impact application on the ServiceNow Store.

**Important:** For details on system requirements and family compatibility, view the application listing on the [ServiceNow Store](https://store.servicenow.com/sn_appstore_store.do#!/store/home) website.

## Version history

-   **Version 13.0.4 - December 2026**
    1.  Onboarding - Impact Setup HubSetup Hub now helps admins configure Impact, not just connect it. Choose Basic setup to get going fast, or Advanced setup to fine-tune. New steps help you:
        1.  Assign an Impact Admin, give more of your team access and set up granular roles
        2.  Turn on continuous platform health scanning or customize platform health settings
        3.  Track product usage and business KPIs and tag your KPI data
        4.  Integrate your instance stack and monitor instance performance
        5.  Keep Accelerators and expert guidance current with automatic updates
    2.  Platform Health - Scan Engine accuracy and controlYour findings, scores and dashboards now tell the same story.
        1.  Dashboards you can trust: Chart counts match their drill-down lists, and resolved findings are no longer double-counted when several scans run in a day. On-demand scans no longer overwrite your health score. Dashboards show definition names instead of IDs, explain where their data comes from, and work in every date format.
        2.  Less noise: We fixed false positives on out-of-box records and in several best practice checks. We also updated checks that referenced deprecated properties and removed duplicate definitions. Findings clear when you deactivate a definition, and each resolved finding records who resolved it and when.
        3.  Exceptions that stick: Exception reasons link to production scan results, and exceptions map to their findings for every Scan Engine user. Team leads with approver rights can approve or reject from their dashboard.
        4.  Simpler integrations: Store Jira credentials on Scan Engine properties using a shared service account, with support for longer API tokens. Property labels and helper text now explain what each setting does.
        5.  More reliable scans: Delta scans respect your Scan Non-Configuration Records setting. Stuck batches no longer stall a scan, rescans report status accurately, and scan results show start time and progress.
    3.  Value
        1.  Accurate Product Value: Quarterly values, trends and missing data display correctly, with consistent chart labels and month names.
        2.  Smoother Objectives and Outcomes: The Edit view loads cleanly, and Save turns on only when you've made changes. View-only roles no longer see fields they can't save.
        3.  Impact Product Console: Mark as configured on estimated data definitions now updates the count on Product home.
    4.  Accelerators
        1.  No more forced upgrades: Accelerators now come from a dedicated Impact Accelerators app, so the catalog stays current. You can start any accelerator without upgrading the Impact Content App first. If automatic updates are off, a banner tells you when an update is available.
        2.  Gen AI accelerators for US Public Sector: Customers who already own Now Assist can see and start Gen AI accelerators within their existing contract.
        3.  Smoother requests: Request an Accelerator validates start dates, pre-fills owner and start date, works with any date format, and lets non-admin roles start accelerators. Maturity assessments now open and score correctly for every participant.
    5.  Capabilities Map
        1.  Usage status for more apps: Usage status is now automated for more non-critical applications, including IT Operations Management and Strategic Portfolio Management apps.
        2.  Map fixes: New manual capabilities appear right away, Related Accelerators counts open their details, and application data stays consistent across Impact.
-   **Version 12.2.1 - November 2026**
    -   Get more value from ServiceNow, right inside your instance. This release covers the below:
    -   Platform Health
        -   Scan severity breakdown: Act, Suggest, and Review counts on scan results now populate correctly and add up to the total findings. Previously some showed 0.
        -   Failing custom definitions: A custom definition whose script errors is now reported as a failure. Previously the scan showed it as a clean pass.
        -   Cancelled scans: Cancelled scans now stop fully and show the correct status. Previously they kept polling in the background.
        -   Status history performance: Status history and Messages tabs on long scans no longer freeze the browser.
        -   Message tab formatting: Scan error and "Unfinished work found" lines now use the same format as the rest of the log.
        -   Real-time scan findings: Findings from real-time scans now appear in the definition's Instance Scan Findings list.
        -   Rejected exceptions: These no longer show an "Approved by" value, and the rejection message has been corrected.
        -   Approver access: Approvers in an approval group can now open exception reasons without needing an extra role.
        -   Exceptions after rescans: Approved exceptions are no longer reset to "No Longer Required" when the same record is scanned in a different update set or rescanned in Dev.
        -   Create Exception button: The exception reason link on finding records has been replaced with a "Create Exception" button.
        -   Parallel scan workers: The parallel scan worker setting now rejects invalid values and has an upper limit.
        -   Findings by team links: These links now open the list with the correct filters applied.
        -   Role views: Fixed accessibility and UI issues in the Executive, Platform Owner, and Developer views.
    -   Onboarding and Setup
        -   Fresh installations: New installs now link to the Impact Setup Hub instead of showing "Complete guided setup."
        -   "Set up manually" toggle: The toggle now stays on after a page refresh during registration.
        -   Time estimates: Registration time estimates are now consistent across the steps.
        -   IO seat assignment: Added guidance on IO seat assignment in the Impact app.
        -   Migration status to IDI: Failed and final migration statuses now reach IDI reliably. Previously they could stay "In Progress."
        -   Percentage complete: Migration percentage complete is now calculated correctly.
    -   Value Management
        -   Data Collection Jobs menu: Value PA Data Collection Jobs are now hidden from users without admin or PA roles.
        -   PA indicator source: Corrected the source for the "Number of T1 CS Agent FTEs" CSM indicator.
        -   Performance recap sorting: The Change column in Outcomes Insights now sorts by numeric value instead of as text.
        -   View details link: On Enhanced records, "View details" now opens the Product value page.
        -   Cancel tooltip: Fixed the tooltip on the Objective side panel's Cancel button.
    -   Product Adoption
        -   Create Roadmap button: The on-page button now opens the in-workspace options, the same as the top button.
        -   Capability map sorting: Column sorting now works and holds after a usage status change.
        -   "Empty" product group: Capabilities no longer appear under an "Empty" group in the Product groupings view.
    -   Accelerators
        -   Requester email mismatch: The request flow now works when the requester's email differs between their user record and their Impact contact record. Previously it broke without warning.
        -   Participant picker: The maturity assessment picker now excludes service accounts and users without an email address.
        -   Attachment size limits: The maximum attachment size is now the same across request and initiative pages.
    -   Conversations and Homepage
        -   Closed conversations: Messages can no longer be sent on closed conversations.
        -   Curated for you: Improved load performance through database-level pagination.
-   **Version 12.1.8 - November 2026**
    -   Get more value from ServiceNow, right inside your instance. This release streamlines setup, sharpens your health score, and helps you turn insight into action.
    -   What's New — Starting October 8
        -   Onboarding - Impact Setup HubSetting up Impact is now faster and simpler. The new Setup Hub replaces the old linear, text-heavy Guided Setup with a modern experience where admins can:
            1.  Register instances automatically or manually
            2.  Verify the connection
            3.  Start data migration
            4.  Review your assigned squad and manage instance access
        -   Platform Health - Instance Health ScoreYour Instance Health Score is now more reliable. It uses a risk-weighted model that evaluates five areas independently — Security, Performance, Manageability, Upgradeability, and User Experience — before combining them into one overall score. Each definition is measured against a fixed reference point, so a change to one finding won't affect unrelated checks or categories. Full and Delta scans now use the same instance-wide counting scope, giving you more stable, comparable score trends over time.
        -   Value
            1.  IVM Data Collection App Discovery: Find all Impact Value Management \(IVM\) data collection apps in one place, grouped by product line, on both the ServiceNow Store and the Impact Store App.
            2.  Enhanced CSM &amp; HR Outcomes: Explore improved outcomes for CSM and HR, built on current ServiceNow platform capabilities with updated data instrumentation and calculation logic.
            3.  Estimated Data Customization: Use the Impact Product Console to view and customize estimated data definitions — switch any estimated metric to real, verified data, connected directly to Manage Objectives and Outcomes.
        -   Accelerators - Multi-Participant Maturity Assessment &amp; Prescriptive Action Planning
            1.  Staff Multi-Participant Maturity Assessment: Invite your team to complete domain-specific surveys independently. Once collection closes, responses aggregate into comparative scores, a heat map, and question-level detail — giving you a fuller, more accurate picture than single-user input.
            2.  Target Maturity Level Prioritization: Set a target maturity level per domain and compare it against your current scores. The system surfaces question-level gaps so you can prioritize which domains to improve first.
            3.  Prescriptive Action Plan Generation &amp; Export: Generate recommended actions for each prioritized domain, assign owners, and add notes. When your plan's ready, export it as a styled Excel workbook with a summary tab and a tab for each domain.
-   **Version 12.0.7 - October 2026**
    -   Get more value from ServiceNow, right inside your instance. This release streamlines setup, sharpens your health score, and helps you turn insight into action.
    -   What's New — Starting October 8
        -   Onboarding - Impact Setup HubSetting up Impact is now faster and simpler. The new Setup Hub replaces the old linear, text-heavy Guided Setup with a modern experience where admins can:
            1.  Register instances automatically or manually
            2.  Verify the connection
            3.  Start data migration
            4.  Review your assigned squad and manage instance access
        -   Platform Health - Instance Health ScoreYour Instance Health Score is now more reliable. It uses a risk-weighted model that evaluates five areas independently — Security, Performance, Manageability, Upgradeability, and User Experience — before combining them into one overall score. Each definition is measured against a fixed reference point, so a change to one finding won't affect unrelated checks or categories. Full and Delta scans now use the same instance-wide counting scope, giving you more stable, comparable score trends over time.
        -   Value
            1.  IVM Data Collection App Discovery: Find all Impact Value Management \(IVM\) data collection apps in one place, grouped by product line, on both the ServiceNow Store and the Impact Store App.
            2.  Enhanced CSM &amp; HR Outcomes: Explore improved outcomes for CSM and HR, built on current ServiceNow platform capabilities with updated data instrumentation and calculation logic.
            3.  Estimated Data Customization: Use the Impact Product Console to view and customize estimated data definitions — switch any estimated metric to real, verified data, connected directly to Manage Objectives and Outcomes.
        -   Accelerators - Multi-Participant Maturity Assessment &amp; Prescriptive Action Planning
            1.  Staff Multi-Participant Maturity Assessment: Invite your team to complete domain-specific surveys independently. Once collection closes, responses aggregate into comparative scores, a heat map, and question-level detail — giving you a fuller, more accurate picture than single-user input.
            2.  Target Maturity Level Prioritization: Set a target maturity level per domain and compare it against your current scores. The system surfaces question-level gaps so you can prioritize which domains to improve first.
            3.  Prescriptive Action Plan Generation &amp; Export: Generate recommended actions for each prioritized domain, assign owners, and add notes. When your plan's ready, export it as a styled Excel workbook with a summary tab and a tab for each domain.
-   **Version 11.0.3 - September 2026**
    -   Exception governance improvementsScan Engine's exception-handling workflow has been hardened:
        -   Draft/Submit actions replace the old "Request Approval" checkbox, with clear status badges on exception findings
        -   A dedicated exception-approver role separates approval authority from dashboard access
        -   One-click navigation from an exception record to the scanned record
        -   Exception creation is now supported directly from ACT findings raised via update sets
    -   Adoption Starter Experience enhancements
        -   Continued rollout of the Impact Adoption Starter Experience, including refreshed application/taxonomy lists, an updated Capabilities Map with editable notes, and clearer messaging when full functionality requires Service Bridge.
    -   Improvements
        -   Reprocessed and upgraded 543 legacy Health Assessment definitions into release-quality Scan Engine Definitions, improving finding accuracy and adding customer-facing "what it means" context
        -   Outcome Insights and Value Story Builder: improved metric labeling and reporting support
        -   Improved audit trail on Scan Engine findings, including tracking which update set introduced a given finding
    -   Fixed Issues
        -   Outcome Insights &amp; Capabilities Map
            -   Fixed incorrect product information displayed in Outcome Insights filters and side panels
            -   Fixed inconsistent footer length on report cards and banner message display issues
            -   Fixed duplicate capabilities appearing in the Capabilities Map
            -   Fixed inability to generate value reports
        -   Scan Engine &amp; Exception Handling
            -   Fixed a race condition allowing concurrent scan requests to bypass the running-scan check
            -   Fixed full-scan findings being created with a blank scanned record due to a filter leak
            -   Fixed real-time scans deleting finding records generated by full/delta scans
            -   Fixed Scan Engine failing an entire batch instead of skipping a table on cross-scope access denial
            -   Fixed exception reasons showing "Empty" with related records incorrectly marked "No Longer Required"
            -   Fixed exception approvals being granted from list view despite mandatory approval comments
            -   Fixed the Findings panel showing a stale "Create Exception" button after reopening a finding that already has an exception
            -   Fixed approval comments and approver not syncing from production to lower environments
            -   Fixed a broken "View Definition" link in the Developer Dashboard's exception tab
        -   Accessibility
            -   Fixed color contrast on warning messages and view-findings links
            -   Fixed missing accessible names on iframes and frames
            -   Fixed missing discernible button text
            -   Fixed the findings-panel tab bar exposing all filter buttons in the tab sequence instead of one
        -   Other fixes
            -   Fixed intermittent failures in statistical scans
            -   Fixed a data migration issue causing missing inserts on a subset of records
            -   Fixed work notes not migrating correctly
            -   Fixed meeting state not updating in Impact
            -   Fixed the Accelerator Setup Form getting stuck in a refresh loop
            -   Fixed several security vulnerabilities related to script include access control and exception-reason approval bypass \(details withheld per standard security disclosure practice\)
-   **Version 10.0.5 - August 2026**
    -   Scan Engine Definition Enhancements — Restored sys\_properties Scanning
        -   Customers can once again add sys\_properties directly as an Applicable Table target in Scan Engine Definitions, using any conditions they choose.
        -   This capability was temporarily removed one release ago, which required customers to use a dedicated "Sys Property" definition type \(system property name + condition\) to check properties. Based on customer feedback, the August release restores the original free-form scanning approach for sys\_properties — customers now have both options available:
            -   Direct table scanning of sys\_properties with custom conditions \(restored\)
            -   The "Sys Property" definition type \(system property name + condition\)
    -   On-Demand Accelerators — Defects and Enhancements
        -   This release includes a set of defect fixes and enhancements for On-Demand Accelerators, improving reliability and overall performance of the accelerator experience.
-   **Version 9.0.6 - July 2026**

    What's New Starting July 9th: Enabling customers on the Impact Guided package to independently access and complete on-demand Accelerators \(specifically the Staffing &amp; Roles Review and the AI Governance Maturity Assessment\) without needing to schedule an expert-led squad engagement. With the June release, on-demand Accelerators were surfaced to non-Guided customers. The July release closes the gap by updating the Impact Store Application and Impact Delivery Instance catalog UIs, backend fetch/filter logic, and modal flows so Guided customers can discover, initiate, and complete these Accelerators at their own pace, producing structured downloadable outputs.

-   **Version 8.0.10 - June 2026**
    -   What's New Starting June 11th:
        -   Conversations You can now reach your Impact Squad without leaving your instance. Conversations sync in real time between the Store App and the Impact Delivery Instance, so nothing gets lost across channels. Start a conversation, get a response, and pick up right where you left off — your full conversation history carries over automatically. You can message about your account in general or tie conversations directly to specific outcomes, Accelerators, or initiatives you're working on.
        -   On-Demand Accelerators Platform Owners no longer need to wait for a Squad member to get started on strategic Accelerators. Work through them independently at your own pace, with step-by-step guidance, embedded videos, and live progress tracking built in. Available to Guided+ \(Strategic Value add-on\), Advanced, and Impact Total customers with no concurrency limits. Launching with two Accelerators: Staff and Roles Review and AI Governance Maturity Assessment.
        -   Real-Time Prevention Messaging Redesign When the scan engine catches a problem in your code, developers now see a cleaner, easier-to-read breakdown of what needs attention. Issues are organized by severity — Act, Recommend, and Suggest — in a persistent side panel with improved contrast and reduced scrolling. Exception requests appear right next to the relevant finding, and developers get a clear confirmation once something is resolved.
        -   Platform Optimization Add-on A new add-on offering that gives all paid Impact customers access to a dedicated catalog of optimization accelerators, backed by hands-on expertise. Impact Total customers on the latest version receive entitlement to the Optimization catalog as part of their existing package.
        -   Parallel Bulk Remediation Processing The Remediation Agent now handles multiple batches at the same time using an event-driven queue, so a large or slow batch no longer holds up everything else. A built-in safeguard automatically clears out any batch that gets stuck for more than six hours, keeping things moving without manual intervention.
        -   Analytics Dashboard You can now select any segment of the donut chart to drill into the findings behind it. The heatmap has been updated to meet accessibility standards, making results easier to read for everyone. Dashboard data now refreshes in near real-time, with status updates so you always know where things stand.
        -   Scan Engine Backend Each flagged finding in an update set now requires its own exception reason, so nothing gets ignored. A new tooltip on the Level of Finding field explains Act, Recommend, Suggest, and Review in context, without needing to look it up.
        -   7 New Technical Accelerators Seven new Accelerators are available across all Impact packages: AI Data Explorer, AI Control Tower \(AI Lifecycle\), Now Assist in Virtual Agent, ServiceNow Vault, Enterprise Architecture Workspace, Software Asset Management, and ITSM Foundation.
-   **Version 7.1.3 - April 2026**
    1.  Stability fixes
    2.  Localisation fixes
-   **Version 7.0.2 - March 2026**
    -   The Impact Store App: Q1 2026 Australia Release: The Impact Store App brings the full Impact experience directly to your ServiceNow instance—helping you adopt new capabilities faster, maintain a healthy platform, and maximize the value of your ServiceNow investment.
    -   What's New Starting March 12th: Once installed on your instance, you will have access to these powerful new features and enhancements:
        -   Guided Setup Enhancements Onboarding is now simpler and more reliable with updates to accommodate the latest Service Bridge changes, ensuring a streamlined setup experience from day one
        -   Service Bridge Authentication Upgrade Authentication and registration now support Service Bridge version 2.3 with a certificate-based model, eliminating the OAuth-related errors that previously disrupted connectivity between your Impact Delivery Instance and the Impact Store App
        -   Impact Partner Role Customers can now grant selected users from their Partner accounts direct access to the Impact Store App, enabling your partners to seamlessly support and manage Impact on your behalf
        -   On-Demand Diagnostic Scans A new UI action lets you run Full or Delta scans on demand with built-in duplicate prevention, giving you clear visibility and control over when and how your platform health is assessed
        -   Capability Map Homepage Refresh The Capabilities Map is reorganized by product lines and now displays only true applications, making it easier to discover and act on the capabilities you're entitled
-   **Version 6.1.1 - February 2026**
    1.  Stability fixes
    2.  Reporting &amp; Dashboard Enhancements fixes
    3.  Accelerators &amp; Catalog Fixes
    4.  Used the new overload with GlideRecordSecure.addEncodedQuery\(query, boolean\) to explicitly declare intent to enforce Query ACL \(or not\).
    5.  Integrations &amp; UI Updates
-   **Version 6.0.8 - December 2025**
    -   The Impact Store App brings the Impact experience directly to your instances. Impact Store App is designed to support you at every step of your ServiceNow journey—helping you adopt new capabilities faster, maintain a healthy system, and get the most value from their ServiceNow investment.
    -   What's Available Starting December 11th: Once installed on your instance, you will have access to these powerful features:
        -   Platform Health Refresh – A new Scan Engine with Bravium’s Best Practice Engine features integrated enabling you to: Scan your instance against 400+ best practice checks to reduce technical debt, real-time prevention of technical debt, accelerate development with Code Fix AI Agent, and track progress through persona based analytics dashboards.
        -   Enhanced Guided Setup – Platform Health refresh setup steps integrated directly into Guided Setup for a smoother configuration experience.
        -   Learning Recommendations – Get personalized Now Learning course recommendations based on your specific goals and outcomes.
        -   Consumption Report Summary – AI-generated summaries of your consumption reports to help you understand your usage at a glance.
        -   Enhanced Homepage – An improved interface for easier navigation and better user experience.
        -   PAR Management – Editors can now force check in a locked PAR even if it was locked by another user, giving editors more control when needed.
        -   Capability Content for CapMap – AI generated descriptions and helpful resources for each capability will help you with their adoption.
        -   Capability SKU names – Transparent SKU to capability mapping helps you understand which applications you are entitled to.
-   **Version 5.2.1 - October 2025**

    Minor bug fixes.

-   **Version 5.2.0 - October 2025**

    Minor bug fixes.

-   **Version 5.1.7 - September 2025 \(Zurich\)**
    1.  Updated accelerator definitions
    2.  Success architect role renamed to customer success executive.
-   **Version 5.1.6 - September 2025 \(Xanadu and Yokohama\)**
    1.  Updated accelerator definitions
    2.  Success architect role renamed to customer success executive.
-   **Version 5.0.5 - August 2025 \(Zurich\)**
    -   New:
        -   Automated registration to seamlessly onboard customers
        -   Introduced Value Reports
        -   Refactoring recommendations to reduce noise
        -   Consumption report for feature parity with IDI
        -   Improvements to Homepage
        -   Adoption functionality for IIP parity with IDI
        -   Impact SPM integration improvements
-   **Version 5.0.4 - August 2025 \(Xanadu and Yokohama\)**
    -   New:
        -   Automated registration to seamlessly onboard customers
        -   Introduced Value Reports
        -   Refactoring recommendations to reduce noise
        -   Consumption report for feature parity with IDI
        -   Improvements to Homepage
        -   Adoption functionality for IIP parity with IDI
        -   Impact SPM integration improvements
-   **Version 4.1.2 - June 2025**

    Minor bug fixes.

-   **Version 4.0.3 - May 2025**
    -   New:
        -   A new page for customers to provide secure, read-only access for squads and experts into their instances to deliver faster, more informed support
        -   Introduced capability details in one full page view
        -   Contextual Accelerators on capability details - helping customers plan smarter and act faster, all in one unified experience
        -   Extended Product Adoption Roadmap Templates for SecOps
        -   Value related terminology updates made to align pre-sales and post sales terminology
        -   Enhanced the experience by allowing customers to easily bookmark accelerators on their catalog
        -   Created a full page for customers to view the details of the accelerator which is linkable and easy to share
    -   Changed: Introduced a new link 'View Squad access to your instance' in the 'Your Impact Squad' widget on the Homepage.
-   **Version 3.1.3 - April 2025**

    Minor bug fixes.

-   **Version 3.1.2 - March 2025**
    -   New:
        -   Impact Homepage on customers instance
        -   Introduced new page to view all recommendations
        -   Introduced proactive code check scan and analytics
        -   Updated the existing Data Collection Content Packs to deliver a superior user experience
        -   Opened Product Adoption Roadmap Functionality to our Impact Guided Customers
        -   Introduced Product Adoption Roadmap Templates with pre-defined sequence of capabilities for ITSM, and ITOM
        -   Introduced content app versioning that allows customers to request the latest version of the Accelerator after upgrading the content app
        -   Enabled customers to seamlessly convert Impact recommendations and free-form initiatives into actionable, trackable SPM/CWM work items.
-   **Version 3.1.2 - March 2025**

    ServiceNow Impact is a customer success product powered by AI and human expertise that helps customers maximize the power of the AI Platform for business transformation. Impact provides customers with the support and expertise they need to get to value fast. Add the app to your instance today.


