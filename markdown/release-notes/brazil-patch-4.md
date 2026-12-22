---
title: Brazil Patch 4
description: The Brazil Patch 4 release contains important problem fixes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/brazil-patch-4.html
release: brazil
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 137
breadcrumb: [Patches and hotfixes]
---

# Brazil Patch 4

The Brazil Patch 4 release contains important problem fixes.

-   **Brazil Patch 4 was released on December 22, 2026.**
    -   Build date: 12-17-2026\_2026
    -   Build tag: glide-brazil-08-25-2026\_\_patch4-12-07-2026

**Important:** For more information about how to upgrade an instance, see .

For more information about the release cycle, see the [ServiceNow Release Cycle](https://support.servicenow.com/kb_view.do?sysparm_article=KB0547244).

**Note:** This ServiceNow AI Platform® major family release is now available in ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

For a downloadable, sortable version of the fixed problems in this release, click [here](https://downloads.docs.servicenow.com/enus/brazil/rn/patches/PRBs-B04.00.xlsx).

## Overview

Brazil Patch 4 includes 461 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-bp4.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Brazil Patch 4 includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Brazil Patch 4, refer to [KB3240670](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240670).

## Changes in Brazil Patch 4

-   **[Designing an escalation process](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/designing-escalation-process-oncall.md)**

    Starting with Brazil Patch 4, by default, the instance starts the action after it saves the source record in the database. For more information, see On-Call Scheduling system properties.

-   **[System properties for On-Call Scheduling](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/on-call-properties.md)**

    You can update the system properties if you have the On-call administrator \[sn\_on\_call\_admin\] role.

    com.snc.trigger\_rules.wf\_context\_flush\_days\_ago: Number of days to keep trigger\_rule\_wf\_context records before the daily **Clean Trigger Rule Workflow Context Table** scheduled job deletes them. Default: 45 days.

    com.snc.on\_call\_rotation.trigger\_rule.safe\_event\_dispatch: Determines when the instance processes the trigger rules. Processing of the trigger rule starts based on the value set here.

-   **[Configure escalation triggers and policies](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-service-management/work-on-escalation-trigger-rules-and-policies-in-sow.md)**

    Starting with Brazil Patch 4, by default, the instance starts the action after it saves the source record in the database. For more information, see On-Call Scheduling system properties.

-   **[AI Gateway in Super Intelligence Control Tower](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/ai-gw-landing.md)**

    AI Gateway isn't available in regulated markets because the services it relies on isn't available in those markets. On instances in these markets, the AI Gateway pages and tab in Control Tower aren't displayed. For more information, see the [Product Feature Parity for ServiceNow Sovereign Clouds \(aka Isolated Clouds/Regulated Clouds\) \[KB0743854\]](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB0743854) article in the Now Support Knowledge Center.


## Notable fixes

The following problems and their fixes are ordered by potential impact to customers, starting with the most significant fixes.

<table id="notable-fixes" class="custom-rows"><thead><tr><th class="filter">

Problem

</th><th>

Short description

</th><th>

Description

</th><th>

Steps to reproduce

</th></tr></thead><tbody><tr><td>

Service Catalog

 PRB2152598

</td><td>

Field ACLs are enforced when evaluating reference qualifiers for fields and catalog variables

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Server-side scripts

 PRB2076586

 [KB3151029](https://hi.service-now.com/kb_view.do?sysparm_article=KB3151029)

</td><td>

Plugin scripts aren't registered in some app nodes

</td><td>

On some instances, a subset of nodes can experience the mega menu in Employee Center being broken. The following error appears on the screen when navigating to Employee Center, and users are unable to use the menu: 'ErrorServer JavaScript error 'sn\_taxonomy' is not defined.'

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

PAXE Record Experience

 PRB2138130

 [KB3238207](https://hi.service-now.com/kb_view.do?sysparm_article=KB3238207)

</td><td>

The Reference **Preview \(i\)** icon freezes form on RITM with the multi-line text variable in Brazil

</td><td>

Users experience form freezing when selecting the **\(i\)** icon next to the **Requested Item \(RITM\)** reference field in native UI, preventing the preview pop-up from displaying. The issue occurs intermittently after the first successful preview.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2100398

</td><td>

Next Experience shell displays a stale 'Leave page' prompt after saving a classic form when the browser doesn't fire unload

</td><td>

After a classic form inside the Next Experience shell is submitted, the next shell navigation or redirect can show the 'Leave page' unsaved changes prompt although nothing is unsaved. Records save correctly; the prompt is the only problem. Only some users are affected: Chromium-based browsers \(Chrome, Edge\) where the page unload event has been turned off as part of Chromium's gradual unload phase-out. It's not reproducible in Firefox.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Component API

 PRB2056137

</td><td>

In data visualization, the 'Not used in any dashboard' card displays incorrect metrics

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Discovery

 PRB2070650

 [KB3222881](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3222881)

</td><td>

There's an error: 'Error: EFError: key is required and must be a non-empty string'

</td><td>

During a ECC Queue run, some users observe an error: 'Error: EFError: key is required and must be a non-empty string. 'Stack: at sys\_script\_include. e9bf4664c5726 e50f8779e43784f9024 .script:22 \(EFError\) at sys\_script\_include. 58ff82a4c5726e50f8 779e43784f9015 .script:65 \(buildError\)...'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Dynamic Schema

 PRB2086695

 [KB3231116](https://hi.service-now.com/kb_view.do?sysparm_article=KB3231116)

</td><td>

The platform gloms string fields to the Dynamic Schema JSONB column of a **Dynamic\_attribute\_store** field, which causes errors as non-JSON strings can't be stored in JSONB columns

</td><td>

The Dynamic Schema product added a new type dynamic\_attribute\_store which stores JSON data, the attributes of which can be queried and updated via Glide. In sys\_glide\_object, this type extends to string. MariaDB is not impacted as it doesn't have a JSON specific column type and the platform uses medium text. However, on RaptorDB, there's a JSONB data type which has specific support/optimizations for JSON content and rejects non-JSON formatted strings. When a new string field is added, if it is glommed to a JSONB column, then it appears broken to the end user who is attempting to store arbitrary non-JSON string values.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Platform Licensing

 PRB2087750

</td><td>

An App Engine subscription is unmapped automatically when users upgrade to Australia

</td><td>

After an upgrade, two custom tables \(sn\_admin\_center\_admin \_center\_custom\_table, app\_engine\_global \_custom\_table\) lost their App Engine entitlement mapping in ua\_custom\_table\_inventory, with no config or subscription change behind it. The only trigger was system.upgraded. The root causes is system.upgraded fires UsageAnalyticsScriptUtils. handlePostUpgradeActivities\(\), which is SMV1 code, not SMV2. That chain runs UALicensePostUpgradeJob &gt; UALicenseDownloaderJob &gt; postProcess\(\) &gt; platLicPostProcess\(\), which checks LicensingUtils.does SKUAllotmentExist \(PLATFORM\_ONLY\_SKU\_TYPE\) against UALicArtifactMgr's in-memory cache. On a freshly upgraded node, that cache hadn't loaded yet, since PR \#167689 removed the synchronous getInstance\(\).initialize\(\) call at startup to save around four minutes of boot time, trusting the daily Licensing Engine job to warm it instead. The allotment check can't tell 'no allotment' apart from 'cache not loaded yet,' received an empty result, and called unmapCustom TableFromAllotment\(\), stripping both entitlements.

</td><td>

 

</td></tr></tbody>
</table>## All other fixes

<table id="all-other-fixes" class="custom-rows"><thead><tr><th class="filter">

Problem

</th><th>

Short description

</th><th>

Description

</th><th>

Steps to reproduce

</th></tr></thead><tbody><tr><td>

Access Analyzer

 PRB2141185

</td><td>

Turn off all Access Auditor Suite scan checks for Access Analyzer

</td><td>

Access Analyzer's Access Auditor Suite currently runs all eight scan checks \(inactive users with assigned roles, external users with access to classified data, empty ACL, dormant user account, ACLs with entirely invalid roles, access controls on UI Page, access controls on Tables, and access controls on CCSI\). These checks must be turned off instance-wide until the scan-performance root cause is fixed. The action is to turn off all eight scan checks \(and their scheduled jobs\) suite-wide.

</td><td>

 

</td></tr><tr><td>

Activity Stream

 PRB2069135

</td><td>

Rich text editor toolbar in Activity Stream Compose collapses after navigating to another record or reloading the page

</td><td>

In the Customer Service Management \(CSM\) Configurable Workspace on Australia, the rich text editor toolbar in Activity Stream Compose doesn't stay expanded. After a user expands it, navigating to another case record or reloading the page collapses it again, even though the rich text editor personalization setting is still enabled. The toolbar being collapsed when the page first loads is expected.

</td><td>

1.  Provision an instance on the Australia release with the glide.ui.journal.use\_html system property set to 'true'.
2.  Navigate to the CSM Configurable Workspace.
3.  Open any case record.
4.  Scroll to the 'Activity Stream Compose' section.

Notice that the rich text editor formatting toolbar isn't visible, and only the **Show rich text editor toolbar** button is displayed.

5.  Select **Show rich text editor toolbar**.

Notice that the formatting toolbar becomes visible.

6.  Navigate to another case record, or reload the current record.

 Expected behavior: When the toolbar is manually expanded, it stays expanded across records and sessions, or a supported configuration keeps it permanently expanded.

 Actual behavior: The toolbar collapses again, even though the rich text editor personalization setting remains enabled. Users must select **Show rich text editor toolbar** again on every record.

</td></tr><tr><td>

Activity Stream

 PRB2096739

</td><td>

'Post by' filter in Activity Stream shows duplicate user entries due to inconsistent keys

</td><td>

In the Customer Service Management \(CSM\) Workspace, the Post by filter in the Activity Stream lists the same user more than once. This happens because the same user's identity is resolved in different ways when the filter list is built, which makes filtering posts confusing.

</td><td>

1.  Log in to the instance.
2.  Open a Case record in the CSM Workspace.
3.  Open the Activity Stream on the Case record.
4.  Select the **Post by** filter option.

 Expected behavior: A single entry appears for each agent.

 Actual behavior: The agent's user name appears more than once in the filter list, as duplicate check box options for the same user.

</td></tr><tr><td>

Advanced Work Assignment

 PRB2103268

</td><td>

Agents get work items assigned in the 'Away' and 'Offline' states intermittently

</td><td>

Users must manually opt-in to receive the fix for PRB2103268.

</td><td>

 

</td></tr><tr><td>

Agent Calendar \[Legacy\]

 PRB2104689

</td><td>

The **Help \(?\)** icon is missing on certain fields after upgrading to Brazil

</td><td>

 

</td><td>

1.  Navigate to the sc\_task table for creating a new record.
2.  Check fields like **Language**, **Version**, **Author**, **Status**, **Submission Approval Group**, and so on.

 Observe that the form is missing the **Help** icon.

</td></tr><tr><td>

Agile Development

 PRB2144637

</td><td>

Strategic planning true up

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2086340

</td><td>

Off-glide cache invalidation stops at the first failing cluster, so widget changes stay stale on the others

</td><td>

After an AI Experience widget is updated, Now Assist chat can keep using the previous version of the widget for up to 24 hours. Clearing the instance cache does not resolve it.

</td><td>

1.  Open an instance whose Nextwave deployment is a DC pair.
2.  Set glide.cs.nextwave.internal.url so the first entry is unreachable \(for example, a decommissioned cluster\) and the second is the live cluster.
3.  Update a sys\_aix\_widget used by an AI agent.

 Observe that the og.cache.invalidation event errors, and syslog shows 'Exception during cache invalidation to endpoint' for the first entry only. The second, live endpoint never receives the flush. The agent keeps the old widget definition until the 24 hour cache TTL expires.

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2137300

 [KB3235390](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235390)

</td><td>

Triaging legal request workflows isn't working in an off-Glide instance

</td><td>

A usecase ID is sent incorrectly to the tools when the instance is enabled for off-Glide. Instead of usecase\_id, the request of the tool contains usecase ID. Also, the value that's sent in usecase ID isn't the sys\_id of triage legal request workflow. It's the sys\_id of the default Virtual Agent workflow. This used to work when the instance is on-Glide and stopped working when enabled for off-Glide.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2145123

</td><td>

Script and CRUD tools should be executable in async mode

</td><td>

 

</td><td>

1.  Change the AO-v2 code to run a script tool in async mode.
2.  Create any agent with a script tool.
3.  Execute that agent.

 Observe that the Glide code throws an error stating that the script tool can only run in async mode.

</td></tr><tr><td>

AI Agents

 PRB2143570

</td><td>

When upgrading to the latest app-itsm-aia, the agent turns inactive, overriding the configuration values

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2141571

</td><td>

'Advanced' check box and **Script** fields aren't displayed on the ACL form for the aiux\_experience ACL type

</td><td>

 

</td><td>

1.  Log in as an admin.
2.  Open **System Security** &gt; **Access Control \(ACL\)** &gt; **New**.
3.  Set 'Type' to 'aiux\_page'.
4.  Set 'Operation' to 'read'.

Observe that the 'Advanced' check box displays.

5.  Change 'Type' to 'aiux\_widget'.

Observe that the 'Advanced' check box displays.

6.  Change 'Type' to 'aiux\_experience' with 'Operation' as 'read'.

 Expected behavior: 'Advanced' displays, the same as for aiux\_page and aiux\_widget. Selecting it shows the **Script** field.

 Actual behavior: The 'Advanced' check box is hidden, and the **Script** field never appears.

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2152094

</td><td>

True-up version for the sn\_aixf Store app

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2096749

</td><td>

Global Search Next Experience results show additional facet sources, even though non-admin doesn't have access to the table

</td><td>

 

</td><td>

1.  Provision an instance with AI Search enabled and the Security Incident Response \(sn\_si\) plugin installed with demo data.
2.  Navigate to a search profile.
3.  Add the search source 'Security Incidents' using link existing.
4.  Impersonate an ITIL User.
5.  Select **Global Search** using the search drop-down list.
6.  Search for 'Phishing'.

 Expected behavior: The user doesn't see the Security Incidents source without access to the table.

 Actual behavior: The user can see the Security Incidents source facet.

</td></tr><tr><td>

AI Search

 PRB1892424

</td><td>

In AI Search, there's an incorrectly wrapped string in t\(\) function

</td><td>

This causes the string to display as untranslated.

</td><td>

 

</td></tr><tr><td>

AI Search UX

 PRB2055602

</td><td>

In Android browser, the Portal AI search navigation doesn't work as expected

</td><td>

The Portal Search bar navigates to the next tab instead of the Search Results page when using the Enter key.

</td><td>

1.  Create a widget.
2.  Add the widget to the portal homepage where AI search is enabled.
3.  Log in to the instance from Android Mobile.
4.  Access the portal.
5.  Start typing in the Search bar.
6.  Press Enter.

 Observe that the cursor hovers onto the next tab rather than the Search Results page.

</td></tr><tr><td>

Analytics and Reporting Solutions for IT Service Management

 PRB2085646

</td><td>

In Performance Analytics \(PA\), the PA Forecast Job Schedule job can consume excessive memory and contribute to application node out-of-memory \(OOM\) restarts on large instances

</td><td>

While the job runs, heap usage grows steadily, transactions run long, and SQL activity increases until the database connection pool is exhausted. Response times then degrade, and application nodes can become unstable. This happens because the job keeps every target's trained model in memory at the same time.

</td><td>

1.  Create about 50 to 100 forecast-enabled indicators, each with a breakdown that contains a few elements.
2.  Give each resulting target at least one year of daily historical scores.
3.  Start the node with a small heap \(for example, '-Xmx512m' or '-Xmx256m'\).
4.  Run the PA Forecast Job Schedule job.

 Observe that the node runs out of memory and crashes, with far less data than a large instance needs.

</td></tr><tr><td>

Application Navigator

 PRB2041444

</td><td>

Tooltips persist and fail to dismiss on Chromium v149+ browsers

</td><td>

For users on UI16, there are recent updates to Chromium \(specifically version 149.x\) that trigger performance issues in UI16. This causes tooltips to remain stuck on the screen after a user hovers their cursor then moves away from elements. The tooltips should disappear after the user moves the cursor off the element.

</td><td>

 

</td></tr><tr><td>

Assessments

 PRB2059559

</td><td>

Translations for the **Description** field aren't displaying in Service Operations Workspace

</td><td>

 

</td><td>

1.  Provision an instance with the French language plugin installed.
2.  Create a question for change\_request.
3.  Create a translation for the **Description** field.
4.  Navigate to **SOW** &gt; **Create change request** &gt; **Assess Risk**.

 Observe that the translation is not reflected in the created tooltip.

</td></tr><tr><td>

Asset Management Common

 PRB2086050

 [KB3157123](https://hi.service-now.com/kb_view.do?sysparm_article=KB3157123)

</td><td>

The system property 'sn\_contract\_enable\_ renewal\_flow' is reset to 'false' on the Common v15 upgrade

</td><td>

The system property value is changed to 'false' after the upgrade when it should remain 'true'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2079204

</td><td>

Client-side log shipping to the server doesn't support wildcard channel names

</td><td>

Client-side Asynchronous Message Bus \(AMB\) logging can be enabled only for exact channel names. Channels that include a per-user suffix \(for example, the Agent Inbox channels\) can't be captured with a single pattern, so each agent's channel must be listed individually.

</td><td>

1.  In the sys\_user\_preference table, set glide.amb.client.log.level to 'debug'.
2.  Navigate to the sys\_properties table and set these system properties:
    -   glide.amb.client.batch.logging.enabled set to 'true'
    -   glide.amb.client.batch.logging.channels set to 'awa/inbox\_work\_item/\*'
    -   glide.amb.client.batch.logging.startTime set to the current time, in the format 'YYYY-MM-DD HH:MM:SS'

 Expected behavior: Client-side logs are shipped for every agent's channel.

 Actual behavior: Nothing is shipped, because only exact channel names match.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2090197

</td><td>

RW WatcherCache throws/logs a caught NullPointerException on every persisted-responder sync-on-restart event

</td><td>

The impact is cosmetic but noisy. It fires on every real node restart, every InstanceStateManager transition to ONLINE, every node in the cluster, and each time logging a warning and full stack trace. The intended orphan-responder cleanup still runs correctly beforehand and cache eviction still completes; the exception is fully swallowed and doesn't propagate to ClusterCacheSynchronizer / CacheFlushSynchronizer, so no other flush-chunk entries are affected. There's no data-integrity or functional issue. It's pure log noise that trips stack-trace-based alerting/monitoring.

</td><td>

 

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2126740

</td><td>

Record-watcher processor is not flood-mitigation eligible on AWA instances, so noisy channels can delay Agent Inbox

</td><td>

On instances with AWA installed, a single high-volume channel, such as a scheduled job updating every record in a table, can flood AMB and delay AWA and other deliveries. This causes Agent Inbox delays. AMB has flood mitigation for this, and it's on by default, but no processor is eligible for it on a base instance, so it doesn't protect these instances.

</td><td>

1.  On an instance with AWA installed, check com.glide.amb.flood \_mitigation.processor\_ids.

Observe that it's empty.

2.  Run a high-volume update on a table, such as a job updating every record, while agents are active.

 Observe that AWA and Agent Inbox deliveries delayed, with no flood mitigation applied to the record-watcher processor.

</td></tr><tr><td>

Authentication Factors

 PRB2137945

</td><td>

There's high semaphore queue depth on nodes although there are free available sempahores

</td><td>

Sometimes, users report slowness for their user sessions due to high semaphore queue depth on the default queue although there were free available semaphores on the node during the same time. This is a scenario where all 16 default semaphores were free in the same snapshot, so the instance capacity isn't the cause. The user session most likely kept a session sync slot from a request that had already finished.

</td><td>

 

</td></tr><tr><td>

Authentication

 PRB2084357

</td><td>

The **View Identity Center** button on the User Profile page doesn't open the Identity Center page for non-admin users

</td><td>

On the User Profile page, selecting the **View Identity Center** button doesn't open the Identity Center page for non-admin users. The link displays correctly, but the user stays on the User Profile page with no error message. Admin users aren't affected.

</td><td>

1.  Log in to the instance as a non-admin user.
2.  Select the logged-in user's display name in the top navigation bar.
3.  Select **Profile** from the drop-down list.
4.  On the 'User Profile' page, select the **View Identity Center** button.

 Expected behavior: Selecting **View Identity Center** opens the 'Identity Center' page.

 Actual behavior: The 'Identity Center' page doesn't open, and the user stays on the 'User Profile' page with no navigation or error message.

</td></tr><tr><td>

Authentication

 PRB2112888

</td><td>

Guest session expires after 30 minutes

</td><td>

The conversation has an error that the user isn't authorized.

</td><td>

1.  In incognito mode, navigate to /CSP.
2.  Start a conversation.
3.  Intermittently send a message in the conversation for 30 minutes \(for example, every five minutes\).

 Expected behavior: An active guest session doesn't expire.

 Actual behavior: After 30 minutes, the conversation has an error that the user isn't authorized.

</td></tr><tr><td>

Automated Test Framework \(ATF\)

 PRB2080630

</td><td>

Automated Test Framework \(ATF\) code coverage processing job consumes all scheduled workers

</td><td>

When a large volume of ATF test suites runs concurrently and creates millions of sys\_atf\_code\_coverage records, the ATFCodeCoverage ProcessingJob job gradually occupies every scheduled worker. Other scheduled jobs can't run while the scheduler is consumed.

</td><td>

Run a large volume of ATF test suites concurrently, creating millions of sys\_atf\_code\_coverage records.

 Observe that over time, the scheduler becomes completely consumed by ATFCodeCoverageProcessingJob.

</td></tr><tr><td>

Automated Test Framework \(ATF\)

 PRB2116134

</td><td>

Table names are truncated in sys\_atf\_code\_coverage

</td><td>

There's a NullPointerException and the job dies not processing records

</td><td>

1.  Add a table name to sys\_atf\_code\_coverage \(or run a test that uses a script table with a table name over 40 characters\).
2.  Execute ATFCodeCoverageProcessingJob as a sys\_trigger.

 Expected behavior: The code coverage record is processed.

 Actual behavior: There's a NullPointerException and the job does not finish processing records.

</td></tr><tr><td>

Base Asset Management

 PRB2112124

 [KB3239254](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239254)

</td><td>

A model category update fails with 'Invalid 'Install base item class' selected' when the current application is in global

</td><td>

On Australia and later, the class drop-down lists on model category only display classes from the application currently being worked in. Classes from other applications don't appear, or can't be saved.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Basic Authentication

 PRB2108746

</td><td>

Basic Authentication restriction gate increments sys\_user.failed\_attempts and can lock out users with valid credentials

</td><td>

When SNCRestrictBasic AuthUserAuthentication Gate.isAllowed\(\) denies a Basic Auth API call, the platform treats the denial as an invalid password. It fires the login.failed event, and the 'SNC User Lockout Check with Auto Unlock' script action increments sys\_user.failed\_attempts. After glide.user.max \_unlock\_attempts denials \(default five, so lockout happens on the sixth\), the user gets locked\_out = true. The gate only runs after the password \(and MFA\) check has succeeded, so every increment comes from a request with valid credentials that was blocked by policy. The affected users are interactive \(Normal / LDAP\) users, so they also get locked out of the UI. When enforcement turns on, any leftover integration, script, or tool still using an interactive user's credentials will lock that user out of the UI after a few calls, potentially for many users at once on the enforcement date. There's misleading audit and security telemetry: failures are recorded as INVALID\_PASSWORD and each denial produces two failure events, which can trigger brute-force or credential-stuffing alerts for requests with valid credentials. There's inconsistent with Auth Policy denials, which already avoid loginFailed\(\).

</td><td>

 

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2073519

</td><td>

The choice type field breaks in the Native UI of HR template

</td><td>

When the user creates a custom field on the HR Case table, the field shows in the sn\_hr\_core\_ case\_total\_rewards table records as expected. However, in the Native UI of the HR template, the field appears broken.

</td><td>

1.  Log in to an instance.
2.  Open the sys\_dictionary table.
3.  Search for a choice type field in the column table.
4.  Navigate to sn\_hr\_core\_template.
5.  Select an HR template.
6.  Remain in new UI.
7.  Select **Add Field**.
8.  Search for the same choice type field.

 Observe that the field appears broken. The same field appears as expected in the classic UI.

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2144840

</td><td>

Global script includes HRRAGUtils / HRRAGUtilsSNC are required by the HR case resolution pipeline

</td><td>

The HR case resolution pipeline calls global.HRRAGUtils to impersonate the user whose KB access is checked. Scoped apps can't use GlideImpersonate, so the helper must live in the global scope. It's not checked in anywhere, so resolve\(\) and retrieve\(\) fail at the impersonation step on any instance that doesn't already have it.

</td><td>

 

</td></tr><tr><td>

Change Management

 PRB2101966

</td><td>

There's a 'Corrupted flow - This flow can't be opened. Select another history entry to view or restore' message when opening the 'Change Lockdown - Request Approval' flow

</td><td>

After upgrade tests, it's confirmed that the issue is caused by sys\_flow\_state\_listener entries in the XML files.

</td><td>

 

</td></tr><tr><td>

Change Management

 PRB2115891

</td><td>

Base instance record is shipped with a hand-typed sequential sys\_id that collides on upgrade, so the UI policy action is never applied

</td><td>

The record is com.snc.change\_ management.lockdown &gt; sys\_ui\_policy\_action, and it carries the hand-typed sys\_id 4c5d6e7f8a9b0c1d2 e3f4a5b6c7d8e9f. INSERT INTO sys\_metadata fails with a PRIMARY-key duplicate and the file is skipped. The UI policy action doesn't exist on the instance after upgrade. Since the colliding row is a different sys\_class\_name, the loader can't fall back to UPDATE; the record is simply absent. The behavior the lockdown UI policy action was meant to enforce on the change form is silently missing.

</td><td>

1.  Open an instance whose sys\_metadata already holds 4c5d6e7f8a9b0c1d2 e3f4a5b6c7d8e9f for another record type.
2.  Upgrade to a build shipping com.snc.change\_management .lockdown/update/ sys\_ui\_policy\_action\_ 4c5d6e7f8a9b0c1d2 e3f4a5b6c7d8e9f.xml.
3.  Grep the db-upgrade log for 'Duplicate entry '4c5d6e7f8a9b0c1d2 e3f4a5b6c7d8e9f''.

Observe that the INSERT fails and the file is skipped.

4.  Query sys\_ui\_policy\_action by sys\_id.

 Observe that no such row exists.

</td></tr><tr><td>

Client Scripts

 PRB2141063

</td><td>

Migrate notification\_follow\_widget \(Jelly Form\) in Glide

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2141064

</td><td>

Migrate 'Edit' personal filters

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2141066

</td><td>

Migrate 'Preview' email

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Cloud Encryption

 PRB2087320

</td><td>

Uncaught exceptions in a post-clone cleanup script can leave the target instance in an inconsistent state

</td><td>

After a clone, the dare\_key\_metadata table on the target instance can contain records copied from the source instance, even though the table is excluded from cloning. These records cause hash-based message authentication code \(HMAC\) key mismatch exceptions when the post-clone cleanup script that creates the key metadata entry runs. The exception isn't caught, so the remaining post-clone cleanup scripts don't run, and the target instance is left in an inconsistent state.

</td><td>

1.  Create the com.glide.dare\_ key\_mgmt.is\_dev system property and set it to 'true'.
2.  Provision an instance with the Cloud Encryption plugin installed.

Notice that the dare\_key\_metadata table contains one record.

3.  Export the XML record for this key.
4.  In the exported XML, update the sys\_id, key\_alias, db\_instance, and file name.
5.  Import the modified XML into the instance.
6.  Run the script portion of the clone\_cleanup\_script\_&lt;sys\_id&gt;.xml post-clone cleanup script.

 Observe that uncaught HMAC exceptions are thrown.

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2072350

</td><td>

Create additional fields and view for Dynamic IRE comparison enhancements

</td><td>

Currently the list and form view for the cmdb\_ire\_output \_comparison\_item table is too noisy and hides the important details. Additional columns should surface the important information in a meaningful manner that can be digested by the user.

</td><td>

 

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2080702

</td><td>

Sys\_object\_source correlated CI's should be ignored for a time period

</td><td>

 

</td><td>

1.  Execute static IRE.
2.  Establish a compressed CI with a source native key.
3.  Enable and execute dynamic IRE.

 Observe that the previous sys\_object\_source is still being used to compress the CI.

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2140076

 [KB3234619](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234619)

</td><td>

An upgrade can stall in the fix script sys\_script\_fix\_ 63fb4f7d47c74310 78d1f43c736d43c2 on instances with a large sys\_audit

</td><td>

Some upgrades may take a long time when processing CMDB identification comparison records. On instances that have IRE comparison data \(created when static vs. dynamic identification comparison is enabled\), the upgrade may appear stuck. This is most likely when the audit history is large. During the upgrade, a CMDB fix script fills in new display fields on existing comparison records. On instances with large audit history for the related configuration items, this step can run for many hours or days and delay the upgrade.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Code Signing

 PRB2088648

</td><td>

UI Actions are failing after upgrade to Australia

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Code Signing

 PRB2107923

</td><td>

Sys\_restricted\_caller\_access records aren't code signed in continuous integration \(CI\) builds

</td><td>

Restricted caller access \(RCA\) records in an app aren't code signed during the build, so the app artifact contains no Key Management Framework \(KMF\) signature records for them. As a result, generated RCA records are created in the 'Requested' state, which blocks access to the cross-scope privileges they define.

</td><td>

 

</td></tr><tr><td>

Code Signing

 PRB2127736

</td><td>

Caller Restriction blocks an allowed caller of NotificationsEmail AgentsUtils, so the email 'Intent to Action' creates no execution plan

</td><td>

An inbound email processed by 'Trigger Intent to Action' should create an sn\_aia\_execution\_plan record. Instead, the cross-scope call from sn\_notif\_agents. IntentToActionUtils to global.Notifications EmailAgentsUtils is denied, so no execution plan is created.

</td><td>

1.  Log in to a Brazil instance.
2.  Try to trigger the 'Intent to Action' inbound action.

 Observe that the execution plan isn't created.

</td></tr><tr><td>

Column Level Encryption Enterprise

 PRB2090327

</td><td>

Encryption option for attachments doesn't appear in Service Portal

</td><td>

When the Field Encryption Starter \(com.glide.field .encryption.starter\) plugin is not installed, the option to choose an encryption module doesn't appear when uploading an attachment on Service Portal.

</td><td>

1.  Provision an instance with 'Key Management Framework &amp; Column Level Encryption' installed, but not the Field Encryption Starter plugin.
2.  Configure Module Access policies for certain roles to encrypt.
3.  Navigate to /sp portal.
4.  Open a catalog item.
5.  Select the **Attachments** icon.

 Observe that the modal to select the encryption module doesn't appear.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB1995308

 [KB2935998](https://hi.service-now.com/kb_view.do?sysparm_article=KB2935998)

</td><td>

There's a CDSM sync issue between Hardware Asset and CI

</td><td>

When a CI's life-cycle stage and status are explicitly set \(for example, Deploy / Test\), those values are unexpectedly overwritten after the CI is synchronized with its associated hardware asset. The overwritten values reflect a different life-cycle stage \(for example, Inventory / Available\) that does not match what was originally configured on the CI.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2082455

</td><td>

Updates in cmdb\_multisource\_data bypass the statement batcher and defeat db\_in\_place\_update

</td><td>

On a large mixed-workload performance instance, a single update against cmdb\_multisource\_data executed 84,090,689 times in a 13.95-hour window \(1,674/sec sustained\) and is believed to be the instance's largest single generator of WAL, contributing to read-replica lag. Two independent problems make each of these writes far more expensive than it needs to be. First, the write is not eligible for the in-place update optimization. Second, the write never enters the statement batcher. Measured impact in the 13.95h window: ~2.2 database backends continuously executing this statement plus ~1.8 backends parked waiting on the application between round trips; estimated ~100 GB of WAL excluding full-page images. Approximately 93% of observed consecutive updates to the same row changed nothing but last\_discovered, so the large majority of this write volume carries no new information.

</td><td>

 

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2114011

</td><td>

A de-duplication task changes to a 'complete' state even when a related items merge fails

</td><td>

retVal is overridden with the last row inside RelatedItemMerger. This can cause the code to think all related items are successfully merged \(even if the ones in between fail, and the last one succeeds\).

</td><td>

1.  Create two servers with the same serial number ABC123 and names 'Server A' \(kept\) and 'Server B' \(duplicate\).
2.  Create a de-duplication task containing both servers.
3.  Create incidents with Configuration Item = Server B, with one incident with the short description 'FAIL' and three incidents with the short description 'OK'.
4.  Create a 'before update' business rule on the incident with the condition that the short description is 'FAIL' and set the script: as current.setAbortAction\(true\);.
5.  Check that reconcile\_duplicate\_ related\_table\_config has no row for the incident with 'ignore errors' on.
6.  Remediate the task.
7.  Select **Server A** for the main CI.
8.  In related items, select only **incidents**.
9.  For the duplicate action, select **Delete.**

 Expected behavior: The FAIL incident still points to Server B. The work notes report a related-items merge error. The delete is aborted, so Server B still exists. The task ends in closed-pending / complete-with-error.

 Actual behavior: The work notes say 'Successfully merged related items'. Server B is deleted. The FAIL incident points to a CI that no longer exists. The task closes as complete.

</td></tr><tr><td>

Continuous Integration/Continuous Delivery \(CI/CD\) API

 PRB2029777

</td><td>

The CICD apply\_changes V2 endpoint defaults auto\_upgrade\_ base\_app=true, causing 60 minute deploys for App Customization scopes

</td><td>

The Apply Remote Changes operation behaves differently depending on how it is invoked. When it's invoked from the ServiceNow UI \('Apply Remote Changes' / 'Pull latest changes from repo'\), it completes in a few minutes. When it's invoked from the orphaned marketplace GitHub Action 'ServiceNow/sncicd-apply-changes@2.0.0', which calls /api/sn\_cicd/sc/apply\_changes, it takes approximately 60 minutes for the same app, same branch, and same instance. For App Customizations of large Store apps \(for example, Customer Service Management\), this manifests as every CICD pipeline deploy being slowed by 30 minutes of base instance dictionary upgrade, plus 30 minutes of customized-scope dictionary upgrade. This occurs even when the git commit contains zero dictionary changes.

</td><td>

Prerequisites:

 -   An App Customization \(sys\_app\_customization\) of any heavy Store app \(CSM, ITSM, HRSD, and so on\) linked to a remote git repository.
-   The App Customization's vendor\_app\_version aligned with the installedsys\_store\_app version \(so the validator doesn't fail\).
-   User account has sn\_cicd.sys \_ci\_automation role.

 Scenario 1:

 1.  Open Studio for the app.
2.  Navigate to the **Source Control menu** &gt; **Apply Remote Changes**.
3.  Select the branch.

 Observe that it completes in two to five minutes. The base instance scope dictionary upgrade phase doesn't fire in sys\_execution\_tracker.

 Scenario 2:

 1.  Trigger POST https://&lt;instance&gt;.service-now.com /api/sn\_cicd/sc/apply\_changes ?app\_sys\_id=&lt;sysid&gt;&amp; branch\_name=anch&gt; \(no body, no auto\_upgrade\_base\_app parameter\).
2.  Poll /api/sn\_cicd/progress/&lt;id&gt; until the status reaches terminal state.

 Observe that ApplyChangesVCSHandler initialized log line carries fAutoUpgradeBaseApp=true. There are two DictionaryLoader Upgrading lines for the base app dictionary table \(for example, sn\_customerservice\_case.xml\), each consuming around 30 minutes in base instance scope and customized scope. The process takes 60 minutes, regardless of commit size.

</td></tr><tr><td>

Contract Management

 PRB2097009

 [KB3222919](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222919)

</td><td>

Missing field-level write ACLs on ast\_contract\_ instance.ast\_contract and ast\_contract\_ instance.ci\_item block non-admin users from adding CIs to contracts via Asset Workspace

</td><td>

When a non‑admin user \(for example, a user with the contract\_manager role\) tries to add a CI to the 'Assets Covered' related list of a contract in Asset Workspace, a 'Successfully added x items to the list' message displays, but no CI\(s\) are add\(ed\) to the list. This behavior is caused by missing field‑level write ACLs on the **Ast\_contract\_instance.ast\_contract** and **Ast\_contract\_instance.ci\_item** fields, which are now enforced by the platform's security checks.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Contract Management

 PRB2124576

 [KB3237459](https://hi.service-now.com/kb_view.do?sysparm_article=KB3237459)

</td><td>

The 'Save' on a 'Contract' form inflates currency values by 100

</td><td>

Users may experience an issue on the 'Contract' form in Contract Management. When a user's language and region use a comma as the decimal separator \(for example, German-Austria or Portuguese-Brazil\), the payment amount, tax cost and total cost can be multiplied by 100 after the contract is saved. For example, 1.234,50 can become 123.450,00. This can lead to incorrect contract values.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

CRM Escalation Framework

 PRB2115153

</td><td>

EscalationAjax returns account team members and active escalation IDs without a record-level access check

</td><td>

In EscalationAjax, the client-callable methods getAccountTeamMembers and getCurrentActiveEscalation only check a role, then query with a plain GlideRecord. A user can get the team members of an account, or the escalation sys\_id of a case, that they can't read.

</td><td>

1.  Log in as a user with only sn\_customerservice .escalation\_requester.
2.  Open any classic page \(for example, sn\_customerservice \_escalation\_list.do\).
3.  To check that the user can't read an account, open customer\_account.do? sys\_id=&lt;account&gt; or /api/now/table/ customer\_account/&lt;account&gt;.

Observe that it can't be found.

4.  In the browser console, run the getAccountTeamMembers method.
5.  Repeat as a user with only sn\_customerservice. deescalation\_requester, with sysparm\_name=get CurrentActiveEscalation and a case sys\_id.

 Observe that the call returns the account's team member sys\_ids and the case's active escalation ID, although the user can't read either record. No data should be returned for records the user can't read.

</td></tr><tr><td>

Customer Access Management

 PRB2114817

</td><td>

Consumers with no consumer profile \(no csm\_consumer row\) can read an unrelated B2B case through the case related-party check

</td><td>

A user with the roles sn\_customerservice.consumer and sn\_customerservice.case \_authorized\_consumer, but no csm\_consumer profile, can read a B2B case they aren't related to. A user can have this configuration after a failed import, a deleted profile, or a manual user setup.

</td><td>

 

</td></tr><tr><td>

Customer Service Management

 PRB2150650

</td><td>

Sys\_id should be added to app-customer service

</td><td>

Sys\_user\_role has an empty value or points at the wrong role.

</td><td>

1.  Rebuild and reinstall the customer service app.
2.  On the instance, open sys\_security\_acl\_role.
3.  Check if the sys\_user\_role points at the correct role.

 Observe that there's an empty value or it points at the wrong role.

</td></tr><tr><td>

Customer Service Management Workspace

 PRB2120086

</td><td>

The **Summarize** icon is missing on the work order task page in the CSM/FSM Configurable Workspace

</td><td>

On a work order task opened in the CSM/FSM Configurable Workspace, the **Summarize** icon isn't visible to the wm\_agent user. For admin, 'Case insights' appears where the **Summarize** icon should be.

</td><td>

1.  Make sure the WOT summarization skill is active and displayed on the work order task page.
2.  Log in as a user with the wm\_agent role.
3.  Open a work order task in the CSM/FSM Configurable Workspace.

Notice that the **Summarize** icon isn't shown.

4.  Log in as an admin.
5.  Open the same work order task.

 Expected behavior: The **Summarize** icon is shown.

 Actual behavior: 'Case insights' appears instead of the **Summarize** icon.

</td></tr><tr><td>

Customer Service Management Workspace

 PRB2145416

</td><td>

Update the Customer Central version in Customer Service Management Workspace for true-up

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Customer Success Management

 PRB2106197

</td><td>

The **Save details** UI action doesn't trigger any alerts or info messages

</td><td>

 

</td><td>

1.  Create an onboarding case with the sn\_acct\_lc.agent role.
2.  Complete the steps until testing and training phase.
3.  Navigate to first activity in testing and training phase \(Go-Live Change Request\).

 Observe that when trying to change the stage to assess it, this requires the assignment group to not be empty, but the field is not visible in the activity form. Instead, it's present after opening the record. After the state change, there is no info message to show the state change was successful.

</td></tr><tr><td>

Database Persistence - Data Access

 PRB2090279

</td><td>

Live Connect \(JDBC\) doesn't work with Data Interface tables

</td><td>

The following error appears: 'Error: value already present: from$\_x\_snc\_travel\_ins\_0100 \[Code: 0, SQL State: \]'.

</td><td>

1.  Use a commodity JDBC client software \(for example, DBVisualizer\).
2.  Configure DBVisualizer to use the Live Connect JDBC driver to connect to a test instance.
3.  Make sure the instance has a service account with username/password and IP allowlisting for the connection.
4.  Configure ACL for the table for Live Connect for the service account.
5.  Navigate to a Data Interface table with one record.
6.  From DBVisualizer, issue a query: 'select \* from x\_snc\_travel\_ins \_0\_brandnewinterface'.

 Observe the following error: 'Error: value already present: from$\_x\_snc\_travel\_ins\_0100 \[Code: 0, SQL State: \]'. Instead, one record should be returned.

</td></tr><tr><td>

Database Persistence - Data Management

 PRB2051706

</td><td>

The sys\_service\_endpoint\_attribute exclusion rule is in the incorrect package

</td><td>

The sys\_service\_endpoint\_attribute clone exclusion record is in the s3\_standard package.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Graph

 PRB2126660

 [KB3233450](https://hi.service-now.com/kb_view.do?sysparm_article=KB3233450)

</td><td>

CMDB Query Builder V2 returns incomplete results for multiple 'Class is a' conditions joined by an 'OR'

</td><td>

When a node filter contains multiple 'Class is a' \(INSTANCEOF\) conditions joined by an 'OR', Query Builder V2 generates a query containing only the first branch. The remaining branches are silently dropped, resulting in incomplete results.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Data Discovery

 PRB2118566

</td><td>

The multi-select drop-down list for columns automatically closes and doesn't filter

</td><td>

The list shouldn't automatically close when an entry is selected. Also, it should filter results based on search term.

</td><td>

1.  Navigate to **All** &gt; **Data Discovery** &gt; **Policy**.
2.  In the multi-select drop-down list for columns, select an entry.

Observe that the list automatically closes.

3.  Search for a column.

 Observe that the list isn't filtered and the matching entry is just highlighted. The user needs to scroll the whole list to check where the entry is highlighted.

</td></tr><tr><td>

Data Discovery

 PRB2118620

</td><td>

The child table list doesn't refresh after a table is added or removed

</td><td>

The added or removed table isn't reflected. The user needs to manually refresh the list or page to view the child tables.

</td><td>

1.  Navigate to **All** &gt; **Data Discovery** &gt; **Granular configurations**.
2.  Create a configuration.
3.  Add or remove a child table.

 Observe that the child table list isn't auto refreshed.

</td></tr><tr><td>

Data Discovery

 PRB2144794

</td><td>

Component property metadata has the 'translatable: true' flag for nine strings that are marked as JSON\_LITERAL at the macroponent level

</td><td>

This issue affects the macroponents 'Default', 'Discovery findings', 'Discovery graph default', 'Overview Default', 'Record default', and 'Test data pattern button'.

</td><td>

1.  Provision an instance with sn\_data\_discovery installed.
2.  Open the macroponents.

 Observe that the type is JSON\_LITERAL and not TRANSLATION\_LITERAL. According to component metadata, these values should be translatable.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2076727

</td><td>

Users can't create a tokenization policy in an application scope other than global

</td><td>

The classified check on tokenization policy is too strict; it doesn't permit creating a tokenization policy on any classified field. Also, the dictionary attribute 'allow\_public=true' is not correctly set, causing a failure to insert asset to asset table.

</td><td>

Scenario 1:

 1.  As an admin, switch to a scope like AI Control Tower - Observability.
2.  Classify field 'sn\_ai\_observe\_ai\_p' &gt; 'otel\_id' to a data-class.
3.  Attempt to create a tokenization policy on the same table.

 Expected behavior: The user is allowed to select the column for tokenization.

 Actual behavior: The user is not allowed to select the column for tokenization

 Scenario 2

 1.  As an admin, switch to a scope like AI Control Tower - Observability.
2.  Select target tables, such as 'sn\_ai\_observe\_ai\_p'.
3.  Create a tokenization policy.
4.  Activate or publish it.

 Expected behavior: The tokenization policy is created and published. The generated assets are created accurately \('dp\_generated\_assets\_m2m'\).

 Actual behavior: Observe the error 'Failed to create tokenization assets'.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2079238

</td><td>

Now Assist and Data Kit anonymization fails

</td><td>

Now Assist and Data Kit anonymization fails because of empty data pattern in the 'advanced' policy. This is caused if there's an app compatible with multiple platform versions and policy xmls refer to an outdated 'Data pattern' table.

</td><td>

An app ships an XML with an outdated 'Data pattern' table.

 Observe that the existing fix script fails to fix such data pattern on those app upgrade.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2114151

</td><td>

DataPrivacyAPI channel calls using Named Entity Recognition \(NER\) patterns fail when the 'include mapping' flag is set to true

</td><td>

For NER processing, regex masked data is sent for scanning. However, when the response is evaluated and the substring match is performed on NER output, instead of using regex masked data, it uses original input, which is a shorter length if 'includeMappings: true' is requested in the API call.

</td><td>

 

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2156266

</td><td>

A licensing check for using Named Entity Recognition \(NER\) with Now Assist isn't working due to a code issue

</td><td>

The licensing check for using NER with Now Assist isn't working because of a code issue, so the license check doesn't correctly gate NER usage with Now Assist.

</td><td>

1.  Navigate to the classic UI, Privacy, Advanced Configuration.
2.  Try to add an NER data pattern.

 Expected behavior: Adding NER shouldn't work without the required license.

 Actual behavior: The licensing check isn't working due to a code issue, so the NER pattern can be added.

</td></tr><tr><td>

Data Privacy

 PRB2097922

</td><td>

Users with the role data\_discovery\_admin role can't see the **Delete** button on data pattern on UIB

</td><td>

Users can access the button with the sn\_data\_discovery .data\_discovery\_admin role.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2105593

</td><td>

Users with the now\_assist\_data \_privacy\_admin role can't create or edit policies

</td><td>

 

</td><td>

1.  Log in as a user with the role now\_assist\_data \_privacy\_admin.
2.  Try to create a policy \(or edit an existing Now Assist policy\).

 Observe that the user can't create or edit the policy.

</td></tr><tr><td>

Data Privacy

 PRB2118633

</td><td>

The multi-select drop-down list for child tables automatically closes and doesn't filter

</td><td>

The list shouldn't automatically close when an entry is selected. Also, it should filter results based on search term.

</td><td>

1.  Navigate to **All** &gt; **Data Privacy** &gt; **Anonymization** &gt; **New policy** &gt; **Data class policy \(or Real-time policy\)**.
2.  In the multi-select drop-down list for child tables, select an entry.

Observe that the list automatically closes.

3.  Search for a column.

 Observe that the list isn't filtered and the matching entry is just highlighted. The user needs to scroll the whole list to check where the entry is highlighted.

</td></tr><tr><td>

Data Privacy

 PRB2118709

</td><td>

Table column is updated in the dp\_real\_time\_technique table for the tokenization policy

</td><td>

The user can modify the tokenization policy config, and it makes the data inconsistent on privacy tables. For the same policy, the config table and the dp\_real\_time\_technique table can show different data.

</td><td>

1.  Edit an active policy.
2.  Remove the current table and column selected.
3.  Add a different pair.
4.  Save.

 Observe that it throws an error that says for active policy, removal is not supported. However, the dp\_real\_time\_technique table, which stores the child table info, is updated. It removed the existing entry and added the new entry.

</td></tr><tr><td>

Data Privacy

 PRB2118718

</td><td>

There are various cosmetic issues and UI/button action issues in the tokenization UX

</td><td>

These issues affect the UI on select child tables, the 'Data pattern' page, the **Export** button, the 'Policy configuration' link, the tokenization policy creation page, and more.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2118748

</td><td>

Triggering de-tokenization jobs isn't allowed for privacy admins, but they're allowed to create the record

</td><td>

After deactivating a policy, a dp\_job record is created for the de-tokenization job. Users with the dp\_admin role can create and deactivate the policy, but they can't trigger the job to de-tokenize the data.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2124794

</td><td>

A truncated sys\_ux\_client\_script update file in sn\_dp\_store\_app 9.1.1 is skipped during upgrade

</td><td>

The sn\_dp\_store\_app application ships a truncated update file for a sys\_ux\_client\_script record, and XML parsers report 'Premature end of file' for it. During an upgrade, the file is logged as 'Invalid update content' and skipped, so its record isn't created.

</td><td>

 

</td></tr><tr><td>

Data Privacy

 PRB2129622

</td><td>

Channel-based real-time anonymization \(RTA\) policies can't be published in the Data Privacy store app

</td><td>

When a channel admin publishes a channel-based RTA policy in the Data Privacy store app, the policy isn't published and the error 'Alert level: critical. There is already another active record with the same data channel' appears.

</td><td>

1.  Provision an instance with the Data Privacy family plugin and store app installed.
2.  Log in as a channel admin user.
3.  Navigate to **All** &gt; **Data Privacy** &gt; **Anonymization**.
4.  Create a channel-based RTA policy for the 'data kit' channel.
5.  Select **Publish**.

 Observe that the error 'Alert level: critical. There is already another active record with the same data channel' appears.

</td></tr><tr><td>

Data Privacy

 PRB2144719

</td><td>

Component property metadata has the 'translatable: true' flag for 16 strings that are marked as JSON\_LITERAL at the macroponent level

</td><td>

This issue affects the macroponents 'Alert &amp; Blocking drill down', 'Anonymization drill down', 'BlankPage', 'Default', and 'Home default'.

</td><td>

1.  Provision an instance with sn\_dp\_store\_app installed.
2.  Open the macroponents.

 Observe that the type is JSON\_LITERAL and not TRANSLATION\_LITERAL. According to component metadata, these values should be translatable.

</td></tr><tr><td>

Demand Management

 PRB2124753

 [KB3234775](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234775)

</td><td>

An error is during every update/delete operation on dmn\_demand records

</td><td>

The error message: 'Conditon 'Condition: \(!GlidePluginManager .isActive\('sn\_align\_ws'\) \|\| !new sn\_align\_ws.Demand SmartAssessmentUtils\(\). isSmartAssessmentApplicable \(current.getUniqueValue\(\)\)\); Filter Condition: stateVALCHANGES^ state=-4^EQ' in business rule 'Populate Metric Results' on dmn\_demand: MM\_ZurichDemandTest2 evaluated to null; skipping business rule'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Demand Management

 PRB2139234

</td><td>

Installing SPM Enterprise-Wide Deployment prior to com.snc.demand\_core results in an unexpected table definition for dmn\_demand table

</td><td>

SPM Enterprise-Wide Deployment \(sn\_spm\_ewd\) may be installed as a dependency of Project Workspace \(sn\_pw\).

</td><td>

1.  Open an instance where com.snc.demand\_core is not installed.
2.  Update Project Workspace \(sn\_pw\).
3.  Review the table dmn\_demand.

 Observe the unexpected table definition.

</td></tr><tr><td>

Developer Sandboxes

 PRB2113436

 [KB3230887](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230887)

</td><td>

Dev Sandbox \(DSB\) startup page pre-render causes an OutOfMemoryError during node boot, and the instance enters a restart loop

</td><td>

Dev Sandbox nodes may fail to start normally on certain builds. Affected nodes repeatedly run out of memory during startup, with errors such as 'java.lang.OutOfMemoryError: GC overhead limit exceeded' in the node logs. The error occurs when the DSB pre‑render hook renders the default 'sys\_script' page at startup, which triggers an unbounded catalog query that loads millions of rows into memory. The node may restart repeatedly, take several minutes to complete booting, and may perform poorly or become unavailable.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Digital Signature Bundle

 PRB2148240

</td><td>

Digital signature apps need to be recertified

</td><td>

The digital-signature-api app is not certified for Brazil, which causes issues on the application manager.

</td><td>

 

</td></tr><tr><td>

Digital Signature Bundle

 PRB2148323

</td><td>

The last character of long-typed signatures is clipped in generated PNGs

</td><td>

The generated PNG partially clips the final character at the right image boundary, although the complete text is present in the input.

</td><td>

1.  Open a page containing the standard sn-digital-signature component.
2.  Select **Type Signature**.
3.  Enter 'Doe, John \(Example Department Name\)'.
4.  Submit the signature.
5.  Capture the component's DIGITAL\_SIGNATURE\#SIGNED event.
6.  Copy payload.encodedSignature.

Observe that it contains a PNG data URL beginning with 'data:image/ png;base64,'.

7.  Open any open source signature generation site.
8.  Paste the value without the 'data:image/ png;base64,' prefix.
9.  Apply **From Base64** &gt; **Render Image**.
10. Inspect the rendered image.

 Expected behavior: The generated PNG contains the complete typed signature, including cursive glyph overhang, without clipping the final character.

 Actual behavior: The generated PNG partially clips the final character at the right image boundary, although the complete text is present in the input. In this case, the closing parenthesis at the right edge is partially clipped.

</td></tr><tr><td>

Discovery

 PRB2115820

</td><td>

Out of memory error is caused by Error Framework calling ScriptEvaluate. evaluateString\(\)

</td><td>

Starting in Australia, there's an Error Framework feature that handles Discovery Errors. This feature generates dynamic scripts and calls platform API ScriptEvaluate. evaluateString\(\) to execute the script. The call caches the script, and when called too many times, leads to cache explosion. This can cause high memory consumption and an eventual out of memory error.

</td><td>

1.  On an Australia instance, run tens of thousands of Discovery.
2.  Make sure sensor processing fails, which invokes the error framework.
3.  Monitor the processing node for increased memory consumption.

 Observe the out of memory error.

</td></tr><tr><td>

Document Viewer

 PRB2139823

</td><td>

A document viewer component says 'File doesn't exist' even when an attachment with a valid sys\_id is present

</td><td>

 

</td><td>

1.  Create a UI Builder page in a workspace.
2.  Add the document display component to the page.
3.  Create a data broker that return an attachment sys\_id.
4.  Bind the attachment sys\_id from the output of the data broker to the 'Attachment sys\_id' property in the document display component.
5.  Render the page at run time.

 Notice that the error 'The file does not exist' is displayed.

</td></tr><tr><td>

Email Notifications

 PRB1959387

</td><td>

In Service Operations Workspace, an error appears when sending a communication email

</td><td>

The user intermittently encounters 'An unexpected problem has occurred. Contact your administrator for help' when attempting to send a communication email from the Service Operations Workspace.

</td><td>

1.  Open an existing incident in Service Operations Workspace.
2.  Select the 'Communicate' tab.
3.  Compose an email from communication plans.
4.  Select **Send**.

 Observe that sometimes the email is sent successfully and sometimes it throws an error.

</td></tr><tr><td>

Email Notifications

 PRB2078163

</td><td>

CreateDraftFromTarget RecordAndGetConfig throws read\_failure when the email template's configured table doesn't match an extended target table

</td><td>

The manager-email flow passes templateId = the configured managerEmailTemplateId app property, while parentTable is the case's actual table. EmailDraftMutation.validate TemplateAndTargetTable does a plain string equality check with no table-inheritance awareness, so it throws read\_failure whenever the template's table differs from the target's extended table.

</td><td>

1.  Provision an instance with HR Agent Workspace \(sn\_hr\_agent\_ws\) and a COE-extended HR case table installed.
2.  Open an HR case of that extended type where the subject person has a manager set with a valid email address.
3.  In the HR Agent Workspace, open the case's 'At a Glance' panel.
4.  Select the manager's name to open the popover.
5.  Select the manager's email.

 Expected behavior: A new draft email record page opens, pre-filled via the manager email template.

 Actual behavior: The UI shows a generic error banner instead of opening the draft. The browser console shows the GraphQL mutation createDraftFromTarget RecordAndGetConfig, returning: \{'errorType': 'DataFetchingException', 'message': 'read\_failure'\}.

</td></tr><tr><td>

Email Notifications

 PRB2113720

</td><td>

'Multiple Modules' attachment EFC isn't supported

</td><td>

When a table's attachment encryption uses Multiple Modules, the email client leaves its attachments exactly as they are. It doesn't decrypt or encrypt them, and it logs that multiple modules aren't supported. A single module works as expected.

</td><td>

1.  Provision an instance with the com.glide.field. encryption.enterprise plugin installed.
2.  Log in as an admin user.
3.  Elevate the role to security\_admin.
4.  Create a 'Field Encryption Module' \(sys\_kmf\_crypto\_module\).
5.  Complete the 'Crypto specification' and generate a key.
6.  Create a MAP to provide access to the admin role.
7.  Create an 'Encryption Field Configuration' \(sys\_platform\_ encryption\_configuration\) on the incident table, with Type=Attachment and Method=Multiple Modules.
8.  Navigate to Service Operations Workspace.
9.  Open an incident record.
10. Add an attachment to the incident record.
11. Check that it's encrypted.
12. Open the Seismic email client composer.
13. Add an attachment from the target record.
14. Send the email.

 Expected behavior: The end user receives a decrypted, readable attachment.

 Actual behavior: The end user receives an encrypted attachment.

</td></tr><tr><td>

Email Notifications

 PRB2128019

</td><td>

The **Preview Notification** button is broken in Brazil

</td><td>

The issue occurs when previewing simple email notifications containing only HTML tags and text, where the preview shows a message instead of the expected text. The problem is isolated to the preview function; actual email sending works correctly.

</td><td>

1.  Open a simple email notification such as 'Incident commented for ITIL'.
2.  Remove all content from Message HTML except the html tag and text.
3.  Select the **Preview Notification** button.
4.  Observe that the preview shows a message instead of the expected text, and that removing all 'style' tags from the HTML allows the preview to display correctly.

 Expected behavior: Preview shows the text content left in the Message HTML.

 Actual behavior: Preview shows a message instead of the text.

</td></tr><tr><td>

Employee Relations Case Management

 PRB2116492

</td><td>

Update HRBPResponsibilities references

</td><td>

The references in app-hr-employee-relations should use app-hrbp-hub instead.

</td><td>

 

</td></tr><tr><td>

Event Management

 PRB2060447

</td><td>

Intermittent JDBC error 'The column index is out of range' is caused by concurrent reuse of the shared QueryCondition instance

</td><td>

This issue occurs because of a race condition.

</td><td>

 

</td></tr><tr><td>

Feature Flag Platform

 PRB2150593

</td><td>

Store app feature flag declarations are missing from the declarations index, and a deleted Feature Flag Sync trigger is never recreated

</td><td>

For a store app with no UI content, a string or integer feature flag set back to its base value shows Rolling Out instead of Rolled Back. If the Feature Flag Sync record in sys\_trigger is deleted \(for example, by a script, clone, or restore\), it's never recreated. The instance then stops polling the central feature flag service, so it stops receiving new flag values, including flags the central service turns off.

</td><td>

 

</td></tr><tr><td>

Feature Flag Platform

 PRB2150595

</td><td>

User business rules and data policies on feature\_flag\_config can change, block, or undo a delivered flag value, including a kill

</td><td>

When the instance reads and saves flag values sent by the central feature flag service, everything a user has configured on the feature\_flag\_config table runs along with it: business rules, data policies and before-query business rules. Any of them can change a delivered value or stop it from landing. The table has a built-in guard that limits each kind of save to the fields it may change, but it doesn't catch the business rule cases; it treats every change made during the sync's save as the sync's own.

</td><td>

1.  Open an instance with feature flag code turned on \(glide.feature\_flag.enabled is true\) and a delivered Boolean flag whose value is true.
2.  Add a business rule on feature\_flag\_config: 'When before, Update checked, no condition, script: current.setValue\('value', 'true'\);'.
3.  Make the central feature flag service turn the flag off \(send false\).
4.  Run the sync: call FeatureFlagConfig. runSyncSoon\(\) from a background script \(or wait for the hourly poll\).
5.  Open the flag's row in feature\_flag\_config.

 Expected behavior: The value is false and the code reads false.

 Actual behavior: The value is still true and code still reads true, even though last\_synced\_on shows the delivery was saved.

</td></tr><tr><td>

Feature Flag Platform

 PRB2152536

</td><td>

Full-instance cache flushes clear feature\_flag\_cache and cause a surge of feature\_flag\_config database queries

</td><td>

A full-instance cache flush \(for example, opening cache.do, saving a sys\_properties record not marked ignore\_cache, or creating or deleting a table\) clears feature\_flag\_cache. Every thread reading a frequently used flag on every node then queries feature\_flag\_config at the same time, causing a cache stampede.

</td><td>

1.  Provision an instance with the glide.feature\_flag.enabled system property set to true at startup and at least one record in feature\_flag\_config.
2.  Check feature\_flag\_cache in the xmlstats cache metrics \([KB0550368](https://hi.service-now.com/kb_view.do?sysparm_article=KB0550368)\) on two nodes.

Notice that feature\_flag\_cache has entries.

3.  Flush all caches by opening cache.do or running gs.cacheFlush\(\) from a background script. \(Saving a sys\_properties record whose ignore\_cache is false, or creating or deleting a table, does the same.\)
4.  Check feature\_flag\_cache in the xmlstats cache metrics again on both nodes.

 Expected behavior: The feature\_flag\_cache keeps its entries. Only a change to a feature\_flag\_config record evicts that flag's entry, on every node.

 Actual behavior: The feature\_flag\_cache is empty on both nodes. The next read of each flag on each node queries feature\_flag\_config, and concurrent readers of the same flag each run that query.

</td></tr><tr><td>

Field Normalization

 PRB2022934

</td><td>

FieldNormalizationEngine allows re-entrant calls to Configurations.loadFromDB\(\) during GlideVar field initialization, causing excessive heap pressure and potential OOM

</td><td>

When a query runs on a table that has Field Normalization rules, loading the rules can repeatedly trigger itself on the same thread if transform records have GlideVar-typed fields. Each repeated load uses more memory, so a thread that already holds a large result set can fail with an OutOfMemoryError.

</td><td>

1.  Configure Field Normalization rules on a table \(for example, cmdb\_ci\).
2.  Ensure that transform records with GlideVar-typed fields exist.
3.  Query the table from a script that already holds a large amount of memory \(for example, a large result set stored in an array\).

 Observe that loading the Field Normalization rules repeatedly triggers itself, with each nested load using more memory, until the thread fails with an OutOfMemoryError.

</td></tr><tr><td>

Flow Engine

 PRB2011722

</td><td>

Stage status in the sc\_req\_item list view doesn't update correctly

</td><td>

In form view, the RITM **Stage** field has the stage 'subflow stage AFA', which is correct. However, the RITM list view still shows 'flow stage triage' as in progress and 'subflow stage AFA' as pending, which is incorrect. In flow/subflow execution details, the stage status is also shown incorrectly. Stage status in the list view comes from stage\_state table. In this case, the corresponding stage\_state record isn't updated correctly and still shows the flow stage as the one in progress.

</td><td>

 

</td></tr><tr><td>

Flow Engine

 PRB2082553

 [KB3234758](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234758)

</td><td>

A session isn't restored to the original session when an error occurs while a flow sets up its run-as session

</td><td>

When a flow runs as a different user \(for example, Proactive Case Auto Resolution\) and an error occurs while that session is set up, the original session isn't restored. In the logs, the error can appear as 'Attempted to add deny listed role: \[&lt;sys\_id&gt;\]'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Flow Engine

 PRB2121357

 [KB3239831](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239831)

</td><td>

Flow engine fails the flow with a unique-key violation on sys\_flow\_report\_value when a REST step inside nested loops returns a non-zero status that the flow is designed to tolerate

</td><td>

A REST step that returns 404 and is deliberately tolerated inside a For Each &gt; Do-until loop makes the engine insert the same row into sys\_flow\_report\_value twice. The unique index rejects it, the failed reporting write is treated as a flow error, and the whole flow fails.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

GlideLens

 PRB2142764

</td><td>

Turn on enhanced logging of API requests to the node log

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

GRC: Continuous Authorization and Monitoring

 PRB2121820

</td><td>

Authorization boundary fields are missing after an upgrade from Zurich to Australia 22.x.x app versions

</td><td>

This issue occurs after upgrading the instance from Zurich to Australia with the CAM WS plugin with true up version.

</td><td>

 

</td></tr><tr><td>

GRC Platform Plugins

 PRB2069711

</td><td>

Policy text imported from DOCX files in Compliance Workspace creates knowledge base \(KB\) articles that don't reflow on mobile devices

</td><td>

When policy text is imported from a DOCX file in Compliance Workspace, the generated KB article uses fixed-width awpage containers that hide overflowing content. On mobile devices, the content doesn't reflow to the screen width, so parts of it extend past the visible area and can't be accessed.

</td><td>

1.  Provision an instance with Compliance Workspace installed.
2.  Navigate to Compliance Workspace.
3.  Create a policy record.
4.  Navigate to the 'Policy Text' tab.
5.  Select **Import policy text**.
6.  Upload a DOCX file.
7.  Save the policy.
8.  Wait for the associated KB article to generate.
9.  Open the generated KB article.
10. Select the **&lt;&gt;** icon to open the article body source.

Notice that the generated HTML contains awpage containers styled to hide overflowing content.

11. Open the KB article in a mobile viewport \(for example, Samsung Galaxy S20 Ultra\).

 Expected behavior: Policy content generated from DOCX imports remains accessible on mobile devices, either through responsive rendering or supported scrolling.

 Actual behavior: The generated KB article uses fixed page dimensions and doesn't reflow, so content extends beyond the visible area and can't be accessed.

</td></tr><tr><td>

HR Service Delivery

 PRB2093101

</td><td>

Survey assessment records for the HR Request Satisfaction Survey metric type don't automatically move to the 'Canceled' state

</td><td>

Expired assessment instances for the HR Request Satisfaction Survey metric type stay open after their due date, even though the base instance Cancel Expired Assessments scheduled job is active.

</td><td>

1.  Navigate to the asmt\_assessment\_instance list and apply these filters:

    -   Metric type name starts with 'HR Request satisfaction survey'
    -   Due date before today
    -   State is ready or wip
    -   Evaluation method isn't attestation\_v2, risk\_assessment, or vdr\_risk\_asmt
Notice that the list contains expired HR Request Satisfaction Survey records.

2.  Navigate to 'Scripts - Background'.
3.  Run the code of the base instance Cancel Expired Assessments scheduled job \(sys\_trigger\).

 Observe that the records don't transition to the 'Canceled' state.

</td></tr><tr><td>

HTML Field Type Editor

 PRB2111324

</td><td>

The TinyMCE button ring borders don't reflect ServiceNow theme colors

</td><td>

 

</td><td>

1.  Open an instance.
2.  Switch to the Dark CVD Red Green theme in Preferences.
3.  Open any incident record page in SOW.
4.  Switch to the 'Email' tab in the Activity Stream.
5.  Tab across the toolbar buttons.

 Expected behavior: The border color for the toolbar buttons match the globally defined ServiceNow border color for the particular theme.

 Actual behavior: It doesn't match, and always shows a bluish border irrespective of theme.

</td></tr><tr><td>

HTML Field Type Editor

 PRB2121201

</td><td>

In workspaces, the worknotes/comments text areas become too small and not accessible when additional toolbar items are expanded

</td><td>

 

</td><td>

1.  Open any Brazil instance.
2.  Navigate to SOW.
3.  Open any record.
4.  In the worknotes / comments, expand the rich editor toolbar.

 Notice that the text area to enter words is very small and not displayed when the window is re-sized.

</td></tr><tr><td>

HTML Field Type Editor

 PRB2127116

</td><td>

In the workspace HTML editor, the Table of Contents **Update** button moves to a random position when hovered so it can't be selected

</td><td>

 

</td><td>

1.  Open a record with an HTML field in a workspace, such as Service Operations Workspace.
2.  Ensure tableofcontents is in glide.ui.html .editor.toolbar and glide.ui.html. editor.enabled\_plugins.
3.  In the HTML editor, add two lines and set them to Heading 1 and Heading 2.
4.  Place the cursor above them and insert a Table of Contents.
5.  Add a line below and set it to Heading 3.
6.  Select inside the Table of Contents block
7.  Hover over the **Update** button, then select it.

Observe the console warnings when this happens: 'The component must be in a context to execute: triggerEvent — Update is not in context. The component must be in a context to execute: triggerEvent —is not in context. The component must be in a context to execute: triggerEvent —is not in context'.


 Expected behavior: The **Update** button stays in place when hovered. Selecting it updates the TOC to include the new Heading 3 entry.

 Actual behavior: Hovering the **Update** button makes it jump somewhere different each time. The selection doesn't register, and the TOC isn't updated. The tooltip stays floating in the HTML editor, and the warnings above are logged.

</td></tr><tr><td>

Identity

 PRB2142142

</td><td>

Agent Passport MVP issuance in Glide

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Incident Management

 PRB2086436

</td><td>

The task\_time\_worked table needs global ACLs

</td><td>

Many scoped apps have added scoped ACLs on the task\_time\_worked table. However, when the scoped ACLs are enforced, actions like create or delete are now restricted to scope admin users due to missing global ACLs.

</td><td>

1.  Open an instance.
2.  Navigate to the task\_time\_worked table.

Observe that records are shown.

3.  Provision an instance with Human Resource Core installed.
4.  Create a read ACL in HR core scope.
5.  Limit access to the sn\_hr\_core.case\_reader role.
6.  Navigate to the task\_time\_worked table.

 Observe that the records are hidden.

</td></tr><tr><td>

Incident Management

 PRB2130068

</td><td>

Creating an outage from an incident in SOW does not populate task\_outage

</td><td>

Creating an outage from an incident in SOW correctly populates cmdb\_ci\_outage .task\_number but does not create a record in task\_outage, so it does not appear in the incident's related list.

</td><td>

1.  Open SOW.
2.  Open an incident.
3.  Select **Create outage**.
4.  Populate the configuration item.
5.  Confirm that the number and task number are populated and correct.
6.  Save it.

 Expected behavior: cmdb\_ci\_outage and task\_outage records are created. The new outage is included in parent incident's outages related list after refreshing.

 Actual behavior: The task\_outage record is not created, and the new outage is not in Outages related list.

</td></tr><tr><td>

Incident Management

 PRB2142206

</td><td>

The **Incident\_state** field is not getting updated when commenting on an incident by a caller

</td><td>

 

</td><td>

1.  Create an incident.
2.  Move the state to 'On Hold' and 'Awaiting caller' with the reason, 'Let the caller comment on incident'.

 Observe that the incident state is moved to 'In progress' but the **Legacy** field in incident table incident\_state remains in the same state.

</td></tr><tr><td>

Instance Data Replication \(IDR\)

 PRB2065963

</td><td>

The idr\_usage table needs to track daily usage

</td><td>

Each replication set should have a record for each day, not each month.

</td><td>

Open the idr\_usage table in the list view.

 Observe that it doesn't track daily usage.

</td></tr><tr><td>

Internationalization Features

 PRB2096468

</td><td>

Translated messages can display the literal text KNOWN\_TO\_NOT\_EXIST instead of a translation

</td><td>

When a translation for a message has already been cached as not existing, the system returns the literal string KNOWN\_TO\_NOT\_EXIST as the translation.

</td><td>

 

</td></tr><tr><td>

Key Management Framework \(KMF\)

 PRB2078585

</td><td>

Key Management Framework \(KMF\) issuance forces all RDN values to DERUTF8String, breaking DER of parsed certification names and risking name-chaining failures

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Knowledge Article Templates

 PRB2070693

</td><td>

In knowledge article accordions, there's a missing keyboard focus indicator

</td><td>

When viewing knowledge article content on the Service Portal, accordion elements don't display a visible keyboard focus indicator when users tab to them. This makes it impossible for keyboard-only users to see which accordion they are currently focused on. Accordion elements receive keyboard focus. There's no visible focus indicator displayed when the accordion has focus. Keyboard users can't see which accordion is currently focused. The focus indicator may be hidden or have insufficient contrast.

</td><td>

 

</td></tr><tr><td>

Knowledge Center

 PRB2099821

</td><td>

An 'Unable to load the list' error appears in optimization articles on the Knowledge Center homepage

</td><td>

 

</td><td>

1.  Impersonate 'Abel Tuter'.
2.  Navigate to the Knowledge Center homepage.
3.  Navigate to the Article Optimization tile.
4.  Select **View All** or **View Top Issues** \(or open /now/knowledge-center/flagged-for-optimization\).

 Observe that the 'Unable to load the list' error message appears before the list loads successfully.

</td></tr><tr><td>

Knowledge Management

 PRB2069976

 [KB3155628](https://hi.service-now.com/kb_view.do?sysparm_article=KB3155628)

</td><td>

The **Comments** field in the kb\_feedback table isn't converting special characters

</td><td>

In the **Comments** field in the kb\_feedback table, if the comments section is entered with any special characters, ASCII is generated.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Knowledge Management

 PRB2083087

</td><td>

Templates in Knowledge Center don't apply properly when creating KB articles

</td><td>

After creating new templates in Knowledge Center, the expected fields don't appear correctly when creating KB articles.

</td><td>

1.  Log in to an instance.
2.  Open Knowledge Center.
3.  Create a template with various fields.
4.  Save it.
5.  Create a KB article using the same template.
6.  Select **KB Employee Help Center** as the knowledge base.
7.  Select **How-to / User Guide** as the article category.

 Expected behavior: The custom template fields display correctly on the KB article creation page.

 Actual behavior: The fields are missing or improperly aligned on the KB article.

</td></tr><tr><td>

Knowledge Management

 PRB2097505

</td><td>

Record watcher increases the view count of a knowledge article each time it refreshes the article's content

</td><td>

When a draft knowledge article is edited, the record watcher refreshes the article content, and each refresh is counted as a new view. As a result, the article's view count increases with every edit, even though the page isn't reloaded.

</td><td>

1.  Open any draft article in the KC form list view.

Notice the view count on the article.

2.  Select **Edit**.
3.  Make some changes to the content or fields.
4.  Switch to the tab that shows the article.

 Expected behavior: The content refreshes while the form fields are editable, and the view count doesn't increase.

 Actual behavior: The view count increases several times without the page being refreshed.

</td></tr><tr><td>

Knowledge Management

 PRB2097945

</td><td>

There's no 'Retired' label next to an article number

</td><td>

This still works in UI16.

</td><td>

1.  Retire a published article.
2.  Open the retired article in kb\_view/preview mode in Knowledge Center Workspace.
3.  Compare it with the same article opened via UI16's kb\_view.do preview.

 Expected behavior: The Knowledge Center Workspace preview page should show a 'Retired'/'Outdated' label/badge next to the article number for retired articles, consistent with UI16.

 Actual behavior: In UI16, the kb\_view preview page shows '\(Retired\)' next to the KB number \(for example, 'KB0010014 \(Retired\)'\). In Knowledge Center Workspace, this 'Retired' label is not shown next to the article number on the equivalent preview page.

</td></tr><tr><td>

Knowledge Management

 PRB2099869

</td><td>

True-up for Dec 2026 for NAKM, KC, ECE and KCinUIB

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Knowledge Management

 PRB2105627

</td><td>

Article Optimization recommendations count decreases after an article is checked out

</td><td>

After a knowledge article is checked out in Knowledge Center Workspace, some Article Optimization recommendations disappear and the count decreases. This affects recommendations from the 'Image alt tags' scan, because the checked-out copy's images aren't matched to the earlier scan results.

</td><td>

1.  Open a base instance.
2.  Navigate to Knowledge Center Workspace.
3.  Select **View All Top issues** in the 'Article Optimization' widget.
4.  Select any knowledge article listed for any issue.
5.  Open the article.

Notice the total number of Article Optimization recommendations.

6.  Select **Checkout**.

 Observe that the count of Article Optimization recommendations has decreased.

</td></tr><tr><td>

Knowledge Management

 PRB2113023

</td><td>

The **Perform AQI** button is missing

</td><td>

The button appears on the UI16 form. It doesn't appear on the SOW Knowledge page, even when the same record is opened.

</td><td>

1.  Add an AQI checklist to a knowledge base article \(if none have any associated\).
2.  Navigate to Knowledge Center.
3.  Open a published article that is from the knowledge base with AQI enabled.
4.  Select **Edit**.

 Observe that no **Perform AQI** action is available on the editor page.

</td></tr><tr><td>

Lifecycle Events

 PRB2122745

</td><td>

RCA should be shipped for /sys\_security\_acl\_ 8e3322c453e 2011009d3dd eeff7b1224.xml in LE

</td><td>

 

</td><td>

 

</td></tr><tr><td>

List Editor

 PRB2109179

 [KB3233507](https://hi.service-now.com/kb_view.do?sysparm_article=KB3233507)

</td><td>

In Service Operations Workspace \(SOW\), duplicate **Copy URL**, **Copy Sys ID**, and **Assign to me** UI actions are available in the SOW list view

</td><td>

In SOW, duplicate **Copy URL**, **Copy Sys ID**, and **Assign to me** UI actions are displayed twice under the row action menu.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Live Archive

 PRB2071430

</td><td>

IA Restore X/Y fails to create the sn\_s3\_standard sys\_service record, and the plugin unload files aren't processed when the plugin is restored as active

</td><td>

IA Restore copies sys\_plugins state \(active=true\), but doesn't process plugin unload files. The sn\_s3\_standard record is created via com.glide.s3\_standard/ unload/sys\_service.xml, which only runs during plugin activation. Since the platform sees the plugin as already active, the activation code path is skipped and the unload file is never processed.

</td><td>

1.  Provision an instance where:
    1.  The plugin com.glide.s3\_standard is active.
    2.  The sn\_s3\_standard record exists in sys\_service.
    3.  Columnar archive tables \(for example, ar\_incident\) are configured and functional.
    4.  S3 endpoints are provisioned via DISH for sn\_s3\_standard.
2.  Verify the service exists on the source instance.
3.  Perform an IA \(Instance Archive\) Restore from the source instance to a target instance.
4.  After restore completes, verify on the target instance that the plugin is active.
5.  Check for the sn\_s3\_standard service record on the target instance.

Observe that it returns no records.

6.  Check localhost\_log on the target instance for the startup error.
7.  Search for S3StandardServiceStartup.

Observe the following error: 'Plugin com.glide.s3\_standard running startup class S3StandardServiceStartup... \*\*\* ERROR \*\*\* Failed to register AttributeParsingServiceListener java.lang.IllegalStateException: sn\_s3\_standard sys\_service does not exist'.

8.  Attempt a query against a columnar archive table \(for example, ar\_incident\).

Observe that the query fails with: 'S3ClientException: No endpoints configured for service sn\_s3\_standard'.


 Expected behavior: After IA Restore, the sn\_s3\_standard record exists in sys\_service on the target instance. The S3StandardServiceStartup class registers the AttributeParsing ServiceListener successfully, and archive table queries function normally.

 Actual behavior: The sn\_s3\_standard sys\_service record is missing. The startup class throws IllegalStateException. All archive table operations that depend on S3 Standard endpoints fail silently until the issue is manually corrected.

</td></tr><tr><td>

Live Connect \(Server\)

 PRB2143253

</td><td>

JDBC Server Live Connect ingestion support

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Live Connect \(Server\)

 PRB2143257

</td><td>

Pyramid Live Connect integration

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

MetricBase

 PRB2080146

</td><td>

Rollup execution incorrectly uses SQL builder for the last processed timestamp

</td><td>

 

</td><td>

 

</td></tr><tr><td>

MetricBase

 PRB2088627

 [KB3222781](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222781)

</td><td>

Users with the mbplus\_reader role can't read data from MetricBase Raptor tables

</td><td>

MetricBase Raptor tables grant access control list \(ACL\) access only to the clotho\_admin role. Users with the mbplus\_reader or mbplus\_writer role can't read or write to these tables. Digital End-user Experience \(DEX\) users \(for example, users with the sn\_dex.user role, which inherits mbplus\_reader\) can't view Raptor table data, and the query fails with a GlideSqlACLException.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

MetricBase

 PRB2096452

</td><td>

Creating metricraptor Fenix jobs from a non-global scope fails because they're placed in a scope-based Kubernetes namespace

</td><td>

When an ingest or backfill Fenix job is created from a non-global scope \(for example, sn-dex\), it's provisioned in the &lt;scope&gt;-fenix-metricraptor Kubernetes namespace and job creation fails. The job fails because the network policies it needs to reach external systems are configured for a fixed namespace.

</td><td>

Create an ingest or backfill Fenix job from a non-global scope \(for example, sn-dex\).

 Observe that job creation fails because the job is provisioned in the &lt;scope&gt;-fenix-metricraptor Kubernetes namespace by automated scoping rules.

</td></tr><tr><td>

Mobile Platform

 PRB2096328

</td><td>

Logo read is blocked for non-admin users

</td><td>

sys\_sg\_logo has create/write/delete ACLs scoped to the mobile\_admin role, but no corresponding read ACL for that role. Read access relies solely on the existing deny-unless-authenticated ACL, which only suppresses an explicit deny and never grants access by itself. On instances with glide.sm.default\_ mode=deny \(the shipped default\), that left sys\_sg\_logo readable only by admin via the global default-deny record/\*/read wildcard ACLs. mobile\_admin users could not open or view the 'New' form \(rendered completely empty\) despite create/write being correctly granted. This adds an explicit, role-gated allow read ACL for mobile\_admin \(plus its role link\), matching the table's existing create/write/delete pattern.

</td><td>

1.  On an instance with glide.sm.default\_ mode=deny \(default\), identify a table whose only read ACL is decision\_type=deny, security\_attribute= UserIsAuthenticated \(sys\_id 239bdf0c47d 23110ba46ff 58936d4330\), with no other read ACL on the table \(for example, sys\_sg\_logo or sys\_sg\_mobile\_builder\_config\).
2.  Log in or impersonate as any non-admin user \(the role is irrelevant, as it reproduces even with zero roles\).
3.  Open the table's list view or attempt new GlideRecord\(table\).canRead\(\).

</td></tr><tr><td>

Mobile Platform

 PRB2104858

</td><td>

The backend mechanism doesn't prevent repeated sync-up 'Create' requests from offline

</td><td>

 

</td><td>

1.  Download an offline payload.
2.  Go offline.
3.  Navigate to a record that allows the user to create a record \(for example, incidental, time worked, or part required\).
4.  Ensure that the new record is created successfully in offline with one temp record and that the 'Create' action is saved in outbox.
5.  Start a proxy between the instance and client so the server response can be delayed.
6.  On the device, toggle **Offline mode** to go online.
7.  Intercept the server response on /api/now/v2/sg/offline/synchronize.
8.  Allow the client timeouts to simulate the lost internet connection.
9.  Clear break point on proxy.
10. On the device, try sync-up again.

 Expected behavior: Only one new record is created on the instance.

 Actual behavior: Two records are created.

</td></tr><tr><td>

Mobile Platform

 PRB2137589

</td><td>

Support sys\_relationship records in Mobile backend relationship mapping

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2097654

</td><td>

Excessive sn\_um\_instance\_status messages are published for Multi-Instance Framework \(MIF\) vTable changes after the Australia upgrade

</td><td>

After instances upgrade to Australia, upgrade management publishes a high volume of sn\_um\_instance\_status messages for MIF vTable changes. Analysis so far shows the messages coming from the topic at a much higher rate than expected. A related behavior is also covered here: a single failure causes the message to be sent to all recipients. There's unnecessary load on the MIF/Hermes messaging pipeline, which may add to cluster resource pressure.

</td><td>

1.  Open an instance on the pre-Australia release that is connected to MIF.
2.  Upgrade it to Australia through Upgrade Management.
3.  During and after the upgrade, monitor the messages published to \[topic\] for sn\_um\_instance\_status records.
4.  Compare the message count with the actual number of status changes on the instance.

Observe that many more messages are published than real status changes occurred.

5.  Optionally, trigger a single delivery failure and observe that the message is re-sent to all recipients.

 Expected behavior: There's one sn\_um\_instance\_status message per real status change, sent only to the intended recipients.

 Actual behavior: Repeated sn\_um\_instance\_status messages are published for MIF vTable changes after the upgrade, and a single failure fans out to all recipients.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2097690

</td><td>

Stop Multi-Instance Framework \(MIF\) from treating a Hermes topic-lookup timeout as 'topic not found', which triggered an unnecessary createTopic call on an already struggling cluster

</td><td>

MIFTopicManager .topicExists\(\) treats HermesInvalid TopicException as 'topic doesn't exist' and immediately calls createTopic. GlideHermesTopicManager .getTopicMetadata\(\) wrapped every lookup failure in that same exception, including a client-side timeout waiting on describeTopics\(\). Timeouts are most likely when the cluster is slow or unhealthy, so MIF sent extra admin load at exactly the incorrect time.

</td><td>

1.  Start an instance with MIF enabled against a Hermes cluster where this node's inbox topic already exists.
2.  Make the admin describeTopics\(\) call time out on the client side. Options: add latency or block traffic to the broker, or set the admin request timeout below normal broker response time.
3.  Let MIFConsumerJob run so it calls createTopicIfNecessary\(\).

 Observe that topicExists\(\) returns 'not found' and MIF issues a createTopic admin call for a topic that already exists. See it in logs or broker admin request metrics.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2098768

</td><td>

Migrate the Multi-Instance Framework \(MIF\) Release Ops Async flows from the Hermes flow to the event queue and the REST endpoint model

</td><td>

Release Ops currently uses the Async MIF API, which rely on Hermes. This depends on the MIF cluster being highly available. This tracks replacing that job-based flow with an event-driven model. Instead of Async Hermes, it will use peer-to-peer REST, orchestrated by sysevent. This also covers the architectural change. Because the change touches the path used by a large number of user instances, rollout has to be staged and coordinated with Release Ops and the MIF team.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2099416

</td><td>

MIFUtils.isMIFV2 EligibleToRun\(\) treats Hermes as usable when it is only configured, but when hermes.kafka .disabled=true, MIFConsumerJob logs a SEVERE HermesIllegal StateException on every run

</td><td>

isMIFV2EligibleToRun\(\) is the gate every Multi-Instance Framework \(MIF\) v2 entry point must pass. Its Hermes step only asks whether a Hermes cluster is configured for the MIF service. It never checks whether Hermes is enabled \(hermes.kafka.disabled\). On an instance where Hermes is configured but turned off, the gate returns true; MIF goes on to call Hermes; and the Hermes client throws HermesIllegal StateException straight away. The consumer job logs a full SEVERE stack trace on every scheduled run, and the send path fails on every message.

</td><td>

1.  Use an instance with a valid KAA profile, MIF v2 app/capability installed, and a hermes\_cluster\_config row for the MIF-Hermes service. isMIFV2EligibleToRun\(\) should return true.
2.  Set the sys\_property hermes.kafka.disabled = true.
3.  Let the MIF 'Consumer' job run \(or run it on demand\).
4.  Check the node log.
    1.  The SEVERE HermesIllegalStateException appears on every run.
    2.  The background script new SNC.MIFUtils\(\).isMIFV2 EligibleToRun\(\) \(or the scriptable equivalent\) returns true.
5.  Send any MIF message.

 Observe that it fails in the producer instead of returning a 'Not eligible' receipt.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2100753

</td><td>

MIFVTableChangeProcessor changes for excessive Multi-Instance Framework \(MIF\) vTable change broadcasts

</td><td>

For script include sn\_mif.MIFVTable ChangeProcessor, delete change-status rows when no instance is trusted for the table, without broadcasting. getFailedInstances\(receipts, recipients\) replaces isBroadcastSuccessful\(\). Also, a table with a failed recipient stays pending with no time limit.

</td><td>

1.  On a MIF-eligible instance, have a tracked vTable with an sn\_mif\_vtable\_operation but no instance trusted for it.
2.  Write to the tracked vTable or its source table.

MIFVTableListener inserts a row into sn\_mif\_vtable \_change\_status.

3.  Let the MIF VTable Change Job run \(every 30s\), or call sn\_mif.MIFVTable ChangeProcessor.process\(\) from a background script.

 Expected behavior: The rows are deleted. There's nobody to notify.

 Actual behavior: broadcastAsync returns an empty receipt list, isBroadcastSuccessful\(\[\]\) is false, so the rows are kept and the table is re-broadcast every 30 seconds indefinitely, with change-status rows accumulating for as long as the table keeps being written to.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2111789

</td><td>

Trusting-me records are incomplete on some ReleaseOps instances after trust profile regeneration, and the set of missing records changes each run

</td><td>

Some instances in a ReleaseOps-managed MIF cluster show incomplete trust relationships after trust profile regeneration. The gap changes between runs. Users must delete and re-create trust records per deployment instance as a workaround until the fix is applied.

</td><td>

1.  Set up a 3-instance ReleaseOps cluster.
2.  Run ReleaseOpsMIFUtil. recreateTrust ProfileItemsFor CurrentDeploymentInstances\(\).
3.  Check sn\_mif\_instance\_trusting\_me on each instance.

Observe that some trusting\_me rows are missing.

4.  Re-run the create only.

Observe that rows remain missing.

5.  Delete the instance's trusting\_me rows and re-create.

Observe that rows are restored.


 Expected behavior: Every instance has the full set of trusting\_me rows after a single create run.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2136521

</td><td>

Manager/Managee and trust setup issues

</td><td>

A manager setup is a round trip: request, then reply. Trust is one message. When either instance can't run MIFv2, the message or its reply is dropped without telling anyone, and the rows are left stuck. managed\_by stays 'Awaiting Manager Confirmation' or 'Requested'. Managing stays 'Pending Approval', or says 'Approved' while the other side doesn't know it is managed. Trust is one-sided.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework

 PRB2077701

</td><td>

Multi-Instance Framework \(MIF\) Hermes cluster-info call ignores the HTTP status and empty response body, surfacing a 401 as a 'No content to map' parse error

</td><td>

When a peer instance rejects mutual authentication, asynchronous MIF operations to that peer fail, and the node log reports 'I/O error while ensuring topic location for instance &lt;instance&gt;: No content to map due to end-of-input' instead of an authentication failure. This happens because the status code of the peer's response is ignored, so an empty 401 response is treated as a parse error. Other failed responses from the peer \(for example, 403 or 502\) produce the same I/O error, which makes different causes hard to tell apart.

</td><td>

1.  On an instance with MIF configured, make the peer instance reject the inbound mutual auth.
2.  Trigger any async MIF operation to that peer.

 Observe that the node log reports 'I/O error while ensuring topic location for instance &lt;name&gt;: No content to map due to end-of-input' instead of an authentication failure.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2132517

</td><td>

An out of memory error occurs in local XLSX extraction because it doesn't check uncompressed size and image budget before loading

</td><td>

Local extraction of large XLSX files \(MLServiceUtil.extractData &gt; extractDataFromXLSX\) can cause the node to run out of memory. There are two reasons. First, the workbook is fully loaded into memory with XSSFWorkbook, and the code never checks its uncompressed size. Second, every embedded image is read and decoded with getData\(\) and ImageIO.read before the image-count and inference-time budgets are checked.

</td><td>

 

</td></tr><tr><td>

Now Code Editor

 PRB2013685

</td><td>

Selected text in UI Builder script sections isn't visible

</td><td>

After upgrading to Zurich and updating the UI Builder plugin to version 28.2.77, the selection highlight isn't visible when selecting text in UI Builder script sections. The selection still appears in the mini-map, which makes it difficult to see what's selected in the main view.

</td><td>

1.  Navigate to UI Builder.
2.  Open any experience.
3.  Open a client script.
4.  Highlight a line in the script.

 Observe that the selection highlight isn't visible, although the selection appears in the mini-map.

</td></tr><tr><td>

Now Code Editor

 PRB2114455

</td><td>

Now code editor component doesn't throw any error on passing the wrong client script

</td><td>

 

</td><td>

1.  Open an instance.
2.  Create a UIB application.
3.  Navigate to /now/sample/home.
4.  Add any random script in editor.

 Expected behavior: It throws an error.

 Actual behavior: It doesn't throw any errors.

</td></tr><tr><td>

OAuth

 PRB2088930

</td><td>

Users with the snc\_read\_only role get a page not found error on all experiences

</td><td>

Users with the snc\_read\_only role get a page not found error when they open an experience \(for example, the AI Control Tower home page\). The error appears instead of the page the user has access to.

</td><td>

1.  Log in as a user with the snc\_read\_only role and access to AI Control Tower.
2.  Navigate to /aiux/aict/home.

 Expected behavior: The AI Control Tower home page opens.

 Actual behavior: The AI Control Tower home page shows a page not found error.

</td></tr><tr><td>

OAuth

 PRB2100313

</td><td>

A failure in the 'Perform OAuth Related Fix' cleanup script during a clone prevents events-related cleanup scripts from running

</td><td>

During a clone, if the 'Perform OAuth Related Fix' cleanup script fails or hangs, the events-related cleanup scripts ordered after it never run. This leaves the target instance in an inconsistent state.

</td><td>

Provision a source instance and a target instance for a clone.

 1.  Trigger a clone from the source instance to the target instance.
2.  Make the 'Perform OAuth Related Fix' script fail or hang.

 Observe that the events-related cleanup scripts don't run.

</td></tr><tr><td>

OAuth

 PRB2112901

</td><td>

The 'Active' check box is unchecked for oauth\_admin, and changes to OAuth Application User aren't saved

</td><td>

Two issues are found on the client credentials integration page in Inbound Integrations. First, a user with only the oauth\_admin role sees the active check box unchecked on an active integration. An admin sees it checked on the same record. Second, changing an OAuth Application User on an existing integration shows the success message, but the change is not saved. The same change on the classic Application Registry form saves correctly.

</td><td>

 

</td></tr><tr><td>

OAuth

 PRB2130788

</td><td>

OAuth authorization code flow fails when the same user signs in through the same client from two places at once

</td><td>

When a user starts the OAuth authorization code flow \(with PKCE\) for the same OAuth client from two browsers or tabs at the same time, only one of them gets a token. The other fails at /oauth\_token.do when it exchanges its authorization code for a token. This happens because the instance keeps only one active authorization code per OAuth client per user. A second call to /oauth\_auth.do doesn't get its own code. Instead, it reuses or replaces the code from the first sign-in, which breaks the first flow.

</td><td>

1.  Set up a public OAuth client that uses PKCE with the JSON Web Token \(JWT\) token format.
2.  In browser 1, open the /oauth\_auth.do authorization request with code\_challenge=challenge\_A and state=1.
3.  Log in and receive the authorization code, but don't exchange it yet.
4.  In browser 2, as the same user, open the same /oauth\_auth.do URL with code\_challenge=challenge\_B and state=2.
5.  Log in and receive the authorization code.
6.  Exchange browser 1's code by sending a POST request to /oauth\_token.do using the authorization\_code grant type, code=code\_1, and code\_verifier=verifier\_A.
7.  Exchange browser 2's code with the same /oauth\_token.do request, using code=code\_2 and code\_verifier=verifier\_B.

 Observe that the exchange for browser 1 fails and only the exchange for browser 2 returns a token.

</td></tr><tr><td>

On-Call Scheduling

 PRB2088853

</td><td>

On-call event processing can execute before the related record exist in the database causing on-call notifications to fail

</td><td>

The assignment engine that is normally used to trigger on-call raises an event and the processing of that event has a race condition with the record triggering the on-call existing in the database. If the record hasn't made it into the database when the event gets processed, event processing throws an error.

</td><td>

Create a slow business rule with an order above 1000 on a table that has an active on-call trigger rule, then save a record that matches the trigger rule.

 Observe that the on-call escalation fails or goes to the previous group.

</td></tr><tr><td>

OneExtend

 PRB2101779

</td><td>

IT Service Management \(ITSM\) Zero Touch Service Desk Agent \(DARE\) executions have empty AI usage logs

</td><td>

Assist consumption reporting is incomplete for the ITSM agent. Its execution records have empty AI usage log values, so its usage can't be reliably reported in the dashboard.

</td><td>

1.  Open **Execution Plans** in the instance.
2.  Filter the **Agent** field for ITSM Zero Touch Service Desk Agent \(DARE\).
3.  Review the **AI usage** log field on the matching completed or terminated records.
4.  Open **AI Agent Analytics** &gt; **Assist consumption**.
5.  Check the ITSM agent's consumption.

</td></tr><tr><td>

OneExtend

 PRB2117273

</td><td>

OneExtendService Off-Glide execution of the Record Summarization capability returns a null transaction ID, breaking mobile summarization and resolution notes flow

</td><td>

 

</td><td>

 

</td></tr><tr><td>

OneExtend

 PRB2142719

</td><td>

Streaming calls from Glide to off-Glide via Flow Designer fail intermittently

</td><td>

Memory retention in One Extend MosaicInvocationRegistry. com.glide.one\_extend.callback .MosaicInvocationRegistry leads to higher heap retention and out of memory errors. It needs additional guardrails too avoid memory issues.

</td><td>

 

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2086365

 [KB3230927](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230927)

</td><td>

After upgrading in Australia, a list with a catalog variable column fails when the variable's reference qualifier is empty or starts with 'javascript:'

</td><td>

After upgrading in Australia, lists and reports that display a 'Lookup Select Box' catalog variable as a column can fail. If the variable's reference qualifier is empty, the list reads the entire lookup table and never finishes loading. If the reference qualifier starts with 'javascript:', the list loads, but the column is blank because the lookup matches no rows.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2096133

</td><td>

The 'Please disable your pop-up blocker to use this feature' dialog box appears and blocks it after an upgrade to Brazil

</td><td>

The pop-up window appears briefly and then immediately disappears. The following error message is displayed: 'Please disable your pop-up blocker to use this feature.'

</td><td>

1.  Open a Brazil instance.
2.  Navigate to any list view.
3.  Add the **Assigned To** field as a column if it is not already displayed.
4.  Double-click \(or use the keyboard shortcut\) the **Assigned To** field for one of the records.
5.  Select the **Search** icon.

 Expected behavior: The dialog box should not appear.

 Actual behavior: The dialog box of 'Please disable your pop-up blocker to use this feature' appears.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2096710

</td><td>

There's a loading time difference for the same list and same filters in different languages

</td><td>

The difference can be observed when the user's language is set to 'English' and then changed to any non-English language, such as German or Italian.

</td><td>

1.  Log in to an instance.
2.  Select **Workspace**.
3.  Select the focus-d support agent workspace.
4.  Load the page.
5.  Change the language to German.
6.  Reload the same page.

 Observe the loading time difference.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2101604

</td><td>

Column filters issue in the Presentational List

</td><td>

The filter stays applied even after the user has removed the filter.

</td><td>

1.  Open any list built on the Presentational List \(now-list\), for example **Service Operations Workspace \(SOW\)** &gt; **Incidents** &gt; **All**.
2.  Open the column filter on a text column, such as 'Short description'.
3.  Type a value \(for example, 'email'\) and press **Enter**.

Observe that the list filters to matching records.

4.  Open the same column filter.
5.  Delete the text so the box is empty, and press **Enter**.

 Expected behavior: The filter is removed and the list shows all records again.

 Actual behavior: The filter stays applied and the list keeps showing only the filtered records.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2122277

</td><td>

Reference field pop-ups in workspaces fail to load with a GraphQL ListLayoutSchemaQuery error

</td><td>

Workspace reference field pop-ups fail to load when users selects a reference field. The error occurs in the GraphQL layer during ListLayout initialization, specifically when attempting to create a ReferenceListLayout. The underlying cause is a NullPointerException where fColumns is null, preventing the contains\(\) check from executing.

</td><td>

1.  Navigate to a case record in a workspace.
2.  Select any reference field.

 Observe that the reference field pop-up fails to load and an error appears in the browser console.

</td></tr><tr><td>

PAXE Record Experience

 PRB2093480

 [KB3221172](https://hi.service-now.com/kb_view.do?sysparm_article=KB3221172)

</td><td>

**Date/Time** field value can be unexpectedly modified on a record update when the user didn't change the value

</td><td>

A record's **Date/Time** field can be unexpectedly updated to the incorrect time zone when a user has a stale tab of the record opened. It changes their time zone through a user's preference, and makes changes to the existing stale tab, which has the previous **Date/Time** fields using the previous time zone.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

PAXE Record Experience

 PRB2106325

</td><td>

The number of drafts isn't loading

</td><td>

Upon loading, it displays \(0\), but has drafts. On selection, it loads the drafts.

</td><td>

 

</td></tr><tr><td>

PAXE Record Experience

 PRB2106340

</td><td>

The user's sidebar preference in full composer isn't retained

</td><td>

 

</td><td>

1.  Open the full composer.
2.  Drag the sidebar to a certain position.
3.  Reload the page.

 Observe that it sets back to center.

</td></tr><tr><td>

PAXE Record Experience

 PRB2106785

</td><td>

The MIM genAI variable resolution worked without selecting in the composer by switching the template, but now, in Australia, users need to focus on the composer to trigger it

</td><td>

 

</td><td>

1.  Navigate to major incident.
2.  Select the Communicate tab.
3.  Select **Compose** of one of the email mass communication.
4.  Ensure that templates are configured for incident\_alert\_task.

</td></tr><tr><td>

PAXE Record Experience

 PRB2137365

</td><td>

The Elaborate/Shorten menu disappears before a selection is made

</td><td>

The Elaborate/Shorten flyout intermittently closes immediately after being opened, causing the **Sparkle** icon and associated menu to disappear unexpectedly. The issue happens more often when the system experiences slower UI responsiveness. When a user selects text and selects the **Sparkle** icon, the Elaborate/Shorten flyout opens successfully. However, when the flyout becomes visible and receives focus, the original editor component loses focus, triggering an onblur event. This event initiates a visibility update that can result in the **Sparkle** icon and the open flyout being hidden unexpectedly. The behavior is intermittent because it depends on the timing of asynchronous/debounced visibility events.

</td><td>

1.  Open a record or a page where the AI-assisted Elaborate/Shorten functionality is available.
2.  Select any text in the editor.
3.  Select the **Sparkle** icon to open the Elaborate/Shorten flyout.

 Observe that the **Sparkle** icon and the flyout may unexpectedly close.

</td></tr><tr><td>

Performance Analytics

 PRB2143249

</td><td>

Enable seamless authentication from ServiceNow to Pyramid

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2091386

</td><td>

OutOfMemoryError parses a large global dashboard preference blob during migration to per-dashboard format

</td><td>

DashboardPreferenceHelper .migrateIfNeeded fully deserializes the blob into an org.json.JSONObject before even checking whether migration is needed, on every bookmark check/toggle. On accounts where this blob has grown large enough, the full parse exhausts heap and the request fails with OutOfMemoryError.

</td><td>

1.  Seed a test user's com.snc.par.dashboards .ui.preferences sys\_user\_preference record with a blob exceeding ~32M characters.
2.  As that user, load the dashboard list, or toggle a bookmark on any dashboard.

 Expected behavior: The bookmark state resolves without loading the entire legacy blob into memory at once, regardless of its accumulated size. The migration to per-dashboard format doesn't read the full blob.

 Actual behavior: There's an OutOfMemoryError \(or severe GC pressure / request timeout\) on the full-blob parse.

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2099138

</td><td>

The classic 'Reporting' table and 'Data Visualization' table need to be process separated for zboot users

</td><td>

ServiceNow developed both classic dashboards and classic reports as process separated, which means pa\_dashboard table and sys\_report table were having columns sys\_overrides. pa\_dashboards were directly configured on the app-analytics repository. sys\_reports was mistakenly configured under the domain separation plugin in the Glide repository. In 2016, the CSM team removed sys\_overrides from sys\_reports only for zboot users, but upgrading users continued to have that column. This leads to users from 2012 have classic reporting as process separated, and they have had the same to date. Also, new users from 2016 have classic reporting as data-separated. Since reports/data visualizations are usually part of dashboards, both should stay process separated. For zbooting users, both classic content \(pa\_dashboards and sys\_report\) and Next Experience content \(par\_dashboard, par\_visualization, analytics\_visualization, par\_component\) should stay as process-separated. All these tables should have sys\_overrides column in their dictionary.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2099145

 [KB3225014](https://hi.service-now.com/kb_view.do?sysparm_article=KB3225014)

</td><td>

Users who have classic reports as 'Process Separated' are forced to use them as 'Data Separated'

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Platform Analytics Dashboard

 PRB2119164

</td><td>

Users are unable to switch dashboards in the Application Portfolio Management workspace after upgrading the Enterprise Architecture workspace to Brazil

</td><td>

 

</td><td>

1.  Open the Enterprise Architecture workspace
2.  Open the 'Dashboards' tab.
3.  Switch the dashboard.

 Observe that the user can't display this dashboard, and that this occurs for every dashboard.

</td></tr><tr><td>

Platform Analytics Dashboard

 PRB2129845

</td><td>

A non-admin user can edit a dashboard on a Brazil instance but not on previous releases

</td><td>

A non-admin user is able to see and use the **Edit** button on a Platform Analytics dashboard in the Brazil instance, which should not be allowed based on sharing permissions.

</td><td>

1.  Log in to the Brazil instance as an admin user.
2.  Navigate to the dashboard.
3.  Confirm the **Edit** button is visible and functional.
4.  Impersonate a non-admin user.
5.  Open the same dashboard URL.

Observe that the **Edit** button is visible and usable, allowing edits despite restricted sharing roles.

6.  Repeat steps 1 to 6 on an instance on a previous release to confirm the **Edit** button is not visible to non-admin users.

 Expected behavior: Non-admin users should not see or be able to use the **Edit** button.

 Actual behavior: Non-admin users can see and use the **Edit** button on an instance on a previous release.

</td></tr><tr><td>

Platform Analytics Filters

 PRB2086965

</td><td>

The UI Builder Filter must handle the backend ACL error code for non-pa\_viewer users instead of using the generic message, 'Error occurred while loading filter data'

</td><td>

This issue is a follow-up of PRB2071614. The backend now returns a dedicated ACL error code for the access-denied case and the frontend must recognize and handle it.

</td><td>

1.  Create a UIB experience page with the Filter component.
2.  Add an Indicator as the Datasource property with a breakdown.
3.  Create a user without the pa\_viewer role.
4.  Impersonate the user.
5.  Open the Experience page in preview mode.

 Expected behavior: The filter recognizes the backend's ACL error code and renders an appropriate state instead of a generic load-failure error.

 Actual behavior: The filter shows the generic error 'Error occurred while loading filter data'.

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2057808

</td><td>

Remove the write for the unified property only

</td><td>

Removing the write for users with elevated privileges only for the com.glide.par.unified \_analytics.enabled property.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2088450

</td><td>

The dashboard migration script picks up stale sys\_report\_mpivot\_rule records

</td><td>

When a report is changed from a multi-level pivot table to another type \(for example, List\), its coloring rules remain in the sys\_report\_mpivot\_rule table. The dashboard migration script still picks up these stale records, and large volumes of them can cause the instance to run out of memory.

</td><td>

1.  Create a sys\_report record with these settings:
    -   **Table**: incident
    -   **Type**: Multi-level pivot table
    -   any columns and rows
2.  Navigate to the 'Style' tab and configure one or more coloring rules.
3.  Navigate to the sys\_report\_mpivot\_rule table and verify that the new rules are associated with the report.
4.  Run the dashboard migration script and check the indexes populated for the sys\_report\_mpivot\_rule table.

Notice that the rules are picked up.

5.  Return to the report and change the report type from Multi-level pivot table to List.
6.  Run the dashboard migration script again and check the indexes populated for the sys\_report\_mpivot\_rule table.

 Expected behavior: The migration script doesn't pick up stale sys\_report\_mpivot\_rule records for reports that are no longer multi-level pivot table reports.

 Actual behavior: The sys\_report\_mpivot\_rule records are still picked up, even though the report is now a List report.

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2101898

 [KB3225731](https://hi.service-now.com/kb_view.do?sysparm_article=KB3225731)

</td><td>

The Migration fix script isn't called during an instance upgrade

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Platform Runtime

 PRB2137099

</td><td>

ProtectedScriptFilterListener calling TimelimitedRole introduces a lock-inversion problem, causing connection pool exhaustions

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Playbook Experience Core

 PRB2082235

</td><td>

Standalone playbook in the Playbook Custom Layout Controller fails to load for non-admin users when Has Parent Record is unchecked

</td><td>

When the Playbook Custom Layout Controller has 'Has Parent Record' unchecked and a 'Process Definition' value, the standalone playbook doesn't display at runtime for users without the admin role or elevated privileges. Admins and users with elevated privileges see the playbook as expected, because a security rule on the playbook execution record blocks other users.

</td><td>

1.  Configure the Playbook Custom Layout Controller.
2.  Leave the **Has Parent Record** option unchecked.
3.  Fill out the **Process Definition** field.
4.  Load the page at runtime as an admin or a user with elevated privileges.

Notice that the standalone playbook displays as expected.

5.  Impersonate a user without the admin role or elevated privileges \(for example, Abel Tuter\).
6.  Load the page at runtime.

 Observe that the playbook fails to load and nothing is displayed.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2081389

</td><td>

Standalone playbook preview fails for users without elevated privileges

</td><td>

Users without the pd\_operator or admin role or elevated privileges can't see standalone playbooks, even when the playbook's permissions allow them access. Nested playbooks are visible only to users with elevated privileges until they start running. This is most noticeable in playbook preview, which doesn't load, but it also affects other places that display playbooks.

</td><td>

1.  Create a standalone playbook and configure permissions in Designer to allow a user without elevated privileges to access it.
2.  Log in as that user.
3.  Launch the playbook in Playbook Preview mode.
4.  Ensure that the preview URL uses 'parentTable=sys\_ playbook\_execution', the parent table for standalone playbooks.

 Expected behavior: The standalone playbook preview loads for authorized users without elevated privileges.

 Actual behavior: Access checks on the sys\_playbook\_execution table prevent the standalone playbook from being retrieved, so the preview doesn't load.

</td></tr><tr><td>

Process Mining

 PRB2115805

</td><td>

Error is encountered when creating a filter in Process Mining

</td><td>

When the user creates a transition filter that ultimately doesn't match any records, an error message is shown on the scheduled tasks and the user can't open the results.

</td><td>

1.  Create a project.
2.  Create a transition filter that doesn't give any results.

 Expected behavior: Scheduled tasks return an OKE. When the user selects **Show Results**, a message is shown that says zero records matched the criteria. User can save the transition as a saved filter set for next mining to pick up.

 Actual behavior: Scheduled tasks return an error. The user can't save the transition filter as saved filter set.

</td></tr><tr><td>

Process Mining Workspace

 PRB2061360

</td><td>

On the 'Opportunity details' page, the 'Open in workspace' action in the process map should be hidden

</td><td>

The action should be shown only in the process map displayed on dashboards.

</td><td>

1.  Open the 'Opportunity details' page for any project.
2.  Check the actions in the process map.

 Expected behavior: The 'Open in Process Mining Workspace' action is hidden.

 Actual behavior: The 'Open in Process Mining Workspace' action is visible.

</td></tr><tr><td>

Process Mining Workspace

 PRB2096280

</td><td>

Error message for a missing Intent and Activity Analysis skill still uses the old Agent Activity Analysis name

</td><td>

When the Intent and Activity Analysis skill is missing, the error message in process configuration still refers to the skill by its old name, Agent Activity Analysis.

</td><td>

Navigate to the process configuration.

 Observe that the error message for the missing Intent and Activity Analysis skill still calls it 'Agent Activity Analysis'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2100891

</td><td>

Selecting **Previous** prevents further configuration of a finding in Finding Builder

</td><td>

In Finding Builder, after a directly follows rule is defined for a new finding, selecting **Previous** prevents any further configuration of the finding.

</td><td>

1.  Create a finding in Finding Builder.
2.  Define one directly follows rule.
3.  Select **Previous**.

 Observe that the finding can no longer be configured.

</td></tr><tr><td>

Process Mining Workspace

 PRB2103949

</td><td>

Breakdown recommendation pills are broken

</td><td>

 

</td><td>

1.  Create a project.
2.  Select the **Create new breakdown** button.
3.  Select the recommended breakdown pills from the breakdowns selector modal.
4.  Select **Save**.
5.  Reopen the breakdowns selector modal.

 Notice that the already selected breakdowns aren't filtered out and there's a new recommendation pill is added which wasn't present on the initial state.

</td></tr><tr><td>

Process Mining Workspace

 PRB2104092

</td><td>

'Show records' isn't working for improvement opportunities' actions

</td><td>

 

</td><td>

1.  Navigate to the 'Summary and insights' page's 'Improvement opportunities' list.
2.  Select the 'Actions' tab.
3.  Select **Generate record**.

 Notice that it's not working for all the improvement opportunities.

</td></tr><tr><td>

Process Mining Workspace

 PRB2105500

</td><td>

There's an issue with the process config upgrade for the clustering definition

</td><td>

The error occurs because cluster definitions are saved through the clustering API in Brazil.

</td><td>

1.  Create a process configuration in Australia \(it uses a redirect to classic UI\).
2.  In Brazil, use 'Generate process config'.
3.  Save the recommended clustering definition.

 Observe the error message: 'Cluster analysis: ERR075: Operation support only for solutions created using api only'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2105584

</td><td>

'Scope your analysis - template' has a filter applied but it's not visible to the user

</td><td>

 

</td><td>

1.  Create a project with Agentic AI data.

Observe that the template gets auto-selected and the filter conditions are present in the preview modal of the template.

2.  From the three dots menu, select **Edit Template**.
3.  Navigate to the 'Scope your analysis' page.

 Observe that the filter conditions in the content tree show the count '1', but when selected, no filters are visible.

</td></tr><tr><td>

Process Mining Workspace

 PRB2105742

</td><td>

Add from library appears when setting improvement opportunities for AI agent projects, even though it returns no results

</td><td>

When setting improvement opportunities for AI agent type projects, the **Add from library** option is shown. Process configurations can't be created for the AI agent table, so the option never returns anything.

</td><td>

Set improvement opportunities for an AI agent type project.

 Observe that **Add from library** is shown, even though process configurations can't be created for the AI agent table, so it never returns anything.

</td></tr><tr><td>

Process Mining Workspace

 PRB2107890

</td><td>

The process graph doesn't change when the finding changes on the Opportunity Details page

</td><td>

In Process Mining, switching between findings on the Opportunity Details page doesn't update the process graph. The graph then no longer matches the selected finding.

</td><td>

1.  Open an improvement opportunity on the Opportunity Details page.
2.  Switch to a different finding on the page.

 Expected behavior: The process graph changes to match the selected finding, including when the finding is opened from the S&amp;I page.

 Actual behavior: The process graph doesn't change.

</td></tr><tr><td>

Process Mining Workspace

 PRB2109229

</td><td>

The Incident and CSM Evaluation project isn't getting auto mined

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2109335

</td><td>

The label doesn't resolve for the Agentic AI rule-based finding popover

</td><td>

In an agentic AI project, the popover for a rule-based finding can't resolve the activity label for 'Tool'. The popover resolves activity labels correctly in other projects.

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2114089

</td><td>

Highlights error out with no eligible questions

</td><td>

The error message appears: 'Exception encountered processing path: /GlidePromin\_Mutation/ scheduleHighLightsAnalysis - There are no more eligible questions for this process configuration to generate highlights.'

</td><td>

1.  Create a process start and end finding.
2.  Initiate highlights.

 Observe that an error occurs when generating key reasons.

</td></tr><tr><td>

Process Mining Workspace

 PRB2114838

</td><td>

The link in the 'What are Content pack templates?' help section is broken

</td><td>

The 'Learn more about Content pack templates' link should be routed to the correct destination.

</td><td>

1.  Navigate to the Process Configuration page.
2.  Select the **Help** icon beside the title of the page.
3.  Under the 'What are Content pack templates?' section, select the **Learn more about Content pack templates** link.

 Observe that the link is broken.

</td></tr><tr><td>

Process Mining Workspace

 PRB2115152

</td><td>

State responsibility mapping shows numeric values instead of the state labels

</td><td>

This occurs after changing the state definition value.

</td><td>

1.  Make sure your instance has AI enabled and the following skills activated:
    -   Generate process configuration
    -   Generate state responsibility mapping
2.  Navigate to the process configuration page.
3.  Open any table \(for example, incident\).
4.  Select **Generate Configuration**.
5.  Under process details for state definition, change the generated value from State to Approval.

 Observe that numeric values are shown in the existing values column under the 'State responsibilities mapping' section. Proper state labels should be shown.

</td></tr><tr><td>

Process Mining Workspace

 PRB2115375

</td><td>

Notes preview in opportunity details does nothing

</td><td>

The **Preview** button shouldn't be visible because it's not supported on opportunity details.

</td><td>

Create a note in opportunity details.

 Observe the **Preview** button on the created note.

</td></tr><tr><td>

Process Mining Workspace

 PRB2115750

</td><td>

After importing definitions, the page opens on the empty Rule-based tab, while the imported items are in the Automated tab

</td><td>

The toast confirms what was imported. However, the page opens on the empty Rule-based tab, so the user sees 'No data to display'. The imported items are in the Automated tab.

</td><td>

1.  Open a draft project.
2.  Navigate to improvement opportunities.
3.  Select **Add from library** and import automated definitions only.

Observe the toast 'Imported 3 automated definition\(s\) and 0 rule-based definition\(s\)'.

4.  Check the list.

 Expected behavior: The tab with the imported items is selected, or the user is told where to find them.

 Actual behavior: The Rule-based tab is selected and shows 'No data to display'. The header says 'Total applied: 3, Rule based: 0, Automated: 3'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2117698

</td><td>

The entitlement check modal gets stuck on 'Calculating allowance balance' when the tracker fails before its AMB subscription is live

</td><td>

Within a few seconds, the entitlement check modal should show 'Project scope exceeds entitlement' with the 'Adjust project scope' and 'Sample mine cards'. However, the modal gets stuck on 'The calculation can take a few minutes. Calculating allowance balance vs. project scope...'. No console error is logged.

</td><td>

1.  Set promin.entitlement\_check=true, promin.metered\_usage .force\_capacity\_license=true, promin.metered\_usage .warning\_limit=0, and promin.metered\_usage .allow\_unrestricted=false.
2.  As a user with elevated privileges, set promin.metered\_usage .entitlement\_value=1.
3.  As processopt.analyst\_a, create a problem-table project from 'Default Template for Problem data' \(309 records\).
4.  Navigate to **Mine model** &gt; **Full mine** &gt; **Confirm &amp; Mine**.
5.  Repeat a few times \(reload, or cancel and mine again\).

 Observe that the modal sometimes never leaves 'Calculating allowance balance vs. project scope...'

</td></tr><tr><td>

Process Mining Workspace

 PRB2136495

</td><td>

Rule-based finding fields load very slowly when project activities use dot-walked fields on large tables

</td><td>

The fields should load quickly whatever the table size. Working out the table for a dot-walk should not need a query on table data.

</td><td>

1.  Create a project with an entity on a large table.
2.  Add one or more dot-walked activities \(for example, caller\_id.location or assignment\_group.manager\).
3.  Open the rule-based finding editor for the project, which calls the getRuleBasedFindingFields GraphQL resolver.

 Observe that the fields take a long time to load, or the request times out.

</td></tr><tr><td>

Process Mining Workspace

 PRB2137258

</td><td>

Alert message text must be updated for AI skills that are turned off by default

</td><td>

The skills 'Generate process configuration' and 'Generate state responsibility mapping' are turned off by default, so the warning messages must be updated to match.

</td><td>

 

</td></tr><tr><td>

Project Management

 PRB2126231

</td><td>

Selecting **Create Project** on a TeamSpace demand silently fails to create a project

</td><td>

On a TeamSpace demand, selecting **Create Project** under 'Related Links' saves and reloads the form with no message. No project is created, and the demand's **Project** field stays empty. This occurs because TeamSpace project tables \(for example, tsp1\_project\) aren't recognized as project tables.

</td><td>

 

</td></tr><tr><td>

Pub/Sub

 PRB2136724

</td><td>

Cache replication rejects entries on nodes where DBSyncedClock isn't synced because glide.n2n.session.sync.worker is parked

</td><td>

After the DST change, nodes whose node\_type is not in the Samwaad-supported list \(glide.hub.spoke.node.type.sys.ids\) start failing to cache replicated caches that are flushed as a whole \(db\_features\). The following message appears: 'CacheReplicationException: ReplicatedCache: Entry is older than flush time'.

</td><td>

1.  Enable cache replication with db\_features in glide.cache.replicated\_caches.
2.  Start a node whose node\_type is not in glide.hub.spoke. node.type.sys.ids, with participation = primary.
3.  Confirm that glide.n2n.session.sync.worker is parked in SamwaadSessionSynchronizer.waitUntilPrimaryNode\(\) \(threads.do\).
4.  Change the JVM time zone offset by crossing a DST change, or simulate it by changing the DB or JVM zone.
5.  Trigger a whole-cache flush of db\_features.
6.  Access a db\_features entry on that node.

 Observe the message 'ReplicatedCache: Entry is older than flush time' \(CacheReplicationException from ReplicatedCache.put\).

</td></tr><tr><td>

ReleaseOps - Family

 PRB1983358

</td><td>

Upgrade fix script does not account for multiple test instances

</td><td>

After upgrading from Zurich to Australia, an instance can't retrieve update sets from another instance when both have the Test deployment instance type. The upgrade fix script sets up trust between instances of different types, but not between two Test instances.

</td><td>

Provision an instance for each of development, test, staging, and production on the Zurich release, with the Dev, Test, Test, and Prod deployment instance types respectively.

 1.  Upgrade all instances to the Australia release.
2.  If the staging instance falls back to using update sources, remove the update source installed on it.

 Observe that the staging instance can't retrieve an update set from the test instance, because the test instance doesn't trust the staging instance as a requestor.

</td></tr><tr><td>

ReleaseOps - Family

 PRB2092720

</td><td>

Retrieving or previewing an update set through ReleaseOps or the REST API can fail when all background worker threads are busy

</td><td>

When all background worker threads, capped by the glide.progress \_worker.count system property, are in use by other features, retrieve and preview update set requests fail instead of being queued. The sys\_execution\_tracker record fails with 'Unable to obtain worker thread', even though the failure has nothing to do with update sets.

</td><td>

1.  Saturate the background worker pool by running 16 concurrent background jobs from any unrelated feature area, up to the glide.progress\_worker.count limit.
2.  While the pool is saturated, retrieve or preview an update set through ReleaseOps or the REST API.

 Expected behavior: The request is queued and processed when resources are available.

 Actual behavior: The sys\_execution\_tracker record fails with 'Unable to obtain worker thread', which is unrelated to update sets.

</td></tr><tr><td>

Remote Process Synchronization \(Family Release\)

 PRB2052613

</td><td>

Extremely slow processing of the RPS queue on Impact

</td><td>

With the number of connections increasing, slow processing occurs exponentially.

</td><td>

1.  Log in to Impact.
2.  Check the transaction time.
3.  Query the sn\_transport\_queue table to get the volume of the 'ready' transaction.
4.  On a subprod instance, onboard the instance via the impact onboarding process.
5.  Run the data migration.
6.  Verify the time it takes to migrate the data.

 Notice that with one or two connections, the transaction seems fast. But as the number of connections increase, performance issues happen exponentially.

</td></tr><tr><td>

Remote Process Synchronization \(Family Release\)

 PRB2080234

</td><td>

Concurrent Remote Process Synchronization \(RPS\) can create too many sysevent records

</td><td>

When the main 'IB/OB' job runs, check to see the current queue size in sysevent. If it's greater than 2x the number of active remote systems, then log a 'WARN' message without creating any sysevent records.

</td><td>

1.  Enable concurrent RPS and ensure each the job takes time to run.
2.  Set the 'OB' job to run every 5 seconds.

 Observe that the sysevent queue creates records faster than they get processed.

</td></tr><tr><td>

Remote Process Synchronization \(Family Release\)

 PRB2080238

</td><td>

An outbound Remote Process Synchronization \(RPS\) job in Concurrent RPS is inefficient when it tries to filter the 'Capture Definition' map

</td><td>

This appears to be due to some inefficient coding in OutboundQueueDao.getRemoteSystemCaptureDefsMap. It gets all CDs before trying to filter them with computations and comparisons. This would be more efficient if captureDefinitions.getAllCaptureDefinitions\(\) took an argument that would let users filter on a remote system before looping.

</td><td>

1.  Set up Concurrent RPS.
2.  Set up 1500 remote systems.

 See how long it takes to process a single job for a remote system without any records to process.

</td></tr><tr><td>

Remote Tables

 PRB2155329

</td><td>

Default glide.script.vtable .condition\_matcher should be false so remote tables use the legacy ConditionResolver path

</td><td>

Remote-table row filtering was moved to the new ConditionResolverMatcher \(gated by glide.script.vtable .condition\_matcher, default true\). As a result, the reference qualifier on a remote table \(for example, the Now Mobile walk-up 'Make appointment' time slots\) reaches the matcher as a single bare AndCondition. The matcher evaluates it as one leaf term \('&lt;field&gt;ANDNULL'\), and the request fails with an NPE in ConditionResolver. getCustomType ForConditionTerm. In addition, an unresolvable dot-walked reference on one row can throw ConditionTerm ResolverException, which aborts the whole remote-table query.

</td><td>

Scenario 1:

 1.  In the Now Mobile app, navigate to 'Visit a Tech Lounge'.
2.  Select a location.
3.  Make an appointment.
4.  Fill in the required fields.
5.  Select **Time slot**.

 Observe that the time slots don't load. The message 'An error occurred while getting the reference list' appears.

 Scenario 2:

 Query a scripted remote table with a condition that dot-walks a reference \(for example, u\_application.hide \_on\_ui=false\) where one returned row holds a reference with no matching record.

 Observe that the whole list fails with ConditionMatchException. With glide.script.vtable. condition\_matcher=false, both flows load.

</td></tr><tr><td>

Request Management

 PRB2104678

</td><td>

After upgrading from Australia to Brazil, there's an unnecessary extra section in the KB article template form

</td><td>

 

</td><td>

Navigate to the form for creating a KB article.

 Notice the extra collapsible section.

</td></tr><tr><td>

REST API Framework

 PRB2100239

</td><td>

There should be a temporary CSRF allowlist bridge for processors until the page-level token fixes land

</td><td>

Some import and file-upload pages send their CSRF token in a way that the platform's request check can't read, so these requests are flagged as violations. To keep imports working while those pages are updated, the import processors should be allowlisted to the CSRF allowlist. This is a short-term measure and will be removed once the pages send the token in the X-UserToken header.

</td><td>

1.  On a test instance, set glide.security.csrf. processor.all.authenticated .enabled=true and glide.security.csrf. processor.all.authenticated .logging\_enabled=true.
2.  Leave glide.security.csrf. httpauth\_processor\_allowlist without the import entries.
3.  Log in through the normal login page as a user with import access, such as admin.
4.  Open create\_import\_set.do \(Load Data\).
5.  Choose a CSV and submit.

Observe that the error '401 \{'error':\{'message':'CSRF token validation failed',...\}\}' appears instead of the import progress page.

6.  Check the log for ALLProcessorCSRFRejected processor=ImportProcessor, with url .../sys\_import.do.
7.  Repeat from import\_rate\_line.do \(PPM\) or an ARO/APM upload page.

 Observe that the result is the same. After the bridge is applied, the user can set the property to ImportProcessor, ImportTemplateProcessor, and the upload should succeed.

</td></tr><tr><td>

RESTMessageV2 API

 PRB2063244

</td><td>

There's an error posting message to endpoint due to badly formatted directory string

</td><td>

The RESTMessageV2 script works successfully in Yokohama, but it fails after upgrading to Australia.

</td><td>

 

</td></tr><tr><td>

Retail Core

 PRB2148004

</td><td>

Store plan authors can't see affected retail stores

</td><td>

The Retail Organizations list in 'Affected stores' is empty for both HQ Managers and admin users.

</td><td>

1.  Log in as a user with the HQ Manager role.
2.  Open Plan Authoring.
3.  Open the affected Retail Organizations list.

Observe that no Retail Organization records are displayed.

4.  Repeat the same steps using an admin user.

Observe the same behavior.


 Expected behavior: Store plan authors can see the Retail Organization records they're entitled to access in 'Affected stores'.

 Actual behavior: The Retail Organizations list in 'Affected stores' is empty for both HQ Managers and admin users.

</td></tr><tr><td>

Scan Engine

 PRB2131926

</td><td>

In Scan Engine, a low memory defer isn't displayed in 'Scan Status' messages

</td><td>

When Scan Engine defers a batch or statistics scan because of low available memory, the event is only written to the system log with gs.warn\(\). It never appears on the 'Scan Status' page, so the scan sits in 'Waiting' with no explanation.

</td><td>

1.  Run a scan on an instance where free memory is below the Scan Engine threshold.
2.  Open the 'Scan Status' page and the 'Status History' tab.

 Expected behavior: A status message explains the low-memory defer.

 Actual behavior: No message appears. The scan displays 'Status: Waiting' with no sub-status.

</td></tr><tr><td>

Scan Engine

 PRB2131927

</td><td>

Scan Engine data, configurations, and setup are affected after cloning a production instance to a lower environment

</td><td>

When a production instance is cloned to a lower environment \(for example, a sub-production instance\), Scan Engine custom definitions, configuration, and setup can be lost or affected. Scan Engine queues can be left stuck in provisioning or without a queue details record, so scanning doesn't work on the cloned instance.

</td><td>

1.  On a production instance, configure Scan Engine with custom definitions and setup.
2.  Clone the production instance to a sub-production instance.
3.  Open Scan Engine on the cloned instance.

 Expected behavior: Custom definitions, configuration, and setup are intact, and Scan Engine works.

 Actual behavior: Scan Engine data, configuration, or setup is lost or affected.

</td></tr><tr><td>

Scheduled Jobs

 PRB2039840

</td><td>

An offline node can hold the centralized scheduler mutex indefinitely and stop scheduled jobs from processing

</td><td>

When a node shutdown starts but doesn't complete, the node shows as offline in the sys\_cluster\_state table while its process keeps running. That node can acquire the glide\_centralized\_scheduler mutex and keep it, so online nodes can't take it and scheduled jobs remain pending. As a workaround, manually shut down the offline node.

</td><td>

 

</td></tr><tr><td>

Script Includes

 PRB2141290

</td><td>

Sys\_script\_include cache flush holds a thread for ~5.3 min during app install on buildtools1, then the instance goes down and AHA triggers

</td><td>

The flush holds a thread for about 5.3 minutes, the node stalls, and AHA failover is triggered. A script include cache flush during an app install should finish in seconds and the instance should stay up.

</td><td>

 

</td></tr><tr><td>

Search Administration

 PRB2142579

 [KB3239783](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239783)

</td><td>

There's an 'Undefined' string in the ServiceNow Otto for Virtual Agent chat box

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Search Suggestions

 PRB2051556

</td><td>

The scheduled job deletes search suggestion and business rules, and should leave ones with the global namespace alone

</td><td>

The business rules created should not get deleted by the scheduled job.

</td><td>

1.  Create a business rule on some table.
2.  Set the business rule to run on the update and delete.
3.  Name it starting with 'Disable'.
4.  Set the script.
5.  Run the scheduled job, 'Remove obsolete search suggestion BRs' under sysauto\_script.

 Observe that the business rule created was deleted, and shows up in the sys\_update\_xml table.

</td></tr><tr><td>

Seismic Framework

 PRB2114840

</td><td>

Slow syslog\_transaction queries on buildtools1backend \(~440 million rows\) block the Performance Analyzer trace API

</td><td>

The syslog\_transaction\_list page keeps loading, and the records appear only after more than 30 minutes.

</td><td>

1.  Log in to the buildtools1backend instance.
2.  Open the Performance Analyzer app.
3.  Open the trace page.

Observe that the page stays in a loading state continuously. In the browser network tab, the API call doesn't return any response.

4.  Navigate to **Web Services** &gt; **Performance-analyzer** &gt; **Trace API**.

Observe that the script makes a query to the syslog\_transaction table using the encoded query, and that query doesn't return any response.

5.  Open the syslog\_transaction\_list page.

 Observe that the page keeps loading, and the records appear only after more than 30 minutes \(around 440 million+ records\).

</td></tr><tr><td>

Server-side scripts

 PRB2063509

</td><td>

Kb\_knowledge copy \(Insert and Stay\) modifies the source record when the **File Attachment** field has data with a custom Before Business Rule

</td><td>

The source \(original\) kb\_knowledge record's scheduled publish date is cleared by the 'Insert and Stay' operation, but only when the **File Attachment** field is populated. 'Insert and Stay' should create a copy record only; the source record should remain unchanged.

</td><td>

1.  Open a kb\_knowledge record which has a scheduled publish date set and the **File Attachment** field populated.
2.  Right-click \(or press and hold\) the form header.
3.  Select **Insert and Stay**.
4.  Re-open the kb\_knowledge record.

 Observe that its scheduled publish date is cleared.

</td></tr><tr><td>

Server-side scripts

 PRB2108394

</td><td>

For replaceAll, the property keys 'name', 'length', and 'arity' are now marked as enumerable

</td><td>

There's a change in behavior between Zurich and Australia on the Rhino engine. In Zurich, a script returns a string for 'OrderNumber'. In Australia, the script errors out with stackoverflow.

</td><td>

 

</td></tr><tr><td>

Server-side scripts

 PRB2137740

</td><td>

RunScriptJob.evaluate ScriptExpression source supplier captures 'this', so cached Rhino expressions retain AsyncBusinessRuleScriptJob and its document GlideRecord

</td><td>

RunScriptJob.evaluate ScriptExpression passes GlideScopedEvaluator. withSourceSupplier\(...\) a lambda that calls the instance method appendFunction CallIfNeeded, so the lambda captures 'this' \(the whole job\) as well as scriptName.

 The evaluator hands that supplier to Rhino as the LazySourceCodeProvider of the compiled function \(GlideScopedEvaluator .java:430, .withSourceCode Supplier\(fSourceCodeSupplier\)\). The CompiledScript is stored in the Compiler.fExpressions cache \(Compiler$2, a ConcurrentLFUCache\). While the cache entry lives, it keeps the lambda, the job, and everything the job references, including fDocument \(the GlideRecord the business rule ran against\).

</td><td>

1.  Trigger many async business rules that run through AsyncBusinessRuleScriptJob.
2.  Take a heap dump.
3.  Inspect com.glide.script.Compiler &gt; fExpressions \(Compiler$2\).

</td></tr><tr><td>

Server-side scripts

 PRB2139593

</td><td>

Script error appears when using an empty string as the array key, and stringifying returns an unexpected object

</td><td>

Users may experience script execution errors when accessing array elements with an empty string key, causing unexpected behavior in server-side scripts. The issue manifests as a RhinoEcmaError indicating 'Cannot find default value for object.' This issue impacts script logging and evaluation, with the empty string key returning a truthy object when stringified, leading to potential data misuse.

</td><td>

Scenario 1:

 1.  Define an array: var a = \['123'\].
2.  Execute gs.log\(a\[''\]\).

 Expected behavior: It logs 'undefined' without an error.

 Actual behavior: It throws RhinoEcmaError: Cannot find default value for object.

 Scenario 2:

 1.  Define an array: var a = \['123'\].
2.  Execute gs.log\(JSON.stringify\(a\[''\]\)\).

 Expected behavior: It logs 'undefined' or null.

 Actual behavior: It logs an object.

</td></tr><tr><td>

Service Catalog Components

 PRB2064954

</td><td>

A 'Catalog Item' component on a Service Operations Workspace page displays only one attachment

</td><td>

In Australia, a Service Operations Workspace page that uses the 'Catalog Item' component shows only one attachment after several files are attached. The next attachment appears only after the displayed one is deleted.

</td><td>

 

</td></tr><tr><td>

Service Catalog Portal Widgets

 PRB2128306

</td><td>

Filter Activity list closes immediately after opening on Brazil

</td><td>

The Filter Activity list closes immediately after the user opens it from the **Filter** button. This issue occurs with sn\_hr\_core\_case records displayed in the Standard Ticket Conversations widget. The same issue does not occur with other task records, like incidents.

</td><td>

1.  Log in to a Brazil instance.
2.  Open an HR case in the Standard Ticket Conversations widget.
3.  Select the **Filter** icon.

 Observe that the Filter Activity list closes after opening.

</td></tr><tr><td>

Service Catalog

 PRB2127903

</td><td>

g\_form.clearValue\(\) and setValue\(\) don't work as expected on **Date** fields when accessibility is enabled

</td><td>

When the user preference glide.ui.accessibility is set to true, the g\_form methods clearValue and setValue don't work as expected from Catalog Client Scripts. The **Date** and **Date/Time** fields are affected, but **Text** fields are working as expected.

</td><td>

1.  Create a catalog item with a date/time variable.
2.  Create a catalog client script which runs g\_form.clearValue or g\_form.setValue on the date/time variable.
3.  In User Preferences, turn on **Accessibility**.
4.  Navigate to the catalog item.
5.  Select **Try it**.
6.  Fill out the form.

 Expected behavior: The onChange client script clears the **Date/Time** field.

 Actual behavior: The clearValue function seems to have no effect on the form.

</td></tr><tr><td>

Service Catalog

 PRB2138663

</td><td>

Catalog client scripts fail to execute in the AIUX RITM form VE's variables when the UI type is desktop

</td><td>

 

</td><td>

1.  Create a catalog item with a couple of variables.
2.  Create a catalog client script and ensure that it should work in RITM and tasks.
3.  Set the UI type to desktop.
4.  In the **Script** field, give some g\_form action to change or display the values in variables.

 Expected behavior: The script runs.

 Actual behavior: The script doesn't run.

</td></tr><tr><td>

ServiceNow MCP Server Security

 PRB2088628

</td><td>

Populate oidc\_provider\_configuration issuer\_uri when used in idp\_mapping

</td><td>

The issue is related to MCP Server authentication with Okta-issued OAuth tokens. During MCP server validation, an external chatbot is unable to successfully authenticate against the ServiceNow MCP Server because the token issuer is not being recognized as trusted, despite all documented configuration steps being completed according to the documentation. When it sends an Okta-issued token to the MCP Server, authentication fails with an error indicating that the token issuer isn't trusted.

</td><td>

 

</td></tr><tr><td>

ServiceNow Otto for Customer Service Management \(CSM\)

 PRB2069127

</td><td>

Case Summarization 'Key actions taken' renders raw JSON in the workspace and 'object Object' in Otto, but the LLM response is correct

</td><td>

 

</td><td>

 

</td></tr><tr><td>

ServiceNow Otto for Knowledge Management

 PRB2139146

</td><td>

KB content creation AI agent is active by default and generates articles without checking that the KB generation skill is enabled

</td><td>

The KB content creation AI agent is active by default. It also generates knowledge articles when the BU KB generation skill \(ITSM, CSM or HR\) is turned off.

</td><td>

1.  On an instance with Now Assist in Knowledge Management \(sn\_km\_gen\_ai\) and Now Assist for ITSM, deactivate the ITSM 'KB generation' skill in Now Assist Admin.
2.  Check that the 'KB content creation AI agent' is active in AI Agent Studio.
3.  Ask the agent to create a knowledge article from an incident.

 Expected behavior: The agent stops and says the KB generation skill isn't enabled. On a fresh install, the agent is inactive by default.

 Actual behavior: The agent generates and creates the article. On a fresh install, the agent is active by default.

</td></tr><tr><td>

Service Portal Core Widgets

 PRB2091153

</td><td>

The input box at the bottom of the AI Native Chat widget is hidden occasionally

</td><td>

The issue occurs when the user starts the Premium Chat in the full-page experience in the service portal with a custom theme and a fixed footer.

</td><td>

1.  Open a Service Portal with Premium Chat enabled.
2.  Open an instance.
3.  In the search bar of the homepage, type something.

 Expected behavior: The input box at the bottom of the AI Native Chat widget is always visible.Actual behavior: The input box at the bottom of the AI Native Chat widget is sometimes hidden, covered by an element. Explicitly searching for the input ID 'base-input' in the browser console reveals it.

</td></tr><tr><td>

Service Portal

 PRB2083750

 [KB3237984](https://hi.service-now.com/kb_view.do?sysparm_article=KB3237984)

</td><td>

The **Open Usage Insights** button is filled with color

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Portal

 PRB2095226

</td><td>

List collector doesn't work due to two display fields on sp\_carousel\_slide

</td><td>

The sp\_carousel\_slide table contains two dictionary entries with display=true: the original display field 'name', and the newly introduced 'alt\_text'. Tables don't support multiple display fields, which causes an issue for the list collector variables referencing this table.

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2096110

 [KB3227732](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227732)

</td><td>

In Premium Chat, scrolling doesn't work after redirecting from the Premium Chat 'Results' page

</td><td>

After searching in Premium Chat and then selecting a menu item in the portal header \(for example, My requests or Approvals\), scrolling no longer works on the page that opens. No scroll bar appears on the list or on any record opened from it.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Portal

 PRB2099754

</td><td>

sp\_yes\_no \_cancel\_dialog doesn't render **Yes**/**No**/**Cancel** button labels when activating/updating Service Portal announcements in Brazil

</td><td>

In Brazil, the sp\_yes\_no \_cancel\_dialog modal displayed when updating an active Service Portal announcement renders with blank/invisible button labels. The dialog title and message display correctly. However, the expected 'Cancel', 'No', and 'Yes' labels aren't rendered. The issue is reproducible in the upgraded Brazil instance and doesn't occur in the pre-upgrade test instance.

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2101464

</td><td>

A pinned chat container obscures popovers

</td><td>

The div.chat-wrapper that wraps the now-assist-full-page-wrapper-app has a z-index of 5,000 whereas the z-index of the feedback popover is 4,000. When the chat is unpinned, it has no position rule set, so the z-index rule is noop. That is why the issue only occurs when the chat is pinned. In the pinned state, .chat-wrapper is position: sticky, so the z-index takes effect.

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2103297

</td><td>

There's overflow in the drop-down list menu after a specific height of the menu element

</td><td>

The current submenu items are now limited to a specific container height. When the instance have too many menu items, the items are still displayed but they go outside the drop-down list container.

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2120071

</td><td>

The background color of the **Attachment** icon is always white and has a border

</td><td>

The color and border don't conform to branding after the Brazil release.

</td><td>

1.  Navigate to Page Route Maps.
2.  Set 'Standard Ticket Route Active = False'.
3.  In the sp\_config branding editor, change the page background to any color other than white.

 Observe that the background color of the **Attachment** icon is white and has a border.

</td></tr><tr><td>

Service Portal

 PRB2126014

</td><td>

Otto onboarding improvements

</td><td>

The Now Assist API call should only be made when the user is eligible for the Otto modal to be shown.

</td><td>

As a user who has already dismissed the Otto onboarding modal, log in to a Service Portal.

 Observe that the Now Assist call to get the Otto branding details is still made on every page load, even though the modal will never show for this user.

</td></tr><tr><td>

Service Portal

 PRB2138662

</td><td>

'Create UC for SP items with roles' script causes widget access issues after Brazil upgrade

</td><td>

Users with only the 'snc\_internal' role experience missing taxonomy in the custom People Zone portal. New user criteria records created by the 'Create UC for SP items with roles' script are causing access issues on widgets. This issue affects the Employee Center Navigation widget and impacts portal-only users without additional roles or groups.

</td><td>

1.  As an admin, log in to a pre‑upgrade instance.
2.  Ensure the user criteria for the Employee Center is imported.
3.  Create a user that is assigned only the snc\_internal role.
4.  Impersonate that user.
5.  Navigate to https://&lt;instance-name&gt;.service-now.com/esc.
6.  Verify that the horizontal navigation menu is displayed.
7.  Upgrade the instance to the Brazil release.
8.  Impersonate the same snc\_internal‑only user again.
9.  Access the Employee Service Portal.

 Observe that the horizontal navigation menu is not displayed. The menu should remain visible for all users.

</td></tr><tr><td>

Session Management

 PRB2095345

</td><td>

There's an IllegalStateException in SessionTypeManager.getSessionType\(\) during the session invalidation callback chain

</td><td>

During AMB session teardown, an error is logged when the system attempts to read session attributes after the session has already been invalidated. This produces an ERROR-level stack trace in the logs \('getAttribute: Session already invalidated'\), but has no functional impact on the instance.

</td><td>

1.  Navigate to a user session with AMB.
2.  Call POST /api/now/amb/session/finish to invalidate the AMB session.

 Observe that, during session invalidation, a synchronous event fires \(for example, CZ\_Cache\(\).flushUser via sysevent\_script\_action\). The script action calls deleteMultiple\(\) on a GlideRecord, triggering ACL checks. The ACL check path calls getSessionType\(\)., which attempts getAttribute\(\) on the already-invalidated session. IllegalStateException is thrown and logged as an ERROR with full stack trace.

</td></tr><tr><td>

SPM Enterprise-Wide Deployment

 PRB2137608

</td><td>

The milestone dictionary changes should be removed from the EWD app

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Strategic Planning

 PRB2092716

 [KB3223273](https://hi.service-now.com/kb_view.do?sysparm_article=KB3223273)

</td><td>

There's list data inconsistency and infinite loading in the backlog with a no network call

</td><td>

Users are reporting an issue with the 'Backlog tab' in Enterprise Agile Planning \(EAP\), where stories appear to be misaligned with their corresponding iterations.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Strategic Planning

 PRB2098902

 [KB3228833](https://hi.service-now.com/kb_view.do?sysparm_article=KB3228833)

</td><td>

Design issues in the 'Team settings' page

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Stream Connect Core

 PRB2094648

</td><td>

There are missing certificates during upgrades

</td><td>

 

</td><td>

1.  Install the com.glide.hub. stream\_connect. replication.kafka.
2.  Upgrade to Australia.
3.  Check if the certificates for STREAM\_CONNECT\_HERMES\_MID is there.

</td></tr><tr><td>

Survey Management

 PRB2089878

</td><td>

Survey assessment records for the HR Request Satisfaction Survey metric type don't automatically move to the 'Canceled' state

</td><td>

Expired assessment instances for the HR Request Satisfaction Survey metric type stay open after their due date, even though the base instance Cancel Expired Assessments scheduled job is active.

</td><td>

1.  Navigate to the asmt\_assessment\_instance list and apply these filters:

    -   Metric type name starts with 'HR Request satisfaction survey'
    -   Due date before today
    -   State is ready or wip
    -   Evaluation method isn't attestation\_v2, risk\_assessment, or vdr\_risk\_asmt
Notice that the list contains expired HR Request Satisfaction Survey records.

2.  Navigate to 'Scripts - Background' and run the code of the base instance Cancel Expired Assessments scheduled job \(sys\_trigger\).

 Observe that the records don't transition to the 'Canceled' state.

</td></tr><tr><td>

Survey Management

 PRB2133443

</td><td>

Surveys' 'public survey' displays a blank screen instead of the message 'You are not authorized or the record is not valid' for logged-in users

</td><td>

.

</td><td>

1.  Create a public survey definition or open an existing one.
2.  Make the survey public.
3.  Select **View survey URL**.
4.  To make sure the user accesses the survey when logged in, copy and paste the survey in the next tab.

 Observe that a blank page appears instead of a page with an error: 'You are not authorized or the record is not valid'.

</td></tr><tr><td>

System Events

 PRB2121340

</td><td>

Thread pool fast lane ignores node shutdown

</td><td>

The tasks are still admitted and executed, but in-flight events are never drained.

</td><td>

1.  Enable the pool \(thread\_pool.size=2\).
2.  Warm up a fast flow group so its average is under the threshold.
3.  Submit a burst of events for that group, enough that tasks are queued and in flight.
4.  Trigger a graceful shutdown \(or a rolling restart\) of the node.
5.  Check sysevent.

 Observe that there are rows left in processing.&lt;node&gt;.thread and the same event is executed on two nodes.

</td></tr><tr><td>

System Events

 PRB2123088

</td><td>

Events Viewer role doesn't have access to view script actions

</td><td>

 

</td><td>

 

</td></tr><tr><td>

System Import Sets

 PRB2100495

</td><td>

Multiple transforms per the 'Import set transform' job don't work with domain separation

</td><td>

 

</td><td>

1.  Create a domain-separated instance.
2.  Turn off the two import set transformer jobs.
3.  Use 'insert multiple' to insert data from users with two domains.
4.  Turn on one import set transformer job.

 Note that all concurrent import set jobs processed as the same user, and not the user who created the concurrent import set job record.

</td></tr><tr><td>

System Scheduler

 PRB2093016

</td><td>

ClusterControl.getPauseControlForRead\(\) rebuilding a full GlideRecord triggers rhino environment initialization

</td><td>

During a CPU investigation, the dominant driver was traced to the 'Implementation Jobs Monitor' scheduled job firing far more frequently than its configured 2-minute repeat \(its sys\_trigger next\_action/run\_start were stuck at 1970-01-01, so the scheduler treated it as perpetually overdue and re-armed it roughly every 0.27s instead of every 120s\). That trigger-timestamp defect has already been filed/fixed separately. While reviewing the code this hot job exercises, a secondary, independent inefficiency was found in ClusterControl.getPauseControlForRead\(\) that is worth fixing on its own merits, since it sits on a path called very frequently regardless of the trigger bug. On every cache hit, it reconstructs a full GlideRecord purely to hand the caller a read-only view. The two known callers only ever read scalar state off the result. Neither caller updates the record, dot-walks to related records, or otherwise needs live GlideRecord semantics — both only need PAUSED and optionally PAUSE\_COUNT, plus an exists/valid check. The cache already holds a raw table snapshot; rebuilding a GlideRecordFactory/ GlideRecordITable object graph around it on every call is unnecessary allocation and CPU work for something that could be served from a tiny cached immutable value object computed once when the cache is populated.

</td><td>

 

</td></tr><tr><td>

System Update Sets

 PRB2023588

</td><td>

Execution tracker doesn't complete when previewing a batch update set that has two child update sets with the same name

</td><td>

When a batch update set with two child update sets of the same name is previewed, one of the execution trackers stays in the Pending state indefinitely. The preview completes for each child update set, but any process that waits for all trackers to finish never sees the preview as complete.

</td><td>

1.  Import or create a batch update set with two child update sets that have the same name.
2.  Run the preview.
3.  Open the sys\_execution\_tracker table.

 Expected behavior: All related execution trackers are in a successful state.

 Actual behavior: One of the execution trackers stays in the Pending state.

</td></tr><tr><td>

Tables and Columns Data Dictionary

 PRB2036958

</td><td>

A reference field with a coalesce function causes multiple issues, including missing records in the list view

</td><td>

Adding a reference field with the 'glidefunction:coalesce\(\)' function causes multiple issues for the table. First, records show 'Record not found' after saving or trying to open. Second, records are not listed in the list view.

</td><td>

1.  Create a table.
2.  Create a field with the following properties:
    -   Type = Reference
    -   Display = True
    -   Reference = sys\_user
3.  Create another field with the following properties:
    -   Type = Reference
    -   Function field = True
    -   Reference = cmn\_department
    -   Function definition = glidefunction:coalesce\(&lt;column\_name\_for\_user\_reference&gt;.department, ''\)
4.  Navigate to the table.
5.  Select **New** to create a record.
6.  Add any random value to the **User** reference field, such as 'Abel Tuter'.
7.  Right-click \(or press and hold\) on the header.
8.  Select **Save**.

Observe the error: 'Record not found'.

9.  Navigate to the table again.
10. Ensure that both the **User Department** reference and **User** reference fields are added in the list view.

Observe that no records are listed.

11. Personalize the columns in the list view and remove the **User Department** reference field.

Observe that the records are listed.

12. Attempt to open a record.

 Observe the message 'Record not found'.

</td></tr><tr><td>

Tables and Columns Data Dictionary

 PRB2037994

</td><td>

The GlideElement 'ge' is null when loading a picklist via xmlhttp.do and the null guard is missing before ge.getED\(\)

</td><td>

A user navigating a form can trigger an AJAX request to xmlhttp.do to load a choice/picklist field. The platform PickList processor calls XMLChoiceListSerializer.getChoiceList\(\) to serialize the choice options, but the GlideElement parameter 'ge' is null at line 50 of XMLChoiceListSerializer.java when getED\(\) is invoked on it. The NullPointerException propagates up through the XMLHttpProcessor / PickList stack and surfaces as a 500 error on the xmlhttp.do AJAX response, causing the choice field drop-down list to fail to populate.

</td><td>

1.  Navigate to a form that contains a choice/picklist field where the underlying field or table may be inaccessible or the field name is invalid.
2.  Check the browser network tab.

Observe that the xmlhttp.do AJAX call for the picklist field returns a 500 error.

3.  In App Log, apply the following filter: Level=Error, Message contains 'ge' is null and/or XMLChoiceListSerializer.

 Observe that the choice field drop-down list appears empty or fails to render in the UI.

</td></tr><tr><td>

Transaction Management

 PRB2070744

</td><td>

There's a StackOverflowError during the cancellation of transactions

</td><td>

In a recent upgrade, exhaustion of the DBConnection pool caused several upgrade threads to be cancelled, leading to unexpected failures and issues after the upgrade. However, during the cancellation, there are StackOverflow errors. It's not clear whether these errors affected the upgrade itself, but they should be addressed.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2094765

</td><td>

The default thread pool shouldn't survive when GIG is enabled

</td><td>

There's elevated CPU/context-switch overhead on GIG-enabled nodes, scaling with the idle default thread count and transaction rate. There's no functional/correctness impact — it's wasted CPU from idle threads participating in the work-stealing wakeup.

</td><td>

1.  Set property gig.glide.enable to true on an instance.
2.  Access /threads.do on the instance in a browser.

 Expected behavior: There shouldn't be any default threads visible on the page.

 Actual behavior: Default threads survive and can be seen on the page.

</td></tr><tr><td>

Transaction Management

 PRB2098679

</td><td>

Add a UI/API identifier in transaction logs for each request with GIG ON

</td><td>

With GIG enabled, every request is executed on the same fixed thread pool, so all transactions look the same in the localhost logs. Nothing on the \*\*\* end line says whether a transaction was a UI request or an API request. That makes debugging and observability harder: triaging slow or failing transactions, Splunk queries, and comparing UI and API latency or volume on an instance all depend on telling the two apart.

</td><td>

1.  Access any page in any GIG-enabled instance.
2.  Check localhost logs for that transaction.

 Since all the requests are executed on fixed thread pool, there's no way to tell if the request was a UI request or API request.

</td></tr><tr><td>

Transaction Management

 PRB2102855

</td><td>

A connection closed with an unread request body is never removed from the pool or replaced

</td><td>

When a GIG-client HTTP connection closes locally while a request with an unread body is in flight, the failure cleanup stops part-way. Receiver.onFailure re-throws the RuntimeException while draining the unread request body, so the receiver isn't removed, the channel isn't released, and the pool is never told the connection closed. The pool keeps counting the dead connection and never creates a replacement. No WARN or ERROR is logged; Jetty logs the escaped exception at DEBUG only. The likelihood is low on its own. A local close with an unread body happens mainly when the pool is stopped or torn down, where the pool is discarded anyway. Only a RuntimeException or an error causes escape; remote EOF fails with an IOException and is caught. A RuntimeException from the parser on a live connection with an unread body would take the same path and leave the connection open.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2153979

</td><td>

A gateway fixed thread pool expires idle threads after a 60s, so requests on quiet nodes run on cold threads

</td><td>

 

</td><td>

 

</td></tr><tr><td>

UI Field Administration

 PRB2083293

</td><td>

Date Picker 'Now' falls back to the default timezone instead of the user's actual timezone for external users

</td><td>

Date Picker 'Now' picks the date and time of the instance, even though the user is added to a different time zone. This issue occurs only for the external users.

</td><td>

1.  Open an instance.
2.  Impersonate an external user.
3.  Open this URL with date picker: https://&lt;instance&gt;.service-now.com/now/test-experience/date-picker-test-page.
4.  Select the calendar.
5.  Select **Now**.

Observe that the time is the default time on which the instance is running.

6.  Impersonate an internal user.
7.  Open this URL with date picker: https://&lt;instance&gt;.service-now.com/now/test-experience/date-picker-test-page.
8.  Select the calendar.
9.  Select **Now**.

Observe that it picks the correct time of the timezone from the sys\_user profile.


 Expected behavior: The date time picker always captures the time from the user's preferred timezone on sys\_user profile.

 Actual behavior: It picks the default timezone of the system for external users.

</td></tr><tr><td>

UI Field Administration

 PRB2104012

</td><td>

The TinyMCE editor iframe has no title in Brazil, and the frame does not have an accessible name \(axe frame-title, WCAG 4.1.2\)

</td><td>

 

</td><td>

1.  Log in to an instance as an admin.
2.  Open the CRM Workspace.
3.  Open the case.
4.  In the Activity Stream 'Compose', select **Comments**.
5.  Select the editor.
6.  Right-click \(or select and hold\) inside the editor area.
7.  Choose **Inspect**.
8.  In the Elements panel, select the parent **&lt;iframe class='tox-edit-area\_\_iframe'&gt;**.
9.  Look at the iframe's attributes, and at Computed Properties.

Observe the name in the Accessibility pane.

10. Run an AXE DevTools scan.
11. Select the pop out in the modeless window.
12. Repeat steps 1 to 10 for the editor inside the modeless.

 Expected behavior: The editor iframe has a non-empty accessible name, as it does on Australia \(title='Rich Text Area'\), both inline and in the modeless. AXE reports no frame-title violation.

 Actual behavior: In Brazil, iframe.tox-edit-area\_\_iframe has no title attribute. Its computed accessible name is empty, inline and in the modeless. AXE reports frame-title on both iframes. On Australia, the same steps pass.

</td></tr><tr><td>

UI Field Administration

 PRB2137850

</td><td>

Choice list specifications don't appear in UI26 record page for fields

</td><td>

'Configure choice list specifications' and the **Suggestion bulb** icon should appear for the fields supported in UI16 in LIT as well.

</td><td>

1.  As an admin, open a UI26 record.
2.  Configure choice list specifications with suggestion=option for any integer string or choice field.

Observe that the **Bulb** icon doesn't appear.

3.  As an admin, open a UI16 record page.
4.  Configure choice list specifications with suggestion=option for any integer string or choice field.

 Observe that the **Bulb** icon appears for picking up suggestions.

</td></tr><tr><td>

UI Field Administration

 PRB2143018

</td><td>

Character-limit field messages can't be disabled

</td><td>

 

</td><td>

1.  Initiate any base instance.
2.  Proceed to any workspace by navigating through **Workspaces** &gt; **Service Operations Workspace \(SOW\)** &gt; **List** &gt; **Incidents** &gt; **New**.
3.  Select fields like **Short Description** and **Number**.

Observe the field messages.


 Expected behavior: Users are provided an option to enable or disable field messages.

 Actual behavior: Field messages regarding character limitation are displayed for input fields. These messages may clutter the form view.

</td></tr><tr><td>

Universal Request

 PRB2107555

</td><td>

Universal Request Activity comments aren't displayed in the correct chronological order on the portal page

</td><td>

After a user selects **Create Incident** on a universal request or **Transfer** on an HR case, activities in the Universal Request Activity section on the portal aren't sorted by timestamp. Comment timestamps may also be incorrect.

</td><td>

1.  Create a universal request and add the comment '001'.
2.  Select **Create Incident** and add the comment '002'.

Observe that the comments in the 'Universal Request Activity' section on the portal aren't displayed in timestamp order.

3.  Open the incident record.
4.  Set the **Assigned To** field to an information technology \(IT\) routing agent.
5.  Impersonate the IT routing agent.
6.  Open the incident and select **Transfer**.
7.  Transfer it to HR and add the transfer note '003'.
8.  End the impersonation.
9.  Open the HR case.
10. Set the **Assigned To** field to an admin.
11. Select **Transfer**.
12. Transfer the case to the IT department and add the transfer note '004'.

 Observe that the activities in the 'Universal Request Activity' section on the portal aren't displayed in chronological order, and the comment timestamps are incorrect.

</td></tr><tr><td>

Upgrade Center

 PRB2057189

</td><td>

Running the 'Migrate Zip Sys Attachments to AES' migration job gets a 'ClassUtil - class not found' error

</td><td>

An error displays: '\*\*\* ERROR \*\*\* ClassUtil - class not found: com.glide.app\_store.io. SysAttachmentZip MigrationGlideJob \*\*\* ERROR \*\*\* Cannot load job class: com.glide.app\_store.io. SysAttachmentZip MigrationGlideJob, job cannot be run'.

</td><td>

1.  Run the 'Migrate Zip Sys Attachments to AES' migration job.
2.  After sys\_trigger is executed, check the localhost log for an error.

 Expected behavior: The localhost has 'SysAttachmentZipMigrationGlideJob Sys Attachment Zip migration is successful'.

 Actual behavior: An error occurs.

</td></tr><tr><td>

Upgrade Center

 PRB2118492

</td><td>

A plan can't be processed when glide.upgrade.plan.instance\_type = builder

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Upgrade Center

 PRB2140323

</td><td>

The StackOverflow in NoMetadataColumnManager during node startup causes an instance outage

</td><td>

 

</td><td>

-

</td></tr><tr><td>

Upgrade Monitor

 PRB2099412

</td><td>

Skipped records display an incorrect count in Australia's Upgrade Monitor

</td><td>

Skipped records in Upgrade Monitor display incorrectly. Selecting the 'Total' hyperlink gives correct results.

</td><td>

 

</td></tr><tr><td>

User Authentication

 PRB2092675

</td><td>

'Click to copy password' is hard-coded, so it doesn't translate

</td><td>

 

</td><td>

1.  Navigate to a user.
2.  Select any record.
3.  Set the password.
4.  Select the **Copy Password** icon.

 Observe that the phrase 'Click to copy password' appears in English, regardless of the system language.

</td></tr><tr><td>

User Authentication

 PRB2139583

</td><td>

Client script and macro parity on Lux

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB1661185

</td><td>

Loading a UX Framework page fragment runs N+1 queries against the sys\_ui\_message table

</td><td>

With multiple language plugins installed, the first load of any page runs a separate database query against sys\_ui\_message for each translated message. The queries appear in the api/now/uxframework /macroponent\_drivers request and stop once the UX Framework metadata is cached after the first view.

</td><td>

1.  Provision an instance with multiple language plugins installed.
2.  Load any page for the first time, because the UX Framework metadata is cached after the first view.

 Notice that the api/now/uxframework/macroponent\_drivers request runs database queries against the sys\_ui\_message table.

</td></tr><tr><td>

UX Framework

 PRB1974612

 [KB2810719](https://hi.service-now.com/kb_view.do?sysparm_article=KB2810719)

</td><td>

Expired user session keeps sending requests to the /now/uxframework/scripted\_route\_conditions endpoint, resulting exception from PageFragmentRESTService.java in syslog

</td><td>

In a Zurich hotfix, a workspace left open in the browser after the user's session expires keeps sending requests to the /now/uxframework/scripted\_route\_conditions endpoint. Because these requests reach the server as a guest user, the UX Framework blocks the unauthenticated access and logs a PageFragmentRESTService exception in syslog.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UX Framework

 PRB2020299

</td><td>

An OpenFrame API race condition causes incorrect tab content rendering in Customer Service Management workspace

</td><td>

When openServiceNowForm is called and openInteraction follows before the first screen fully loads, the active interaction tab switches to 'Details' but shows the content of the previously opened sys\_user record. The issue is intermittent but reproducible.

</td><td>

Provision an instance with the Customer Service Management demo data installed.

 1.  Import the sys\_ui\_page and sn\_openframe\_configuration files that add the iframe to the console.
2.  Impersonate Abel Tuter.
3.  Navigate to CSM Workspace.
4.  Open Chrome Developer Tools and navigate to the 'Console' tab.
5.  Switch the JavaScript execution context to the iframe.
6.  Run a script that calls openServiceNowForm for a sys\_user record, followed immediately by openInteraction for the same interaction.

 Observe that the 'Details' tab shows the content of the 'User' tab. The issue is intermittent but reproducible most of the time.

</td></tr><tr><td>

UX Framework

 PRB2039203

</td><td>

Browser title in a UI Builder workspace shows the URL path instead of the side navigation label

</td><td>

In a workspace experience created in UI Builder, opening a list page or switching between side navigation items shows the URL path in the browser title instead of the configured label. The problem is most noticeable when the label differs from the URL path, or when label translations are configured and a non-English language is used.

</td><td>

1.  In UI Builder, create a workspace experience.
2.  Create three list pages with the 'List Page Template' template.
3.  In the experience settings, navigate to 'Side navigation'.
4.  Create three URL paths using the three list pages, each with a **Label** value that differs from its URL path.
5.  Open any of the three list page URLs and check the browser title.

Notice that the browser title shows the URL path instead of the label.

6.  Navigate to another side navigation item, and then navigate back to the first one.

 Expected behavior: The browser title shows the label.

 Actual behavior: The browser title shows the URL path, although not on every attempt.

</td></tr><tr><td>

UX Framework

 PRB2071698

</td><td>

Any error from the question wizard triggers false positive and 'running transactions' message and it stays forever in Catalog Builder

</td><td>

 

</td><td>

1.  Navigate to Catalog Builder.
2.  Create a catalog item.
3.  Choose a template.
4.  Tab into the 'Question' tab.
5.  Select **Insert new question**.
6.  Open the **Mandatory** field and create a question.
7.  Select **Insert question** again and try creating question with same name.

Observe that it throws a duplicate question error, which is expected.

8.  Close the question pop-up.

 Observe that the running transaction message on the screen remains stuck.

</td></tr><tr><td>

UX Framework

 PRB2081413

</td><td>

The 'Attachment' page opens in the background

</td><td>

 

</td><td>

1.  Configure a tab component in a record page.
2.  Create an event that's triggered when the tab collapses.
3.  Trigger the event conditionally \(Condition: Collapsed = false\).

 Expected behavior: On the selection of the tab component, the event should be fired.

 Actual behavior: The event isn't fired.

</td></tr><tr><td>

UX Framework

 PRB2139188

</td><td>

The AI Experience configuration/theme REST endpoints return a 403 for external \(snc\_external\) users

</td><td>

External users are unable to open the MyNow portal, and the configuration and theme do not render.

</td><td>

1.  Ensure the honor flag is on.
2.  Authenticate as a user with the role 'snc\_external' \(oauth\_user granted\).
3.  GET /api/now/aix/config/\{urlSuffix\} and /theme-data/\{urlSuffix\}.

 Expected behavior: A 200 occurs.

 Actual behavior: A 403 occurs, and external users cannot open the MyNow portal. The configuration and theme fail to load.

</td></tr><tr><td>

UX Framework

 PRB2143658

</td><td>

Survey Center/IPS updates for the December release

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Vault Console

 PRB2111245

</td><td>

Guided setup doesn't show existing data classes under 'Other Classes', even though the user already has them classified

</td><td>

The user already has data classifications configured. However, in the Guided Vault setup, these existing classes aren't shown under 'Other Classes' in the 'Current Application Classes' tree. Only the Customer Service Management / Install Base Management hierarchy is displayed.

</td><td>

1.  Confirm that data classes exist under **Data Privacy** &gt; **Classification** \(for example, Confidential, HR PII, Internal, Public, and Restricted\).
2.  Open **Vault Console** &gt; **Guided Vault: Customer Service Management**.
3.  Proceed to the 'Preview data classification' step.
4.  In the 'Current Application Classes' tree, expand the classes.
5.  Check the 'Other Classes' section.

 Observe that the pre-existing customer classifications aren't listed under 'Other Classes'.

</td></tr><tr><td>

Vault Console

 PRB2111249

</td><td>

During guided setup, the 'Protect data' page hangs after classification, and the table isn't populated after refresh

</td><td>

The Guided Vault classification step completes successfully. However, the 'Protect data' page doesn't load and waits for about 5 minutes. After selecting the **Refresh** button on the right side of the page, the classes load, but the table isn't populated.

</td><td>

1.  Open **Vault Console** &gt; **Guided Vault: Customer Service Management**.
2.  Complete the classification step successfully.
3.  Proceed to the 'Protect data' page.

Observe that the page doesn't load and waits for about 5 minutes.

4.  Select the **Refresh** button on the right side of the page.

 Observe that the classes load, but the table isn't populated.

</td></tr><tr><td>

Vault Console

 PRB2111250

</td><td>

On the Classifications page, the second graph doesn't load

</td><td>

 

</td><td>

1.  Open **Vault Console** &gt; **Data Privacy** &gt; **Classification**.
2.  Check the charts on the Classifications page.

 Observe that the second graph doesn't load.

</td></tr><tr><td>

Vault Console

 PRB2112801

</td><td>

The AI insights summary card is available, but it shows an error

</td><td>

If the skill is de-activated, the same error is shown. The info message needs to be updated to activate the skill.

</td><td>

1.  Provision an instance with 3.1.1 and ServiceNow Otto for Vault 2.2.2 installed.
2.  Open the vault console home page.

 Observe that the AI insights summary card is available, but it shows an error.

</td></tr><tr><td>

Vault Console

 PRB2112833

</td><td>

There are graph issues in AI Insights

</td><td>

If two tables have the same display name, the insights of both tables are combined into a single bar. For other graphs, the display\_name and sys\_id combination is shown. Also, if there's no channel name, then an empty x-axis label is shown.

</td><td>

 

</td></tr><tr><td>

Vault Console

 PRB2113633

</td><td>

Classification drill-down charts lack loading indicators, fail to load some pages, and cut off donut chart content

</td><td>

On classifiable data drill-down charts, no loading indicator appears when filters are applied or a different page is opened. For vault admins and auditors, data fails to load on some pages \(roughly every 800 to 1,000 records\). On classified data drill-down charts, donut chart content isn't fully visible and has no tooltip.

</td><td>

 

</td></tr><tr><td>

Vault Console

 PRB2121188

</td><td>

Data discovery drilldowns in the Vault Console are missing job names and donut count labels, and chart legends are inconsistent

</td><td>

In the Vault Console, the 'Discovered data' drilldown can list multiple rows with the same pattern and dictionary entry. Without the job name, which the classic list shows, users can't tell why the rows repeat.

</td><td>

Navigate to the Vault Console and view the discovery drilldowns.

 Observe that rows in the 'Discovered data' drilldown with the same pattern and dictionary entry don't show the job name. Notice that the 'Discovery status' donut has no count label, and counts and legends aren't consistent across home page graphs.

</td></tr><tr><td>

Vault Console

 PRB2125654

</td><td>

Skipping the classifying data step in Guided Vault doesn't show a confirmation modal

</td><td>

In the Vault Console's Guided Vault, selecting the button to skip the classifying data step skips it without a confirmation modal. A confirmation modal should appear before the user continues.

</td><td>

1.  Navigate to **Vault Console** &gt; **Guided Vault**.
2.  Navigate to the classifying data step.
3.  Select the button to skip the classifying data step.

 Expected behavior: A confirmation modal appears before the user continues.

 Actual behavior: The step is skipped without a confirmation modal.

</td></tr><tr><td>

Vault Console

 PRB2139169

</td><td>

The tools 'Classes protected' graph shows the 'Visualization has not been configured' message

</td><td>

The message is displayed when no classifications are present in privacy. The 'No data available' message should be displayed instead.

</td><td>

1.  Make sure the Privacy Classification tree is empty.
2.  Navigate to the Vault console home page.
3.  Open the tools graph.
4.  Check the 'Classes protected' graph.

 Observe that the following message is displayed: 'This visualization has not been configured yet. Contact your administrator.'

</td></tr><tr><td>

Virtual Agent

 PRB2078362

</td><td>

The getUnreadConversationCount query \(sys\_cs\_message \_last\_read\) uses OR of NULL-check and field comparison, which may defeat index usage

</td><td>

LastReadMessageDaoImpl .getUnreadConversationCount\(\) filters on last\_read\_message\_id IS NULL OR last\_read\_message \_id.serial\_number is less than last\_received\_message \_id.serial\_number. The OR was introduced to correctly count notification-type rows \(where last\_read\_message\_id is legitimately always NULL, despite being marked mandatory in the dictionary\).

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2094376

</td><td>

The Voice Interaction API /messages endpoint returns HTTP 500 for agent messages that are saved but not delivered, and retries return 200 without delivering them

</td><td>

When an agent with the awa\_manager role opens a live voice interaction in the workspace, an extra Observer member is added for that agent. The API then rejects the agent's messages with HTTP 500 'Exception occurred while adding the message: User can not send message', but the messages are saved and don't appear in the live Conversation panel. Retrying returns HTTP 200 without delivering the message, and the issue occurs only when the integration user lacks the admin or interaction\_admin role.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2095470

</td><td>

Voice Interaction API shows agent messages out of spoken order in the call transcript

</td><td>

When a partner integration posts call utterances to the Voice Interaction API, the 'Call transcript' tab shows agent messages after caller messages that were spoken later. Agent messages are ordered by when the instance processed them rather than when they were spoken, and they stay in Pending status.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2107999

</td><td>

UPDATE\_CONTEXT\_VARS doesn't work when used immediately after CREATE\_CONVERSATION.

</td><td>

 

</td><td>

1.  Create a conversation using the CREATE\_CONVERSATION action.
2.  Try to update context variables using UPDATE\_CONTEXT\_VARS immediately after creating conversation.

 Observe that it throws an error. Context variables should be updated without any error.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2101107

</td><td>

Embedded Enhanced Chat plugin isn't included in the base instance

</td><td>

The Embedded Enhanced Chat plugin \(com.embedded\_ enhanced\_chat\) isn't included in the base instance, so it doesn't appear in the list of plugins.

</td><td>

1.  Navigate to v\_plugin\_list.do.
2.  Search for com.embedded\_ enhanced\_chat.

 Expected behavior: The Embedded Enhanced Chat plugin is included in the base instance.

 Actual behavior: The plugin isn't in the list.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2101579

</td><td>

In Enhanced Chat, after 'New chat', an attached file is stored under the previous conversation and Doc Q&amp;A doesn't start

</td><td>

DocQAIT. exitsDocQABy ClickingHeader CancelButton fails at DocQAIT.java:105 \(30s timeout waiting for the **Cancel** button\). Without a workaround, it failed in three of six runs there: two of two after 'New chat', and one of four without it.

</td><td>

1.  Open the panel on a conversation with messages.
2.  Select **New chat**.
3.  Attach a file.

 Expected behavior: Users see DocQnA topic at start.

 Actual behavior: A file appears and nothing follows.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2102644

</td><td>

The Doc Q&amp;A and **Web Search** icon in the chat panel is missing when entering these modes

</td><td>

This issue was observed in Brazil, but is visible as expected in Australia.

</td><td>

1.  Open /esc where the Enhanced Chat is enabled on a portal.
2.  Ensure to enable the doc Q&amp;A and web search feature enable in the assistant page.
3.  On the Enhanced chat input area, select the **Attachment** icon / **Web search** icon.

 Expected behavior: There should be a proper icon next to 'Ready for web' search message in the chat panel.

 Actual behavior: The icons are missing on a Brazil instance but visible in an Australia instance.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2136845

</td><td>

Embedded enhanced chat doesn't pass language correctly

</td><td>

 

</td><td>

In an embedded implementation, pass the session language.

 Observe the English, which is not the specified language.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2142810

</td><td>

The legacy NLU web client renders links within the web client iframe instead of opening a new tab

</td><td>

 

</td><td>

1.  Enable the legacy NLU web client.
2.  Create an NLU topic with a script that returns a link.
3.  Navigate to /esc \(or whichever portal has the legacy NLU client\).
4.  Run the topic.
5.  Select the link in the response.

 Expected behavior: The link brings the user to a new tab.

 Actual behavior: The link opens up in web client iframe.

</td></tr><tr><td>

Visual Task Boards

 PRB2099691

</td><td>

The report on vtb\_card table fails with the message, 'Access to this content denied based on report\_view ACLs,' despite the ACL passing

</td><td>

 

</td><td>

1.  Open an Australia instance.
2.  Try to access a VTB based report using a user with the read access to those tables.

 Notice that the report does not display despite the user passing the Deny Unless ACL.

</td></tr><tr><td>

Visual Task Boards

 PRB2118361

</td><td>

The checklist item actions are distorted

</td><td>

 

</td><td>

1.  Create a data driven board.
2.  Open a card.
3.  Add a checklist item.

 Observe that the checklist item actions look distorted.

</td></tr><tr><td>

Work Order Management

 PRB2081978

 [KB3221425](https://hi.service-now.com/kb_view.do?sysparm_article=KB3221425)

</td><td>

An issue breaks Field Service Management \(FSM\) time card creation on work order tasks \(WOT\)

</td><td>

Field technicians report that time card entries aren't created when using the record time feature on WOTs after an upgrade was applied. Investigation identified a code change in the TimeRecordingHelper Script Include where getRefRecord\(\) calls were replaced by a new getTaskRecord\(\) function, which fails to resolve task records correctly. This causes the business rule condition to evaluate as false, preventing time card creation. The issue started immediately after patch deployment.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Work Order Management

 PRB2116003

</td><td>

Google requests don't work when referrer URLs are enabled

</td><td>

With referrer URLs enabled on the Google Maps console and \*/service-now.com/\* in the allowed list, a travel estimates request sent via Dynamic Scheduling or the FSMMapProviderAPI script include throws an error.

</td><td>

1.  Enable referrer URLs on the Google Maps console.
2.  Add \*/service-now.com/\* as a referrer URL in the allowed links list.
3.  Send a travel estimates Google request, either via Dynamic Scheduling or the FSMMapProviderAPI script include.

 Expected behavior: Google request doesn't throw errors. It returns a response with the 200 status code and valid travel estimates data.

 Actual behavior: Google request throws an error and the 'Using straight line estimation because retrieving distance matrix from Google Maps API got an exception.' message can be found in the system logs.

</td></tr><tr><td>

Workplace Calendar Synchronization

 PRB2108242

</td><td>

A yearly recurring reservation created via REST API gets weekly dates and fails to sync to Outlook with 'Invalid recurrence type: absoluteYearly'

</td><td>

 

</td><td>

1.  Use an Outlook \(Microsoft Graph\) synced room whose module allows recurring reservations, with no active virtual meeting provider and 'Apply to shift' off.
2.  As a WSD user, call POST /api/sn\_wsd\_rsv/v2/recurring\_reservation/create\_series.

Observe that the API returns 200 and creates the series.

3.  Check the dates of the two occurrences.
4.  Open the Create sync event for the series in sn\_wsd\_rsvsync\_event.

 Expected behavior: Occurrences are one year apart and the yearly series is created in Outlook, the same as daily, weekly and monthly series.

 Actual behavior: A yearly recurring series created through the REST API gets weekly dates instead of yearly dates. On an Outlook-synced room, the series is not created in Outlook. The sync event fails with 'Invalid recurrence type: absoluteYearly' and the reservations stay in 'Awaiting confirmation'.

</td></tr><tr><td>

Workplace Central Event Planner

 PRB2088158

</td><td>

'Schedule' view time navigation arrows don't work for dates more than 2 months in the future

</td><td>

The 'Schedule' view should move forwards or backwards through the selected time intervals when the arrows are selected \(30 or 60 minutes\). However, the arrows don't function as expected and the displayed time doesn't change. The view appears to become unresponsive to the time navigation controls. The issue is consistently reproducible when the selected date is more than two months in the future. The issue occurs in both '1 Hour' view and '30 Minute' view. The 'Week' view isn't affected and behaves as expected.

</td><td>

 

</td></tr><tr><td>

Workplace Core

 PRB2145307

</td><td>

A yearly recurring reservation created via REST API gets weekly dates and fails to sync to Outlook with 'Invalid recurrence type: absoluteYearly'

</td><td>

A yearly recurring series created through the REST API gets weekly dates instead of yearly dates, for example 10 Nov 2026 and then 17 Nov 2026. On an Outlook-synced room, the series is not created in Outlook. The sync event fails with 'Invalid recurrence type: absoluteYearly' and the reservations stay in 'Awaiting confirmation'.

</td><td>

1.  Use an Outlook \(Microsoft Graph\) synced room whose module allows recurring reservations, with no active virtual meeting provider and 'Apply to shift' off.
2.  As a WSD user, call the API.

Observe that the API returns 200 and creates the series.

3.  Check the dates of the two occurrences.
4.  Open the Create sync event for the series in sn\_wsd\_rsvsync\_event.

 Observe the Outlook calendar.

</td></tr><tr><td>

Workplace Reservation Management

 PRB2112219

</td><td>

In 'Browse near a person', 'Card' and 'Schedule' display only the first page of spaces, and the rest never load

</td><td>

In 'Browse near a person', the 'Card' and 'Schedule' views list only the first page of available spaces \(the 'default page size' setting, such as 3 or 6\) and never load the rest. The list says 'Showing N results' as if it were complete, and there is no **Show more** button. In 'Browse all', the same search keeps loading pages until the list is complete. Map view loads every space on the floor, so a space that is missing from 'Card' and 'Schedule' can still be booked from the map. An employee booking near a colleague sees only the closest few spaces and cannot see or select the others. If those few do not fit \(capacity, services, time\), or the user wants several desks near the colleague, the other free spaces aren't reachable in 'Card' and 'Schedule', and the user isn't told that more exist. All matching spaces should load as the user scrolls, as in 'Browse all'.

</td><td>

 

</td></tr><tr><td>

Workplace Reservation Management

 PRB2113945

</td><td>

Invitees receive an iCalendar \(.ics\) with the 'series canceled' email, but opening it adds the cancelled series to their calendar

</td><td>

When the organizer cancels a recurring reservation series, each invitee gets the email '&lt;Organizer&gt; has canceled their reservation series for ...'. This email has a calendar.ics attached. The file is an ordinary 'add this event' file, so an invitee who opens it adds the cancelled series to their calendar. The organizer's own cancel email \('Reservation series was canceled for ...'\) correctly has no .ics.

</td><td>

 

</td></tr><tr><td>

Workplace Reservation Management

 PRB2117428

</td><td>

Users are not warned when adding too many attendees

</td><td>

 

</td><td>

1.  Allow invitees '=true'.
2.  Allow attendees based 'search=true'.
3.  Create a reservation.
4.  Only add visitors.

Observe that there is no warning about the capacity.

5.  Create a reservation.
6.  Only add colleagues.

 Observe that there is no warning about the capacity.

</td></tr><tr><td>

Workplace Reservation Management

 PRB2123123

</td><td>

After adding invitees, the availability status of invitees is blank for different date/time formats

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Workspace List Menu

 PRB2098914

</td><td>

Presentational List scrolls automatically to the top when records are selected towards the bottom of the list

</td><td>

 

</td><td>

1.  Navigate to any workspace which uses Presentational List.
2.  Select the records towards the end of the list on the same page.

 Notice that once the record is selected, the list automatically scrolls to the top.

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Brazil Patch 3m](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/bp3m-release-notes.md)
-   [Brazil Patch 3 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241719)
-   [Brazil Patch 3 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240034)
-   [Brazil Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-3.md)
-   [Brazil Patch 2m W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241725)
-   [Brazil Patch 2m W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240031)
-   [Brazil Patch 2 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241721)
-   [Brazil Patch 2 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3240033)
-   [Brazil Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-2.md)
-   [Brazil Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-1.md)
-   [Brazil security and notable fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-security-notables.md)
-   [All other Brazil fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-all-other-fixes.md)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/available-versions.md)

