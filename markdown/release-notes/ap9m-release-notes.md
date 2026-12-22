---
title: Australia Patch 9m
description: The Australia Patch 9m release contains important problem fixes via \[regular patch name\] and updates to compatible ServiceNow Store applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/ap9m-release-notes.html
release: australia
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 172
breadcrumb: [Patches and hotfixes]
---

# Australia Patch 9m

The Australia Patch 9m release contains important problem fixes via \[regular patch name\] and updates to compatible ServiceNow Store applications.

-   **Australia Patch 9m was released on December 22, 2026.**
    -   Build date: 12-17-2026\_1626
    -   Build tag: glide-australia-02-11-2026\_\_patch9m-12-08-2026

## Monthly "m" releases

Monthly "m" releases are now available for your ServiceNow AI Platform® instances. These releases, which are identified by an "m" in the release name, contain everything from the base family patches, the latest version of all AI applications, and those apps' supporting non-AI application dependencies.

**Important:** This ServiceNow® release is not available for ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

Australia Patch 9m includes 209 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

## Overview

\[Omitted image "prb-chart-ap9m.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Australia Patch 9m includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Australia Patch 9m, refer to [KB3242842](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3242842).

## Changes in Australia Patch 9m

-   **[Redact sensitive data from documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/servicenow-platform/data-redaction-documents.md)**

    To hide the Redact PDF button and menu item for plain attachments in Document Viewer, set the **com.snc.documentviewer.attachment\_redaction.enabled** property System Property \[sys\_properties\] table to `false`. \(Document Management documents aren't affected. Takes effect after the page is reloaded.\)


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

Email Notifications

 PRB2088516

</td><td>

Response templates aren't appearing in 'Apply response templates' \(3-dot picker\) when replying to an email in Interaction/CSM Workspace

</td><td>

When a user selects **Reply** on an existing email in the workspace email composer, response templates configured for the parent table don't appear in the 'Apply response templates' \(3-dot menu\) picker, though they display correctly in the right-side 'Response Templates' panel. Reproducible on instances post-Australia and not specific to any custom configuration, group visibility setup, or table.

</td><td>

 

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2100398

</td><td>

Next Experience shell displays a stale 'Leave page' prompt after saving a classic form when the browser doesn't fire unload

</td><td>

After a classic form inside the Next Experience shell is submitted, the next shell navigation or redirect can show the 'Leave page' unsaved-changes prompt although nothing is unsaved. Records save correctly; the prompt is the only problem. Only some users are affected: Chromium-based browsers \(Chrome, Edge\) where the page unload event has been turned off as part of Chromium's gradual unload phase-out. It's not reproducible in Firefox.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Component API

 PRB2056137

</td><td>

In Data Visualization, the 'Not used in any dashboard' card displays incorrect metrics

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Portal Core Widgets

 PRB2082183

</td><td>

The **Send** button in the search bar is enabled even when the cursor is pointed outside search bar with no text in it

</td><td>

The **Send** button inside the 'Typeahead search' widget in the Employee Center homepage remains enabled after the search text is cleared and the mouse pointer is moved outside of the **Search** field.

</td><td>

 

</td></tr><tr><td>

Table Administration and Data Management

 PRB2032949

 [KB3158455](https://hi.service-now.com/kb_view.do?sysparm_article=KB3158455)

</td><td>

Online alter isn't selected if there's a type change through an update set, causing rapid WAL growth

</td><td>

The 'Fix Shadow Table Schema' job triggers the following alter on shadow tables failing and retrying in a loop: 'ALTER TABLE sh$sn\_ind\_tmt\_orm\_product ALTER COLUMN 'u\_product\_order\_item\_id' TYPE SNCVARCHAR\(40\) INT --&gt; SNCVARCHAR\(40\) failing due to impactful\_transaction\_timeout '. As it's failing and retrying in a loop, it causes DB growth to navigate to 90%. It is almost recurring at an interval of every couple of days. Sometimes the job is killed and sometimes it automatically finishes after ~12 hours.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UI Field Administration

 PRB2002879

</td><td>

A staged value change isn't working for styling changes to content in the **html-editor** field

</td><td>

The normalized field value used for comparison leverages textContent, which doesn't account for style changes.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2084728

 [KB3237302](https://hi.service-now.com/kb_view.do?sysparm_article=KB3237302)

</td><td>

There's broken workspaces and dashboards and issues with plugin functionality after an instance clone

</td><td>

Dashboard and data visualization library has been broken after instance clone. This occurs under the following conditions: Instance clone is from the Australia version to the Zurich version \(or vice versa\); it excludes attachment data.

</td><td>

Refer to the listed KB article for details.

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

Access Analyzer's Access Auditor Suite currently runs all 8 scan checks \(Inactive users with assigned roles, External users with access to classified data, Empty ACL, Dormant user account, ACLs with entirely invalid roles, Access controls on UI Page, Access controls on Tables, Access controls on CCSI\). These checks must be turned off instance-wide until the scan-performance root cause is fixed. The action is to turn off all 8 scan checks \(and their scheduled jobs\) suite-wide.

</td><td>

 

</td></tr><tr><td>

Access Control

 PRB2087294

</td><td>

A public page in ServiceNow isn't accessible for unauthenticated users in a different language than English

</td><td>

With non-English languages, the survey form isn't loading on the portal and displays an error: 'Buď nejste oprávněni, nebo záznam není platný'. In English it means, 'Either you are not authorized or the entry is not valid for guest/external users'.

</td><td>

1.  Navigate to an instance.
2.  Navigate to a survey table asmt\_metric\_type and make any survey public to test.
3.  Impersonate a guest user/access as a non-logged in user.
4.  Navigate to the ESC portal.
5.  Try to open a survey.

 Expected behavior: The survey page should load on all languages

 Actual behavior: The survey's public page isn't loading on the Czech \(non-English\) language for guest/non-logged in users.

</td></tr><tr><td>

Activity Stream

 PRB2143568

</td><td>

Inserting an image into a rich text activity stream composer in the Seismic experience causes the image to show up separately in an activity stream

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Advanced Work Assignment

 PRB2096697

</td><td>

When upgrading from Yokohama to Australia, the live agent availability check breaks until the update completes

</td><td>

 

</td><td>

1.  Create an instance in Yokohama.
2.  Upgrade to Australia.
3.  During the upgrade, test agent chat.

 Expected behavior: Users are able to request a live agent.

 Actual behavior: Attempting to connect to a live agent produces a 'live agent unavailable' message.

</td></tr><tr><td>

Advanced Work Assignment

 PRB2103268

</td><td>

Agents get work items assigned in the 'Away' and 'Offline' states intermittently

</td><td>

Users must manually opt-in to receive the fix for PRB2103268.

</td><td>

 

</td></tr><tr><td>

Advanced Work Assignment

 PRB2103268

</td><td>

Agents get work items assigned in the 'Away' and 'Offline' states intermittently

</td><td>

Users must manually opt-in to receive the fix for PRB2103268.

</td><td>

 

</td></tr><tr><td>

Agent Chat

 PRB2123459

</td><td>

Fix the dual channel issue for timeout reason

</td><td>

In Australia, a new inbox-dedicated AMB channel /awa/inbox\_work\_item/ was introduced and old channel /awa/work\_item/ is continued to use for Next Experience subscriptions when inbox desktop notifications are enabled and for openframe use cases. A new work item rejection called 'TIMEOUT\_​DUE\_​TO\_​AMB \_​CONNECTION\_​LOST' is introduced to segregate the timeouts and AMB disconnection scenarios. However, since the timeout job is checking for subscriptions for both channels before deciding to use the new rejection reason, there are cases where the AMB subscriptions are lost from a new inbox channel but are still present for the previous channel. The work item rejections are classified as timeout instead of AMB disconnection. In the cases where the inbox subscription isn't active, the rejection should be classified as TimeOut due to the AMB connection lost.

</td><td>

1.  Enable desktop notifications for an agent.
2.  Have two tabs, one with inbox and one with Next Experience.
3.  Delete the AMB subscription for the 'Inbox' tab.
4.  Notice that when an incoming work item isn't accepted/rejected, a rejection record is created.
5.  Check the rejection reason.

</td></tr><tr><td>

AI Agents \(Glide Family\)

 PRB2139525

</td><td>

Async FDIH tool with GenAI input transformation leaves the user's session impersonating the AI agent; the next request is demoted to guest and the user is logged out

</td><td>

When an off-Glide tool executed in ASYNC-mode goes through the FDIH pre-processor and its inputs the needed GenAI transformation, the request ends while the session is still impersonating the agent's run-as user. The matching restore never runs. The next request on the same session sees the mismatch, Glide ends the impersonation, and the request \(and the user's browser session\) becomes 'guest'. The user's chat or workspace session is dropped mid-conversation. On an instance where a guest fails the 'execute tool' ACLs, the next tool call returns 403 'User Not Authorized / Failed API level ACL Validation'. The tool requests run in the user's own browser session \(same session id for browser and tool calls on both instances\), so the leak affects the live UI session.

</td><td>

 

</td></tr><tr><td>

AI Agents

 PRB2143570

</td><td>

When upgrading to the latest app-itsm-aia, the agent turns inactive, overriding the configuration values

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2121339

</td><td>

True-up the Widget Builder Managed app

</td><td>

 

</td><td>

Compare the Widget Builder Managed app against the latest version.

 Expected behavior: The Widget Builder Managed app is trued-up.

 Actual behavior: Observe that it's out of sync with the latest version.

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2137114

</td><td>

AIExperience​Records​Change​Listener uses GlideRecord query, creating a callstack, which has potential to create lock-order inversion

</td><td>

Lower layer calling into upper layer code is prone to dead lock issues.

</td><td>

 

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2037573

</td><td>

Text search v4 searches don't include a child table's column in the list view for CMDB tables

</td><td>

When searching for a table, it includes all columns in the current table, not including child tables' columns. This usually isn't an issue when searching in the parent table list view, since the parent list view only contains the parent list view column. But for cmdb\_ci, people have the 'name' column on both cmdb\_ci and its child table. The child table's column is overriding the parent table's column with the same name.

</td><td>

1.  Have ts\_index\_name for cmdb\_ci\_appl and make it as v4 format.
2.  Verify that CMDB has text\_index = true in the sys\_dictionary table.
3.  Navigate to the cmdb\_ci\_appl table.
4.  Find a record which has non-empty **Name** field.
5.  Navigate to the cmdb\_ci list view.
6.  Search for the **Name** field value.

 Notice that the record isn't returned.

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2108001

</td><td>

The AI Search preview 'Text only view' displays no regular search results, and 'Generate Regular Search Results Templates transform' returns no items when no search application is given

</td><td>

In AI Search Preview \(/​now/​ais-​preview-​utility/​preview\)​,​ 'Text only view' \(preview by search profile\) shows only Genius results. The server returns hits, but searchResultsTemplates.items is \[\], so 'Preview all search results' displays the empty state. Each search logs: 'No Search Context Config ID provided as input to Generate Regular Search Results transform'.

</td><td>

1.  Log in as an admin.
2.  Open /​now/​ais-​preview-​utility/​preview.​
3.  Choose 'Text Only View'.
4.  Choose the search profile 'Service Portal Default Search Preview'.
5.  Search for 'email'.

 Expected behavior: Regular result cards.

 Actual behavior: Only the Genius card is shown, regular results are empty, and the error is logged in syslog.

</td></tr><tr><td>

Asynchronous Message Bus \(AMB\)

 PRB2090197

</td><td>

RW WatcherCache throws/logs a caught NullPointerException on every persisted-responder sync-on-restart event

</td><td>

The impact is cosmetic but noisy. It fires on every real node restart and every InstanceStateManager transition to ONLINE, on every node in the cluster, each time logging a warning and full stack trace. The intended orphan-responder cleanup still runs correctly beforehand; cache eviction still completes; the exception is fully swallowed and doesn't propagate to Cluster​Cache​Synchronizer/​Cache​Flush​Synchronizer,​ so no other flush-chunk entries are affected. There's no data-integrity or functional regression. It's pure log noise that trips stack-trace-based alerting/monitoring.

</td><td>

 

</td></tr><tr><td>

Attachments to Records

 PRB2057344

</td><td>

An attachment preview overlay is missing a background color when Document Viewer is turned off, and it causes **Close**, **Delete**, and **Download** buttons to become imperceivable in Workspace

</td><td>

When Document Viewer is turned off instance wide via the com.snc.documentviewer. enable\_document\_viewer' system property, the attachment preview falls back to a light DOM overlay instead of mounting the 'sn-document-viewer' web component. On the Zurich release, this fallback overlay carries 'background-color: rgba\(0, 0, 0, 0.85\)', giving the preview a consistent opaque backdrop. On the Australia release, the same element has no 'background-color' set. As a result, whatever page content sits behind the overlay \(navigation bar, banners, other open windows\) shows through, and the **Close**, **Delete**, and **Download** buttons rendered on the overlay become difficult or impossible to see depending on what is behind them.

</td><td>

1.  Document Viewer must be turned off instance wide \(create or set the system property 'com.snc.documentviewer. enable\_document\_viewer' to 'false'\).
2.  On an Australia instance, log in as a user with sufficient rights to open an incident in Service Operations Workspace.
3.  Open any incident record in Service Operations Workspace.
4.  Open the **Attachments** panel.
5.  Select an attachment. If there is no attachment, attach one in the incident.
6.  Select the attachment to open the preview overlay.

 Expected behavior: The attachment preview overlay renders with an opaque background \(background-color: rgba\(0, 0, 0, 0.85\), as present on Zurich\), so the **Close**, **Delete**, and **Download** buttons remain visible against a consistent backdrop regardless of the page content behind the overlay.

 Actual behavior: No background-color applied. The overlay renders transparent; underlying page content shows through, and the **Close**, **Delete**, and **Download** buttons become imperceivable in places.

</td></tr><tr><td>

Audit History

 PRB2074184

</td><td>

Unable to locate the **Generate Estimate** button in the Audit Management Console

</td><td>

 

</td><td>

1.  Navigate to Audit Management Console in the left navigation.
2.  Open any table.
3.  Select the **Retention** tab.
4.  Select the **Automatically Purge Audit Records** toggle.
5.  Select **Value** from the menu.

 Expected behavior: The 'Generate Estimate' section should be displayed.

 Actual behavior: The 'Generate Estimate' section isn't displayed.

</td></tr><tr><td>

Authentication

 PRB2123096

 [KB3229041](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229041)

</td><td>

client-certificate \(mTLS\) authentication is unreachable on GIG-dispatched requests as AdaptedHttpServletRequest never sets javax.​servlet.​request.​X509​Certificate,​ causing 401 errors for all cert-auth clients \(ATF cloud runners\)

</td><td>

When GIG is enabled, every client that authenticates by X.509 client certificate receives HTTP 401. The ADC verifies the certificate correctly and forwards it in the X-Client-Cert header, and gig-server forwards that header verbatim to Glide. Glide then fails to use it, because its mutual-auth entry point gates on a Tomcat-connector-only request attribute that does not exist on a GIG-dispatched request. ATF cloud runners could not authenticate. 937 distinct transactions failed certificate lookup; 766 HTTP 401 responses on /​api/​now/​sn\_​atf\_​tg/​is\_​test\_​gen\_​started.​ Zero cloud runners registered in sys\_atf\_agent for the GIG-enabled run. ATFResource​Locker.​waiting​For​Cloud​Runner\(\)​ therefore never cleared, and the suite ended with 1,186 tests 'Test execution canceled by System'. The identical suite with GIG turned off on the same instance registered runners normally \(346 sys\_atf\_agent records\) and produced 0 cancellations from this cause.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Automated Test Framework \(ATF\)

 PRB2080594

</td><td>

Add gating for enable/disable code coverage in server side steps

</td><td>

ATFCodeCoverageProcessingJob is inserted after disabling code coverage.

</td><td>

1.  Disable code coverage.
2.  Run an ATF test.

 Expected behavior: The ATFCodeCoverageProcessingJob should not be in the sys\_trigger.

 Actual behavior: The ATFCodeCoverageProcessingJob is inserted.

</td></tr><tr><td>

Base Asset Management

 PRB2086057

 [KB3157107](https://hi.service-now.com/kb_view.do?sysparm_article=KB3157107)

</td><td>

The system property 'glide.​itam\_​ update\_​ci\_​ status\_​from\_​ritm' is reset to true on an Australia upgrade

</td><td>

When this property is turned on, any update to the configuration\_item field on a requested item \(RITM\), whether through manual updates, catalog client scripts, integrations, bulk operations, or other mechanisms, causes the associated CI to be reset to 'Pending Install' and reassigned to the RITM's 'Requested For' user, regardless of the CI's actual deployment or assignment state. As a result, actively deployed or correctly assigned assets may be unintentionally reverted to 'Pending Install' and reassigned to an incorrect user simply because the configuration\_item field was modified on an unrelated RITM. This behavior is likely why new installations default the property to false, while upgraded instances retain the legacy true setting for backward compatibility.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Base Asset Management

 PRB2112124

</td><td>

A model category update fails with 'Invalid 'Install base item class' selected' when the current application is in global

</td><td>

On Australia and later, the class dropdowns on model category only display classes from the application currently being worked in. Classes from other applications don't appear, or can't be saved.

</td><td>

1.  Provision an instance with 'Customer Install Base Management' installed, and a model category record \(cmdb\_model\_category\) whose install base item class \(install\_base\_item\_class\) is 'Install Base Item \[sn\_install\_base\_item\]'.
2.  Log in as an admin.
3.  Set the application picker to 'global'.
4.  Navigate to cmdb\_model\_category.list.
5.  Open 'Test Plan \(IB Scope Only\)- New'.

The application \(sys\_scope\) displays 'global', and 'Install base item class' displays 'Install Base Item \[sn\_install\_base\_item\]'.

6.  Edit any field.
7.  Select **Update**.

 Expected behavior: The record saves.

 Actual behavior: The update is rejected and two error banners appear.

</td></tr><tr><td>

Basic Authentication

 PRB2108746

</td><td>

Basic Authentication restriction gate increments sys\_user.failed\_attempts and can lock out users with valid credentials

</td><td>

When SNCRestrict​ Basic​Auth​User​ Authentication​Gate. ​is​Allowed\(\)​ denies a Basic Auth API call, the platform treats the denial as an invalid password. It fires the login.failed event, and the 'SNC User Lockout Check with Auto Unlock' script action increments sys\_user. failed\_attempts. After glide.user. max\_unlock\_attempts denials \(default 5, so lockout happens on the 6th\), the user gets locked\_out = true. The gate only runs after the password \(and MFA\) check has succeeded, so every increment comes from a request with valid credentials that was blocked by policy. The affected users are interactive \(Normal / LDAP\) users, so they also get locked out of the UI. When enforcement turns on, any leftover integration, script or tool still using an interactive user's credentials will lock that user out of the UI after a few calls, potentially for many users at once on the enforcement date. There's misleading audit and security telemetry: failures are recorded as INVALID\_PASSWORD and each denial produces two failure events, which can trigger brute-force or credential-stuffing alerts for requests with valid credentials. There's inconsistent with Auth Policy denials, which already avoid loginFailed\(\).

</td><td>

 

</td></tr><tr><td>

Cloud Provisioning and Governance

 PRB2073048

</td><td>

Cloud Event handlers fail after a Zurich upgrade due to the run\_handler\_script field type

</td><td>

Cloud Event handlers fail to execute after upgrading in Zurich, returning the error 'Error running event handler'. Investigation identified that the 'run\_handler\_script' field in the sn\_cmp\_cloud\_event\_handler table is incorrectly typed as 'String' instead of 'Script', triggering a security restriction that prevents cross-scope script evaluation. Splunk log errors: 'WARNING: Security restricted: GlideScopedEvaluator: Prohibited non-script-typed field cross-scope evaluation, field 'run\_handler\_script' has type 'string'.

</td><td>

 

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2140076

 [KB3234619](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234619)

</td><td>

An upgrade can stall in the fix script sys\_​script\_​fix\_​ 63fb4f7d47 c7431078d 1f43c736d43c2 on instances with a large sys\_audit

</td><td>

Some upgrades may take a long time when processing CMDB identification comparison records. On instances that have IRE comparison data \(created when static vs. dynamic identification comparison is enabled\), the upgrade may appear stuck. This is most likely when the audit history is large. During the upgrade, a CMDB fix script fills in new display fields on existing comparison records. On instances with large audit history for the related configuration items, this step can run for many hours or days and delay the upgrade.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

CMDB Query Builder

 PRB2020428

</td><td>

CMDBGroup. getAllCIByDomainId silently under-populates svc\_ci\_assoc when start-node pagination crosses multiple batches

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Code Signing

 PRB2107923

</td><td>

sys\_restricted\_caller\_access records aren't code signed in continuous integration \(CI\) builds

</td><td>

Restricted caller access \(RCA\) records in an app aren't code signed during the build, so the app artifact contains no Key Management Framework \(KMF\) signature records for them. As a result, generated RCA records are created in the 'Requested' state, which blocks access to the cross-scope privileges they define.

</td><td>

 

</td></tr><tr><td>

Column Level Encryption

 PRB2074404

</td><td>

An expanded encrypted query condition can exceed query size limit for large 'IN' clauses or multiple crypto modules

</td><td>

When a field is queried using an 'IN' clause with many values, the encrypted query processing expands each value into conditions for multiple crypto modules. The resulting query condition becomes larger than the supported limit. The encrypted query processing should handle large 'IN' clauses and/or a large number of crypto modules without exceeding the query condition limit.

</td><td>

 

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2082455

</td><td>

Updates in cmdb\_multisource\_data bypass the statement batcher and defeat db\_in\_place\_update

</td><td>

On a large mixed-workload performance instance, a single update against cmdb\_multisource\_data executed 84,090,689 times in a 13.95-hour window \(1,674/sec sustained\) and is believed to be the instance's largest single generator of WAL, contributing to read-replica lag. Two independent problems make each of these writes far more expensive than it needs to be: 1. The write is not eligible for the in-place update optimization. 2. The write never enters the statement batcher. Measured impact in the 13.95h window: ~2.2 database backends continuously executing this statement plus ~1.8 backends parked waiting on the application between round trips; estimated ~100 GB of WAL excluding full-page images. Approximately 93% of observed consecutive updates to the same row changed nothing but last\_discovered, so the large majority of this write volume carries no new information.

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
3.  Create incidents with Configuration Item = Server B, with one incident with the **Short Description** 'FAIL' and three incidents with the **Short Description** 'OK'.
4.  Create a 'before update' business rule on the incident with the condition that the **Short Description** is 'FAIL' and set the script: as current.setAbortAction\(true\);.
5.  Check that reconcile\_​duplicate\_​related\_​table\_​config has no row for the incident with 'ignore errors' on.
6.  Remediate the task.
7.  Select **Server A** for the main CI.
8.  In related items, select only **incidents**.
9.  For the duplicate action, select **Delete**

 Expected behavior: The FAIL incident still points to Server B. The work notes report a related-items merge error. The delete is aborted, so Server B still exists. The task ends in closed-pending / complete-with-error.

 Actual behavior: The work notes say 'Successfully merged related items'. Server B is deleted. The FAIL incident points to a CI that no longer exists. The task closes as complete.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2119178

 [KB3234971](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234971)

</td><td>

Certification tasks aren't generated when re-running a policy

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Content Experiences

 PRB2087836

</td><td>

News results aren't rendered correctly for non-admin users and links to the platform record URL instead of the portal page

</td><td>

News results aren't rendered with the correct EVAM template and links resolve to the platform record URL instead of the portal page for users without elevated roles, and it gives an error: 'Security constraints prevent access to requested page'.

</td><td>

 

</td></tr><tr><td>

Content Experiences

 PRB2088225

 [KB3160300](https://hi.service-now.com/kb_view.do?sysparm_article=KB3160300)

</td><td>

The 'RSVP Confirm' email sends incorrect company event start/end times after Content Publishing, Content Experience and Content Analytics were upgraded to their latest versions

</td><td>

After updating Content Publishing, Content Experience and Content Analytics to their latest versions \(around 4:45pm ET on 8/26/26\), the user started receiving emails with incorrect date/time/timezones. Emails created before the plugin upgrade on 8/26 display the correct date/time in EDT. Emails created after the plugin upgrade on 8/27 display the incorrect time \(not just a time zone difference\), followed by EST EDT.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Content Publishing

 PRB1991239

</td><td>

The **Preview Content** button isn't displaying a approval request on the 'ToDos' page on ESC

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Content Publishing

 PRB1994607

</td><td>

Text goes backwards in the Content Library's Content Editor text block

</td><td>

When editing text in the Rich Content Editor's text block, the text is entered from right to left \(RTL\) instead of the expected left‑to‑right direction.

</td><td>

1.  Navigate to **Content Publishing** &gt; **Content Library** &gt; **Create New**.
2.  Create a rich content.
3.  Open the editor.
4.  Add a text.
5.  Align to center.
6.  Highlight the text and select **I** \(italicized\).
7.  Highlight the text and select **B** \(bold\).
8.  Select outside the text component in the blank canvas.
9.  Edit the text by select the text component within text component.

 See that the entered text goes backwards \(right to left\).

</td></tr><tr><td>

Contract Management

 PRB2097009

 [KB3222919](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222919)

</td><td>

Missing field-level write ACLs on ast\_​contract\_​instance.​ast\_​contract and ast\_contract\_instance.ci\_item block non-admin users from adding CIs to contracts via Asset Workspace

</td><td>

When a non‑admin user \(for example, a user with the contract\_manager role\) tries to add a CI to the 'Assets Covered' related list of a contract in Asset Workspace, a 'Successfully added x items to the list' message displays, but no CI\(s\) are add\(ed\) to the list. This behavior is caused by missing field‑level write ACLs on the ast\_​contract\_​instance.​ast\_​contract and ast\_contract\_instance.ci\_item fields, which are now enforced by the platform's security checks.

</td><td>

 

</td></tr><tr><td>

Contract Management

 PRB2124576

 [KB3237459](https://hi.service-now.com/kb_view.do?sysparm_article=KB3237459)

</td><td>

The **Save** on a 'Contract' form inflates currency values by 100

</td><td>

Users may experience an issue on the 'Contract' form in Contract Management. When a user's language and region use a comma as the decimal separator \(for example, German-Austria or Portuguese-Brazil\), the payment amount, tax cost and total cost can be multiplied by 100 after the contract is saved. For example, 1.234,50 can become 123.450,00. This can lead to incorrect contract values.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Customer Central

 PRB2113156

</td><td>

The 'Customer History' search ignores a custom date range

</td><td>

 

</td><td>

 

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

The **Save details** UI action does not trigger any alerts or info messages

</td><td>

 

</td><td>

1.  Create an onboarding case with the sn\_acct\_lc.agent role.
2.  Complete the steps until testing and training phase.
3.  Navigate to first activity in testing and training phase\( Go-Live Change Request\)

 Observe that in when trying to change the stage to assess it, this requires the assignment group to not be empty, but the field is not visible in the activity form. Instead, it is present once opening the record. After the state change, there is no info message to show the state change was successful.

</td></tr><tr><td>

Database Persistence - Data Dictionaries

 PRB2067156

</td><td>

Child tables don't inherit all\_tables.\* attributes on table per partition \(TPP\) tables

</td><td>

 

</td><td>

1.  Add the 'all\_​tables.​allow​Huge​Alter=​true' attribute on CMDB \(or any other tpp table\).
2.  Get a child table and look up the attribute.
3.  The child table should inherit the attribute.

</td></tr><tr><td>

Database Persistence - Data Dictionaries

 PRB2088721

</td><td>

On Oracle databases, reference fields on table per partition \(TPP\) tables don't reuse existing columns because of a data type mismatch

</td><td>

On instances using an Oracle database, adding a reference field to a child table of a Configuration Management Database \(CMDB\) table doesn't reuse existing eligible database columns. Instead, a new column is created, because the database reports existing reference columns with a different data type than the new field.

</td><td>

Create a child table of the cmdb or cmdb\_qb\_result\_base table that includes a reference field.

 Notice that none of the existing eligible base instance columns are selected for reuse, and a new column is created instead.

</td></tr><tr><td>

Database Persistence - Data Dictionaries

 PRB2097064

</td><td>

Increasing precision in combination with a scale on decimal causes a schema change to fail due to an impactful transaction timeout

</td><td>

Increasing the scale of a decimal field on a table with millions of rows can cause the schema change to fail because it times out.

</td><td>

1.  Add a decimal column test\_decimal to a table.
2.  After insertion, change the scale by adding an attribute scale such that 'scale=4' and up the length by 1 to 16.

 Observe it's not an online alter. While this change should pass on the local, it will fail when on financial clients with millions of rows.

</td></tr><tr><td>

Database Persistence - Graph

 PRB2034830

</td><td>

Graph queries against cmdb\_ci must consider legacy cases that don't extend from CMDB

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Database Persistence - Graph

 PRB2096105

</td><td>

GlideRecordDynamic drops readable rows when security filtering crosses the preloaded cache boundary

</td><td>

Glide​Record​Dynamic.​load​Row​From​Table\(\)​ calls precache\(\) only once before entering its security-filtering loop. When consecutive rows fail Row​Security​Analyzer.​check​Access\(\)​,​ the loop increments fCurrentRow without refreshing the cache. Once fCurrentRow &gt; fPreCachedRowNum, later rows are checked against the previous cache window. Their sys\_ids are absent from the cached GlideRecord, so gr.find\(\) returns false, unable to retrieve the record, and the complete row is dropped, even when the user has read access. This causes incomplete and potentially inconsistent results depending on row order, query limit, and ACL distribution.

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

Database Views

 PRB2103267

</td><td>

The database view joining a data-separated and a process-separated table applies one domain mode to all tables

</td><td>

The added row is only visible for ACME, when it should be visible for TOP and ACME.

</td><td>

1.  Open a domain separated instance on an Australia release or later.
2.  Install Performance Analytics - Domain Support \(com.snc.pa.domain\_support\).
3.  Switch the domain to TOP.
4.  Create an SLA Definition \(contract\_sla\) on Incident, with the condition Priority = 1.
5.  Switch the domain to a child of TOP \(for example, ACME\).
6.  Create a Priority 1 incident.

Observe a task\_sla is attached in ACME.

7.  Create a database view with the following
    -   task\_sla
    -   Prefix: tsla
    -   Order: 100
    -   contract\_sla
    -   Prefix: sla
    -   Order: 200
    -   Clause: tsla\_sla = sla\_sys\_id
8.  Open the view list in TOP and in ACME.

 Expected behavior: The newly added row is visible for both TOP and ACME.

 Actual behavior: The newly added row is only visible for ACME.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2059147

</td><td>

Allow users to run new Data Anonymization jobs even when a previous job has resulted in an error

</td><td>

If an anonymization jobs goes into an 'Error' state, an attempt to start any new anonymization job fails. This is because the job in the 'Error' state is considered as a 'conflicting job' as long as the rollback context associated with it is still valid. The only action a user can take at this point is to rollback the error job and then start the new job. In case the user wants to ignore the job in error \(and leave the partially anonymized data as it is\) and proceed with running a new job, it's not allowed due to the validation mentioned above. This creates an ability to mark an 'Error' job as 'Complete', which makes starting a new job possible.

</td><td>

1.  Run an anonymization job that results in an error state.
2.  Make sure rollback context is created as partial data was anonymized.
3.  Make sure rollback is still valid \(not expired\).
4.  Try to run another anonymization job \(with conflicting fields\).

 Observe an error message about a conflicting job is displayed and the new anonymization job couldn't be run.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2079238

</td><td>

Now Assist and Data Kit anonymization fails

</td><td>

Now Assist and Data Kit anonymization fails because of empty data pattern in the 'advance' policy. This is caused if there's an app compatible with multiple platform versions and policy xmls refer to an outdated 'Data pattern' table.

</td><td>

An app ships an XML with an outdated 'Data pattern' table.

 See that the existing fix script fails to fix such data pattern on those app upgrade.

</td></tr><tr><td>

Data Privacy \(Classic\)

 PRB2114151

</td><td>

DataPrivacyAPI channel calls using Named Entity Recognition \(NER\) patterns fail when the 'include mapping' flag is set to true

</td><td>

For NER processing, regex masked data is sent for scanning. However, when the response is evaluated and the substring match is performed on NER output, instead of using regex masked data, it used original input, which is shorted length if 'includeMappings: true' is requested in the API call.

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

Data Snapshots

 PRB2094452

</td><td>

StackOverflowError in AnalyticsSourceLoader during a partial upgrade

</td><td>

On a multi-node instance with data snapshots installed, upgrading from Zurich to Australia can cause a node to fail with a StackOverflowError. This happens when a cache flush or AnalyticsSource cache refresh occurs during the upgrade. AnalyticsSourceLoader keeps trying to add hierarchy metadata in a loop for a column that isn't present.

</td><td>

1.  Provision an instance with multiple nodes and data snapshots installed on the Zurich release.
2.  Enable a few indicators.
3.  Verify that a few data snapshots records exist.
4.  Upgrade the instance to Australia.

 Expected behavior: When the column isn't present, AnalyticsSourceLoader exits without adding hierarchy metadata.

 Actual behavior: AnalyticsSourceLoader keeps trying to add hierarchy metadata in a loop and fails with a StackOverflowError.

</td></tr><tr><td>

Demand Management

 PRB2124753

 [KB3234775](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234775)

</td><td>

An error is during every update/delete operation on dmn\_demand records

</td><td>

The error message: 'Conditon 'Condition: \(!Glide​Plugin​Manager .​is​Active\('sn\_​align\_​ws'\)​ \|\| !new sn\_​align\_​ws. ​Demand​Smart​Assessment​Utils\(\)​.​ is​Smart​Assessment​Applicable \(current.​get​Unique​Value\(\)​\)​\)​;​ Filter Condition: stateVALCHANGES ^state=-4^EQ' in business rule 'Populate Metric Results' on dmn\_demand: MM\_ZurichDemandTest2 evaluated to null; skipping business rule'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Discovery

 PRB2070650

 [KB3222881](https://hi.service-now.com/kb_view.do?sysparm_article=KB3222881)

</td><td>

There's an error: 'Error: EFError: key is required and must be a non-empty string'

</td><td>

During a ECC Queue run, some see an error: 'Error: EFError: key is required and must be a non-empty string. 'Stack: at sys\_script\_include. e9bf4664c5726 e50f8779e43784f9024 .script:22 \(EFError\) at sys\_​script\_​include.​ 58ff82a4c5726 e50f8779e 43784f9015. ​script:​65 \(buildError\)...'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Document Viewer

 PRB2127290

</td><td>

The **Redact PDF** button appears when the document is viewed using the Document Viewer

</td><td>

There is inconsistent visibility of the **Redact PDF** button in the Next Experience Document Viewer.

</td><td>

Select the **View** option for any attached PDF document.

 Observe the **Redact PDF**button.

</td></tr><tr><td>

Dynamic Scheduling

 PRB2115816

</td><td>

Dynamic Scheduling isn't assigning agents when the 'Capacity' plugin is active for the tasks with break embedding enabled

</td><td>

Dynamic Scheduling fails to assign agents for tasks with embedBreak \(break-embedding\) enabled while the 'FSM Capacity Management' plugin is active. Affected tasks incorrectly fail with 'No work blocks are available for the specified time window. The task cannot be scheduled' even though a valid work block had already been found for an agent.

</td><td>

1.  Install the 'Capacity' plugin.
2.  Enable break embedding for one of the tasks.
3.  Select **Auto assign** \(DS based\).

 Check that it's unable to assign the task to agents, even agents that have proper work schedules which can accommodate the task.

</td></tr><tr><td>

Dynamic Schema

 PRB2086695

 [KB3231116](https://hi.service-now.com/kb_view.do?sysparm_article=KB3231116)

</td><td>

The platform gloms string fields to the Dynamic Schema JSONB column of a dynamic\_attribute\_store field, which causes errors as non-JSON strings can't be stored in JSONB columns

</td><td>

The Dynamic Schema product added a new type dynamic\_attribute\_store which stores JSON data, the attributes of which can be queried and updated via Glide. In sys\_glide\_object, this type extends String. MariaDB is not impacted as it doesn't have a JSON specific column type and the platform uses mediumtext. However, on RaptorDB, there's a JSONB datatype which has specific support/optimizations for JSON content and rejects non-JSON formatted strings. When a new string field is added, if it is glommed to a JSONB column, then it appears broken to the end user who is attempting to store arbitrary non-JSON string values.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Email Notifications

 PRB2113720

</td><td>

'Multiple Modules' attachment EFC isn't supported

</td><td>

When a table's attachment encryption uses Multiple Modules, the email client leaves its attachments exactly as they are. It doesn't decrypt or encrypt them, and it logs that multiple modules are not supported. A single module works as expected.

</td><td>

1.  Provision an instance with the com.​glide.​field.​encryption.​enterprise plugin installed.
2.  Log in as an admin user.
3.  Elevate the role to security\_admin.
4.  Create a 'Field Encryption Module' \(sys\_kmf\_crypto\_module\).
5.  Complete the 'Crypto specification' and generate a key.
6.  Create a MAP to provide access to the admin role.
7.  Create an 'Encryption Field Configuration' \(sys\_​platform\_​encryption\_​configuration\)​ on the incident table, with Type=Attachment and Method=Multiple Modules.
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

Flow Engine

 PRB2121357

 [KB3239831](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239831)

</td><td>

Title Flow engine fails the flow with a unique-key violation on sys\_flow\_report\_value when a REST step inside nested loops returns a non-zero status that the flow is designed to tolerate

</td><td>

A REST step that returns 404 and is deliberately tolerated inside a For Each → Do-until loop makes the engine insert the same row into sys\_flow\_report\_value twice. The unique index rejects it, the failed reporting write is treated as a flow error, and the whole flow fails.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Flow Engine

 PRB2141728

</td><td>

Flows on a parent table with 'Run on current and extended tables' don't fire for child-table records when the record trigger cache is on

</td><td>

 

</td><td>

1.  Create a table child task \(child\_task\) that extends a task.
2.  Don't create any flow or trigger on child\_task.
3.  Create and activate a flow Run\_onExtended\_Flow with:
    1.  Trigger: Created or Updated on Task
    2.  Condition: Short description contains Test
    3.  Run Trigger: For every update
    4.  Advanced Options: Run on current and extended tables
    5.  Action: Log info
4.  Set the system property com.​glide. ​flow\_​trigger.​ disable\_​record \_​trigger\_​cache to false.
5.  Create a child\_task record with Short description Test 1.
6.  Update that record.
7.  Open **Flow Designer** &gt; **Executions** \(or sys\_flow\_context.list\) and filter on Run\_onExtended\_Flow.

 Expected behavior: The flow runs once for the insert \(step 5\) and once for the update \(step 6\).

 Actual behavior: The flow doesn't run for either the insert or the update.

</td></tr><tr><td>

GraphQL API

 PRB2073825

</td><td>

GraphQL doesn't allow snc\_external access if the gateway API \(/api/now/graphql\) is made private

</td><td>

Added a new system property, glide.​graphql.​ require\_​snc\_​internal \(default: true\), to control whether the GraphQL API \(/api/now/graphql\) requires the internal role. When glide.​graphql. ​allow\_​public\_​ rest\_​service\_​access is false, authenticated external \(snc\_external\) users were rejected with 'External User Not Authorized'. Set glide.​graphql.​require\_​snc\_​internal to false to allow those users. The default behavior is unchanged.

</td><td>

Set the system property glide.​graphql. ​allow\_​public\_​ rest\_​service\_​access to false.

 Notice that any inbound graphql call from an authenticated but non-internal user \(snc\_external\) fails with: '\{'error':\{'message': 'External User Not Authorized', ​'detail':​''\}​,​'status':​'failure'\}​'.​

</td></tr><tr><td>

HR Service Delivery

 PRB2068391

</td><td>

The HRSD AI agent run-as user has no configuration to bypass COE security policies

</td><td>

The run-as user of the HRSD AI agent and has no way to bypass COE security policies, so HR case rows are stripped at runtime and the agentic workflow returns no similar records.

</td><td>

1.  Create a COE Security Policy \(sn\_​hr\_​core\_​ coe\_​security\_​policy,​ Type = Read\) covering some existing HR cases.
2.  Impersonate the agent and list sn\_hr\_core\_case.

Observe that the rows are gated by the policy are not returned.

3.  Run the 'Predict service and transfer HR Cases' agentic workflow test against one of those HR cases.

 Observe this results in no similar HR cases being returned.

</td></tr><tr><td>

Impact Foundations

 PRB2125987

</td><td>

Glide scripts are required for Impact data transport between a user's instance and an Internal Impact \(IDI\) instance

</td><td>

A transport mechanism is being released for Impact onboarding and offboarding. It replaces the existing transport mechanism, which uses Service Bridge and fails often for users during onboarding and offboarding. The new transport needs two global scripts to support onboarding and offboarding.

</td><td>

 

</td></tr><tr><td>

Key Management Framework \(KMF\)

 PRB2037034

</td><td>

Instance PKI Certificate Generator fails with 'badly formatted directory string' due to non-RFC-compliant DN escaping in X500ValueEscaper

</td><td>

KMF's X500​Value​Escaper.​dquote​If​Necessary\(\)​ produces RFC-noncompliant DN strings by wrapping comma-containing values in double quotes and escaping inner quotes with backslash \(\\'\), which violates RFC 4514 standards. BouncyCastle's strict RFC 4514-compliant X500Name parser correctly rejects these malformed strings during DN reconstruction.

</td><td>

 

</td></tr><tr><td>

Key Management Framework \(KMF\)

 PRB2078585

</td><td>

Key Management Framework \(KMF\) issuance forces all RDN values to DERUTF8String, breaking DER of parsed certification names and risking name-chaining failures

</td><td>

 

</td><td>

 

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

 PRB2088639

</td><td>

Opening a knowledge article from Premium Chat sources allows horizontal scrolling on mobile Safari, causing a poor user experience despite having no large images or text

</td><td>

The issue only happens on iOS Safari. There's no such issue on Android Chrome.

</td><td>

1.  Log in to an instance.
2.  Open a portal with Premium Chat turned on.
3.  Search for 'What's spam'.
4.  Select the source link that opens the KB article.
5.  Try scrolling the KB article in different directions.

 Expected behavior: The KB article should only be scrollable vertically, to align with mobile scrolling behavior.

 Actual behavior: The KB article can be scrolled horizontally, causing poor user experience.

</td></tr><tr><td>

List Administration

 PRB1940372

</td><td>

A cache issue where the influx of hash = -1962423347 SELECT sys\_ui\_list0.\`sys\_id\` FROM \(\(sys\_ui\_list sys\_ui\_list0 query when incident\_list.do transactions are active

</td><td>

 

</td><td>

 

</td></tr><tr><td>

List Controller

 PRB1975958

</td><td>

Non-admins are unable to access the 'LIST' page in the CSM/ FSM workspace when the user does not have access to the first category displayed on the list

</td><td>

When opening the CSM workspace and the list page, no lists open. The page shows the following error: 'Exception encountered processing path: /​Glide​List​Layout\_​Query/​get​List​Layout - You do not have access to this table.' This occurs only when the user does not have read access to the first list on the page.

</td><td>

1.  Log in to an instance.
2.  Create a table in the sys\_db\_object table. For example, snc\_list\_issue and make sure to create an access control so only users with a certain role, such as snc\_list\_issue\_user\_role, has read access to this table.
3.  As an admin user, create a sys\_ux\_list\_category record for CSM workspace with the order -999999.
4.  Create a sys\_ux\_list record for CSM workspace for the table created in Step 2 with the category from Step 3.
5.  Create a user with the snc\_internal role and the sn\_customerservice\_agent role. Do not assign the new role snc\_list\_issue\_user\_role created.
6.  Create a sys\_ux\_applicability record with just the snc\_internal role.
7.  Create a corresponding sys\_ux\_applicability\_m2m\_list record.
8.  Assign it to the list created in Step 4.

 Expected behavior: The page shows all lists and categories the user has access to. When opening the specific list the user doesn’t have access to, it should display an error.

 Actual behavior: The lists or categories that the user has access to don’t show up at all, and the page displays error.

</td></tr><tr><td>

Local DB Login

 PRB2115916

</td><td>

Deep link is lost after a local login when the session switches nodes, and the user lands on the default home page instead of the requested URL

</td><td>

After a local \(username/password\) login that started from a deep link, the user lands on the default home page \(/now/nav/ui\) instead of the requested URL. The user is logged in; only the deep link is lost. No error is logged. When login\_redirect.do is served by a different node, the user lands on the default home page. The user is still logged in; only the deep link is lost. When both requests are served by the same node, the deep link works.

</td><td>

 

</td></tr><tr><td>

Mobile Platform

 PRB2096328

</td><td>

Logo read is blocked for non-admin users

</td><td>

sys\_sg\_logo has create/write/delete ACLs scoped to the mobile\_admin role, but no corresponding read ACL for that role. Read access relies solely on the existing deny-unless-authenticated ACL, which only suppresses an explicit deny and never grants access by itself. On instances with glide.sm.default\_mode=deny \(the shipped default\), that left sys\_sg\_logo readable only by admin via the global default-deny record/\*/read wildcard ACLs. mobile\_admin users could not open or view the 'New' form \(rendered completely empty\) despite create/write being correctly granted. This adds an explicit, role-gated allow read ACL for mobile\_admin \(plus its role link\), matching the table's existing create/write/delete pattern.

</td><td>

1.  On an instance with glide.sm. default\_mode=deny \(default\), identify a table whose only read ACL is decision\_type=deny, security\_​attribute=​ User​Is​Authenticated \(sys\_id 239bdf0c 47d23110ba 46ff58936d4330\)​,​ with no other read ACL on the table \(for example, sys\_sg\_logo, sys\_sg\_mobile\_builder\_config\).
2.  Log in or impersonate as any non-admin user \(the role is irrelevant, as it reproduces even with zero roles\).
3.  Open the table's list view or attempt new GlideRecord\(table\).canRead\(\).

</td></tr><tr><td>

Multi-provider Single Sign-on \(SSO\)

 PRB2120523

</td><td>

A node switch after multi-factor authentication completion breaks SSO single logout

</td><td>

No LogoutRequest/end\_session is sent \(SAML, OIDC\).

</td><td>

 

</td></tr><tr><td>

Multi-provider Single Sign-on \(SSO\)

 PRB2154012

 [KB3240500](https://hi.service-now.com/kb_view.do?sysparm_article=KB3240500)

</td><td>

Single sign-on \(SSO\) fails after upgrading in Australia

</td><td>

After upgrading in Australia, users observe that when the instance tries to redirect to SSO, it immediately fails with logout success.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Now Assist Nextwave Experience

 PRB2096461

</td><td>

The NextWave Live Agent continues showing the routing spinner after the agent has accepted and joined the conversation from a custom topic

</td><td>

 

</td><td>

1.  Open Premium Chat.
2.  Invoke a custom topic configured to connect to a Live Agent.
3.  Trigger the Live Agent handoff from the custom topic.
4.  From the agent side, accept the incoming conversation.
5.  Verify that the agent successfully joins the conversation.

 Observe that in the client-side Premium Chat UI, 'Routing you to a live agent…' continues spinning and the estimated wait time remains visible even though the agent has already joined.

</td></tr><tr><td>

OAuth

 PRB2112901

</td><td>

The **Active** checkbox is unchecked for oauth\_admin, and changes to OAuth Application User aren't saved

</td><td>

Two issues were found on the client credentials integration page in Inbound Integrations. 1. A user with only the oauth\_admin role sees the active checkbox unchecked on an active integration. An admin sees it checked on the same record. 2. Changing an OAuth Application User on an existing integration shows the success message, but the change is not saved. The same change on the classic Application Registry form saves correctly.

</td><td>

 

</td></tr><tr><td>

OAuth

 PRB2128088

</td><td>

OAuth traffic can't be rate-limited per user, allowing a single caller to abuse API traffic without throttling

</td><td>

The ADC/network team enforces per-user rate limits by mapping each authenticated request to its user. For OAuth-authenticated requests, Glide doesn't return any caller identifier, so the ADC cannot map the bearer token to its user. As a result, OAuth traffic bypasses the per-user rate limiting already applied to basic auth — a single OAuth client can issue requests at an unbounded rate, enabling rate limit abuse and potential denial-of-service impact on the instance.

</td><td>

1.  Send a request authenticated with a valid OAuth access token.
2.  Inspect the response headers.

</td></tr><tr><td>

OneExtend

 PRB2117273

</td><td>

OneExtendService Off-Glide execution of the Record Summarization capability returns a null transaction ID, breaking mobile summarization and resolution notes flow

</td><td>

 

</td><td>

 

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2054103

</td><td>

The 'Yes/No' variables always show as 'true' in the list Data Visualization

</td><td>

The 'Yes/No' variable types are always displaying as 'true' for list type Data Visualizations in both Platform Analytics and UI Builder. The expectation is that the values would display as 'yes' or 'no' depending on the value submitted for them in the request item.

</td><td>

1.  Open any catalog item and create a new variable set for it.
2.  Add a few 'Yes/No' variables to the variable set.
3.  Fill out the catalog item a few times to generate data for the variables created in step 2.
4.  Navigate to **Platform Analytics** &gt; **Data Visualizations**.
5.  Create a new visualization.
6.  Set the data source to sc\_req\_item.
7.  Edit the columns and add the variables created in step 2 as columns for the visualizations.

Observe the values displayed for the variables are always 'true'.

8.  Open UI Builder and create a new list component.
9.  Follow steps 5-6 in UI Builder.
10. Observe that the variables are all 'true' for the list component.

 Expected behavior: Variables will display their correct value that was submitted when the request item was created.

 Actual behavior: Variables always display as 'true'.

</td></tr><tr><td>

PAXE Multi-Record Experience

 PRB2122277

</td><td>

**Reference** field pop-ups in workspaces fail to load with a GraphQL ListLayoutSchemaQuery error

</td><td>

Workspace reference field pop-ups fail to load when users select a reference field. The error occurs in the GraphQL layer during ListLayout initialization, specifically when attempting to create a ReferenceListLayout. The underlying cause is a NullPointerException where fColumns is null, preventing the contains\(\) check from executing.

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

Platform Analytics Dashboard API

 PRB2091386

</td><td>

OutOfMemoryError parses a large global dashboard preference blob during migration to per-dashboard format

</td><td>

Dashboard​Preference​Helper .​migrate​If​Needed fully deserializes the blob into an org.json.JSONObject before even checking whether migration is needed, on every bookmark check/toggle. On accounts where this blob has grown large enough, the full parse exhausts heap and the request fails with OutOfMemoryError.

</td><td>

1.  Seed a test user's com.​snc.​par.​ dashboards.​ui.​preferences sys\_user\_preference record with a blob exceeding ~32M characters.
2.  As that user, load the dashboard list, or toggle a bookmark on any dashboard.

 Expected behavior: The bookmark state resolves without loading the entire legacy blob into memory at once, regardless of its accumulated size. Migration to per-dashboard format does not read full blob.

 Actual behavior: OutOfMemoryError \(or severe GC pressure / request timeout\) on the full-blob parse.

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2099138

</td><td>

The classic 'Reporting' table and 'Data Visualization' table need to be process separated for zboot users

</td><td>

ServiceNow developed both classic dashboards and classic reports as process separated, which means pa\_dashboard table and sys\_report table were having columns sys\_overrides. pa\_dashboards were directly configured on the app-analytics repository. sys\_reports was mistakenly configured under the domain separation plugin in the Glide repository. In 2016, the CSM team removed sys\_overrides from sys\_reports only for zboot users, but upgrading users continued to have that column. This leads to users from 2012 have classic reporting as process separated, and they have had the same till date. Also, new users from 2016 have classic reporting as data-separated. Since reports/data visualisations are usually part of dashboards, both should stay process separated. For zbooting users, both classic content \(pa\_dashboards and sys\_report\) and Next Experience content \(par\_dashboard, par\_visualization, analytics\_visualization, par\_component\) should stay as process-separated. All these tables should have sys\_overrides column in their dictionary.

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

Platform Licensing

 PRB2087750

</td><td>

An App Engine subscription is unmapped automatically when users upgrade to Australia

</td><td>

After an upgrade, two custom tables \(sn\_​admin\_​ center\_​admin\_​ center\_​custom\_​table,​ app\_​engine\_​global\_​custom\_​table\)​ lost their App Engine entitlement mapping in ua\_custom\_table\_inventory, with no config or subscription change behind it. The only trigger was system.upgraded. The root causes is system.upgraded fires Usage​Analytics​Script​Utils.​ handle​Post​Upgrade​Activities\(\)​,​ which is SMV1 code, not SMV2. That chain runs UALicensePostUpgradeJob &gt; UALicenseDownloaderJob &gt; postProcess\(\) &gt; platLicPostProcess\(\), which checks Licensing​Utils. ​does​SKUAllotment​Exist \(PLATFORM\_​ONLY\_​SKU\_​TYPE\)​ against UALicArtifactMgr's in-memory cache. On a freshly upgraded node, that cache hadn't loaded yet, since PR \#167689 removed the synchronous getInstance\(\).initialize\(\) call at startup to save ~4 minutes of boot time, trusting the daily Licensing Engine job to warm it instead. The allotment check can't tell 'no allotment' apart from 'cache not loaded yet,' received an empty result, and called unmap​Custom ​Table​From​Allotment\(\)​,​ stripping both entitlements.

</td><td>

 

</td></tr><tr><td>

Platform Runtime

 PRB2070688

</td><td>

DB Connection pool exhaustion due to threads stuck waiting to acquire ASystemInclude's JVMLock

</td><td>

This issue occurred while upgrading from the Zurich release to the Australia release.

</td><td>

 

</td></tr><tr><td>

Platform Runtime

 PRB2137099

</td><td>

ProtectedScriptFilterListener calling TimelimitedRole introduces a lock-inversion problem, causing connection pool exhaustions

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2133609

 [KB3234172](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234172)

</td><td>

After a branch rejoin, Playbook activities are skipped on new runs after the playbook UI's 'Ideal Path' saves an incorrect branch\_condition in PDModelCache

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Pricing for Order Management for CSM

 PRB2120249

 [KB3229090](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229090)

</td><td>

Price Management 15.x ships PricingEngineCacheUtil with a colliding sys\_id, and Product Catalog doesn't load on a quote

</td><td>

During an Australia upgrade, the 'Product Catalog' tab on a quote in CSM/FSM Configurable Workspace never finishes loading and stays on 'Please Wait'. Price Management \(sn\_csm\_pricing\) 15.0.0, the version installed by the Australia true-up and shown as the latest available in the store, still ships the PricingEngineCacheUtil script include with the non-unique sys\_id a1b2c3d4e 5f6a7b8c9d0e 1f2a3b4c5d6.​ On Australia, that sys\_id already belongs to the Global Application Menu 'Keyboard Shortcuts' \(UX Keyboard Shortcut plugin\). Because of the clash, the script include is never created, and every pricing path that builds PricingUtils fails with 'undefined is not a function'.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Process Mining Workspace

 PRB2111366

</td><td>

The 'Review and mine' page displays 'Total applied: 13' in improvement opportunities, but the table is empty with 'No data to display'

</td><td>

Due to this, users can't verify or review which opportunities run before they select **Mine Project**.

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2112451

</td><td>

The 'Notes' preview doesn't apply the note's variant filter for a note created before an upgrade

</td><td>

A note created on Yokohama with a variant filter \(1 route\) no longer applies that filter in preview after the upgrade. The note card still lists 'Applied Filters: Variants \(1\): 1 route' and preview mode is active \('Stop preview' is shown\). The process map zoom changes to 100%, but the map and the 'Variants' tab stay unfiltered and show all 88 variants. A note created on the same instance after the upgrade applies its variant filter correctly, so this looks like a migration or upgrade problem with saved note filter data.

</td><td>

 

</td></tr><tr><td>

Product Support for Technology

 PRB2146079

 [KB3239366](https://hi.service-now.com/kb_view.do?sysparm_article=KB3239366)

</td><td>

Re-introducing the system property 'sn\_​ind\_​tsm\_​core.​ major\_​case\_​affected\_​ account\_​threshold' in TSM Core

</td><td>

 

</td><td>

 

</td></tr><tr><td>

RESTMessageV2 API

 PRB2063244

</td><td>

There's an error posting message to endpoint due to badly formatted directory string

</td><td>

The RESTMessageV2 script worked successfully in Yokohama, but it fails after upgrading to Australia.

</td><td>

 

</td></tr><tr><td>

Service Catalog

 PRB2128806

</td><td>

The legacy Expert Panel Advanced Redirect scripts fail after upgrading Australia due to sandbox execution changes

</td><td>

Following an Australia upgrade, the legacy Expert Panel/Wizard Advanced Redirect scripts may fail during execution, preventing the expected redirect.

</td><td>

1.  Open a legacy Expert Panel/Wizard configured with an Advanced Redirect Panel.
2.  Ensure that the Advanced Redirect script assigns the target URL to the answer variable.
3.  Execute the Wizard and proceed to the redirect step.

Observe that the redirect fails with a KittyScript evaluation error.


 Expected behavior: The wizard should evaluate the Advanced Redirect script and navigate to the configured destination.

 Actual behavior: The redirect fails with a KittyScript syntax error and an associated ClassCastException in Expert​Panel​Redirect​URL .​generate​Redirect.​

</td></tr><tr><td>

Service Catalog

 PRB2129608

 [KB3230708](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230708)

</td><td>

Add a system property to enable/disable sys\_id validation of reference-type catalog variable values

</td><td>

'Stored XSS via unvalidated reference-type catalog variable' was fixed by validating, in CartRecord, that reference-type \(type=8\) variable values are 32-char hex sys\_ids before they are persisted to sc\_item\_option.value. Any value that is not a valid sys\_id is now discarded and replaced with the variable's own initial/default value. This is a behavior change. Users who intentionally submit non-sys\_id values for reference variables \(for example display values, encoded or custom keys, or values resolved later by scripts or integrations through the Cart API, the classic catalog form, or Scripted REST\) silently lose that data after an upgrade, with no way to restore the previous behavior.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Catalog

 PRB2152598

 [KB3241264](https://hi.service-now.com/kb_view.do?sysparm_article=KB3241264)

</td><td>

Field ACLs are enforced when evaluating reference qualifiers for fields and catalog variables

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

ServiceNow Otto for Customer Service Management \(CSM\)

 PRB2069127

 [KB3229719](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229719)

</td><td>

Case Summarization 'Key actions taken' renders raw JSON in the workspace and 'object Object' in Otto, but the LLM response correct

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Portal Core Widgets

 PRB2092704

 [KB3219680](https://hi.service-now.com/kb_view.do?sysparm_article=KB3219680)

</td><td>

Custom search placeholder text is no longer honored on Employee Center sub pages after upgrading to Australia

</td><td>

When Now Assist is enabled, sub pages in Employee Center \(for example, topic and catalog pages\) show the default search placeholder instead of the customized text. The dashboard is not affected.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Portal

 PRB2070851

</td><td>

The sp-tinymce-editor fails to render on the ESC portal, and ais-ux-bundle corrupts global tinymce object after sp\_min.jsx load \(wpbrazilrp1\)

</td><td>

The TinyMCE rich-text editor \(sp-tinymce-editor\) does not render on any ESC portal page that uses it. The 'Add notes' label appears but the editor area is blank. This issue affects WSD Reservation Details \(Add Notes\) and ESC KB Article View \(Add Comment\).

</td><td>

 

</td></tr><tr><td>

Stream Connect Core

 PRB2094648

</td><td>

There's missing certificates during upgrades

</td><td>

 

</td><td>

1.  Install the com.glide.hub. stream\_connect. replication.kafka.
2.  Upgrade to Australia.
3.  Check if the certificates for STREAM\_CONNECT\_HERMES\_MID is there.

</td></tr><tr><td>

Stream Connect

 PRB2064950

</td><td>

The 'U2' dashboard doesn't reflect the same statistics as the SC dashboard for store-app

</td><td>

 

</td><td>

1.  Navigate to the 'U2' dashboard.
2.  Check the 'streamconnect' dashboard for data usage.

 They should have different numbers on Australia onwards instances.

</td></tr><tr><td>

Survey Management

 PRB2133443

</td><td>

Surveys' 'public survey' displays a blank screen instead of the message 'You are not authorized or the record is not valid' for logged users

</td><td>

 

</td><td>

1.  Create a public survey definition or open an existing one.
2.  Make the survey public.
3.  Select **View survey URL**.
4.  Copy and paste this survey in the next tab to make sure accessing the survey as a logged user.

 Observe that a blank page appears instead of a page with an error: 'You are not authorized or the record is not valid'.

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

System Import Sets

 PRB2102760

 [KB3238814](https://hi.service-now.com/kb_view.do?sysparm_article=KB3238814)

</td><td>

Post and pre scripts aren't running on 'Scheduled Data Imports' \(scheduled\_data\_import\)

</td><td>

On scheduled\_data\_import, post\_script, pre\_script, and partition\_script are set to the 'Script' type. However, there's user instances that still have these fields set to the type 'String'. This prevents the script from being run.

</td><td>

 

</td></tr><tr><td>

System Scheduler

 PRB2093016

</td><td>

Cluster​Control.​ get​Pause​Control​For​Read\(\)​ rebuilding a full GlideRecord triggers rhino environment initialization

</td><td>

During a CPU regression investigation, the dominant driver was traced to the 'Implementation Jobs Monitor' scheduled job firing far more frequently than its configured 2-minute repeat \(its sys\_trigger next\_action/run\_start were stuck at 1970-01-01, so the scheduler treated it as perpetually overdue and re-armed it roughly every 0.27s instead of every 120s\). That trigger-timestamp defect has already been filed/fixed separately. While reviewing the code this hot job exercises, a secondary, independent inefficiency was found in Cluster​Control.​get​Pause​Control​For​Read\(\)​ that is worth fixing on its own merits, since it sits on a path called very frequently regardless of the trigger bug. On every cache hit, it reconstructs a full GlideRecord purely to hand the caller a read-only view. The two known callers only ever read scalar state off the result. Neither caller updates the record, dot-walks to related records, or otherwise needs live GlideRecord semantics — both only need PAUSED and optionally PAUSE\_COUNT, plus an exists/valid check. The cache already holds a raw table snapshot; rebuilding a GlideRecordFactory/ GlideRecordITable object graph around it on every call is unnecessary allocation and CPU work for something that could be served from a tiny cached immutable value object computed once when the cache is populated.

</td><td>

 

</td></tr><tr><td>

Telemetry Glide Infrastructure

 PRB2136283

</td><td>

Users can't Mosaic topics on instances where NextWave isn't enabled

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Trace Collector \(Glide Family Channel\)

 PRB2115797

</td><td>

The GCP Trace Collector proxy support is missing

</td><td>

The GCP Trace Collector is unable to retrieve traces. The MID traffic bound does not show in proxy for GCP.

</td><td>

1.  Configure the trace collector for GCP.
2.  Setup proxy settings for MID.
3.  Restart MID.

 Notice that the MID traffic bound for GCP does not show in proxy.

</td></tr><tr><td>

Transaction Management

 PRB2031525

</td><td>

In Australia, a new release code causes deadlocks and JVM to restart

</td><td>

Both conditions must hold simultaneously for the buggy path to execute: 1. Memory​Pressure​State​Monitor.​is​Memory​Pressure​High\(\)​ returns true — old generation is approaching saturation. 2. At least one guest session exists in fGlideSessionIdToSession — only guests are placed into fGuestSessionsForEviction \(logged-in users are skipped at SyncedSessions.java:183\). These two preconditions are produced naturally by mixed real-world workloads.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2070744

</td><td>

There's a StackOverflowError during the cancellation of transactions

</td><td>

In a recent upgrade, exhaustion of the DBConnection pool caused several upgrade threads to be cancelled, leading to unexpected failures and issues after the upgrade. However, during the cancellation, there's StackOverflow errors. It's not clear whether these errors affected the upgrade itself, but they should be addressed.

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

Add aUI/API identifier in transaction logs for each request with GIG ON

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

When a GIG-client HTTP connection closes locally while a request with an unread body is in flight, the failure cleanup stops part-way. Receiver.onFailure re-throws the RuntimeException while draining the unread request body, so the receiver isn't removed, the channel isn't released, and the pool is never told the connection closed. The pool keeps counting the dead connection and never creates a replacement. No WARN or ERROR is logged; Jetty logs the escaped exception at DEBUG only. The likelihood is low on its own. A local close with an unread body happens mainly when the pool is stopped or torn down, where the pool is discarded anyway. Only a RuntimeException or an error causes escape; remote EOF fails with an IOException and is caught. A RuntimeException from the parser on a live connection with an unread body would take the same path and leave the connection open \(code reading, not tested\).

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2153979

</td><td>

A gateway fixed thread pool expires idle threads after a 60s, so requests on quiet nodes run on cold threads

</td><td>

 

</td><td>

 

</td></tr><tr><td>

UI Actions

 PRB2113286

</td><td>

After upgrading Australia, public and guest users are blocked from UI actions that were previously accessible

</td><td>

Setting the com.glide. ui\_actions\_ require\_auth\_ when\_no\_roles system property to false doesn't restore the previous behavior for UI actions that have no roles.

</td><td>

1.  Create the com.​glide.​ui\_​actions \_​require\_​auth\_​when\_ ​no\_​roles system property and set it to 'false'.
2.  Open a new incognito window and navigate to the instance login page without logging in.
3.  Open the browser inspector console and send a POST request to the /api/now/sp/uiaction/&lt;sys\_id&gt; endpoint to run the UI action that creates a table from the v\_table\_creator table. Include only a table label and name in the request \(for example, 'KX Guest Tbl' and 'u\_kx\_guest\_1'\).

 Expected behavior: The response contains a business rule error because the request doesn't declare any fields for the table, which shows that the UI action started running.

 Actual behavior: The response doesn't contain the business rule error, which shows that the UI action didn't run.

</td></tr><tr><td>

UI Form Administration

 PRB1971299

</td><td>

When leaving an unsaved task, the pop-up modal shows the incorrect component name

</td><td>

When the user access a UI16 form from a dashboard page, then leaves the form without saving changes, a confirmation modal is displayed. The first letter of the 'component or element' is trimmed in the modal.

</td><td>

1.  Log in to an instance.
2.  Navigate to a dashboard that has a data visualization component.
3.  Access the component.
4.  Navigate to the form record.
5.  Make some changes in the form, but don't save it.
6.  Select the **Back** button on the form \(not the browser **Back** button\).

 Expected behavior: A confirmation modal is displayed with the text: 'Do you want to save changes to Critical Task assigned before leaving this page? Your changes will be lost if you leave now.'

 Actual behavior: A confirmation modal is displayed with the text: 'Do you want to save changes to ritical Task assigned before leaving this page? Your changes will be lost if you leave now.'.

</td></tr><tr><td>

UI Form Administration

 PRB2106325

</td><td>

The number of drafts isn't loading

</td><td>

Upon loading, it displays \(0\), but has drafts. On selection, it loads the drafts.

</td><td>

 

</td></tr><tr><td>

UI Form Administration

 PRB2106340

</td><td>

The user's side bar preference in full composer isn't retained

</td><td>

 

</td><td>

1.  Open the full composer.
2.  Drag the side bar to a certain position.
3.  Reload the page.

 See that it sets back to center.

</td></tr><tr><td>

UI Form Administration

 PRB2106785

</td><td>

The MIM genAI variable resolution worked without selecting in the composer by switching the template, but now, in Australia, users need to focus on the composer to trigger it

</td><td>

 

</td><td>

1.  Navigate to major incident., select communicate tab.
2.  Select **Compose** of one of the email mass communication.
3.  Ensure that templates are configured for incident\_alert\_task.

</td></tr><tr><td>

Upgrade Center

 PRB2118492

</td><td>

A plan can't be processed when glide.​upgrade.​ plan.​instance\_​type = builder

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Upgrade Monitor

 PRB2099412

</td><td>

Skipped records display an incorrect count in Australia's Upgrade Monitor

</td><td>

Skipped records in Upgrade Monitor display incorrectly. Selecting the **Total** hyperlink gives correct results.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2081413

</td><td>

The 'Attachment' page opens in the background

</td><td>

 

</td><td>

1.  Configure a tab component in a record page.
2.  Create an event so that its triggered when the tab collapsed.
3.  The event should be triggered conditionally \(Condition: Collapsed = false\).

 Expected behavior: On the selection of the tab component, the event should be fired.

 Actual behavior: The event isn't fired.

</td></tr><tr><td>

UX Framework

 PRB2096617

</td><td>

In the HR Agent Workspace, the Preview Icon, which open the parent case record from HR task record, opens the default workspace view with a reference to the task table instead of the actual child table

</td><td>

library-uxf: strict === null / !== null checks introduced by the lint sweep \(DEF0711252\) no longer catch undefined.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2097942

 [KB3230718](https://hi.service-now.com/kb_view.do?sysparm_article=KB3230718)

</td><td>

NullPointer Exceptions on uxapp.do transactions cause CSRF token failures

</td><td>

Users are unable to access the instance and receive 401 authentication errors after upgrades. $uxapp.do begins to throw an exception.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UX Framework

 PRB2106453

</td><td>

'sn-canvas-tabs-menu' menu items aren't announced by screen readers on Service Operations Workspace and Customer Service Management/Field Service Management \(Public\) workspaces

</td><td>

Menu items \('New Interaction', 'New Incident', 'New Change Request', 'New Problem'\) aren't announced by NVDA and JAWS screen readers from Australia nightly builds onwards. The same menu items are properly announced on the Zurich nightly build.

</td><td>

1.  Navigate to Service Operations Workspace's home.
2.  Turn on NVDA or JAWS.
3.  Open the **+** \(create new\) menu.
4.  Listen for screen reader announcements.

 Expected behavior: Menu items should be announced as they are on Zurich nightly.

 Actual behavior: Menu items are silent on Australia nightly. NVDA and JAWS announce nothing. Menu items are properly announced on Zurich nightly.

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
3.  GET /​api/​now/​aix/​config/​\{url​Suffix\}​ and /theme-data/\{urlSuffix\}.

 Expected behavior: A 200 occurs.

 Actual behavior: A 403 occurs, and external users cannot open the MyNow portal. The configuration and theme fail to load.

</td></tr><tr><td>

Versatile Node and Cluster Configuration

 PRB2122332

</td><td>

A gateway thread pool can't be sized per role and participation

</td><td>

Under GIG, the gateway fixed thread pool is sized only by whether a node is a worker. All worker nodes share one instance-wide allow-list \(the worker cap, API\_INT by default\), and every other node shares one instance-wide glide.​gateway \_​fixed\_​thread\_​pool .​core\_​size / max\_size pair. An instance that runs several worker pools can't size them separately.

</td><td>

1.  On a GIG-enabled instance, run two worker pools with different roles, for example sys\_cluster\_state.role = Worker on some nodes and Worker.Reporting on others.
2.  Try to give the Worker.Reporting nodes a different gateway pool size from the 'Worker' nodes.

 Observe there's no setting for it: both pools get the same worker cap from glide.​gateway\_​ fixed\_​thread\_​pool.​worker \_​semaphore\_​allowlist,​ and changing core\_size / max\_size affects every non-worker node on the instance. Users expect an operator can size the gateway pool for one role \(and participation\) without affecting other nodes.

</td></tr><tr><td>

Virtual Agent

 PRB2065521

</td><td>

The NextWave-only skill provenance filter is bypassed when a conversation has no deployment channel

</td><td>

Skill​Applicability​Provenance​Helper returns true for any provenance when the experience is null.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2096880

 [KB3235312](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235312)

</td><td>

Double line breaks \(\\n\\n\) fail to render correctly in Virtual Agent responses in Australia

</td><td>

After an upgrade of the instance to Australia, the line breaks are not working. \\\\n is not adding any space to the next line.

</td><td>

1.  Navigate to a later Australia instance.
2.  Create any topic with the line breaks \(\\n\\n\).
3.  The line breaks aren't working.

 Expected behavior: When entered \\n\\n, the line breaks should be rendered properly.

 Actual behavior: Line breaks aren't rendering properly.

</td></tr><tr><td>

Virtual Agent

 PRB2108552

</td><td>

Message​Batching​Session .​send​Texts​To​Translation​ If​Applicable\(\)​ clears the cached session's conversationId, so later sends fail with Dynamic Translation on

</td><td>

A fix of SessionManager. getChannelSession so that MessageBatchingSession and MacMessage BatchingSession are constructed with the conversation ID. MessageBatchingSession. getConversation\(\) depends on that ID for its live lookup. The fix doesn't cover a second place where the ID is lost. With dynamic translation active, the cached session's conversationId is reset to an empty string after the first translation batch.

</td><td>

1.  Use an off-Glide conversation \(global\_​channel\_​on\_​conversation=​NASS,​ model\_type=llm, global\_client\_mode=OFF\_GLIDE\) with a requester language different from the source language and Dynamic Translation enabled.
2.  Send a message that triggers a bot reply with translatable text. This runs send​Texts​To​Translation​If​Applicable\(\)​.​
3.  Cause any further outbound activity on the same session that doesn't carry a conversation ID on its context.

 The session calls getConversation\(\) with an empty ID, and the conversation faults or messages aren't delivered.

</td></tr><tr><td>

Virtual Agent

 PRB2119287

</td><td>

Duplicate system 'primary' tasks from concurrent tool-execution loads \(race condition\) break off-Glide topic recovery

</td><td>

When an off-Glide topic finishes, the pop reload fails with 'Cannot recover task - task no longer exists', and the user sees 'Sorry, there was a problem'. Log query results: 49 failed conversations across six instances in two days. Every failed conversation follows the same pattern: the first tool call that loads the conversation is a non-topic tool with an agent ID, and a topic tool runs later.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2122019

</td><td>

Support nested agent calls from the topic-based AI Connector node

</td><td>

A topic that launches a nested Off-Glide agent leaves the holder task in the awaiting state until the agent signals completion. If that completion never arrives \(the agent hangs, the pod restarts, or the callback is lost\), nothing on the Glide side recovers. The holder stays waiting, the in-flight topic tool is never closed back, and the user's later messages are dropped. Nested agents can also launch further nested agents, and nothing identifies which agent a completion or tool call belongs to.

</td><td>

1.  Have an instance with Off-Glide/NextWave/PremiumChat turned on and a Virtual Agent topic that has an AI Connector node launching an agent.
2.  Use one agent whose tool is another topic that also launches an agent, for the nested case.
3.  Set com.​glide.​cs.​ nested\_​agent.​await \_​timeout\_​seconds to a small value, such as 60.
4.  Start a conversation and trigger the topic that launches the agent.
5.  While the agent is running, stop the agent or its orchestrator so it never sends completion.
6.  Wait past the timeout. The holder task stays in the awaiting state.
7.  Type a message.

 Observe that it is dropped and the conversation never recovers.

</td></tr><tr><td>

Virtual Agent

 PRB2137761

</td><td>

Switching from the standard chat to Premium Chat causes disruption in Teams' conversations

</td><td>

 

</td><td>

1.  Start a conversation in the standard chat in Teams.
2.  In the middle of the conversation, switch to Premium Chat.

 Expected behavior: The conversation stays in standard chat mode until the conversation ends.

 Actual behavior: The conversation faults.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2101107

</td><td>

Embedded Enhanced Chat plugin isn't included in the base instance

</td><td>

The Embedded Enhanced Chat plugin \(com.embedded\_enhanced\_chat\) isn't included in the base instance, so it doesn't appear in the list of plugins.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2101579

</td><td>

In Enhanced Chat, after 'New chat', an attached file is stored under the previous conversation and Doc Q&amp;A doesn't start

</td><td>

 

</td><td>

 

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

Work Order Management

 PRB2072163

 [KB3159532](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159532)

</td><td>

sm\_config.do is inaccessible for all users, including for admins

</td><td>

When users open the Security Incident Configuration page, a generic 'Security constraints prevent access to requested page' error appears, regardless of the user's role. The page fails to load because an unguarded call to global.WMFilters\(\) in the sm\_configuration\_body.xml template throws an exception when the Work Management plugin isn't installed. This structural failure blocks access for every user, including administrators, and prevents configuration of Security Incident settings.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Work Order Management

 PRB2081978

 [KB3221425](https://hi.service-now.com/kb_view.do?sysparm_article=KB3221425)

</td><td>

A regression breaks Field Service Management \(FSM\) time card creation on work order tasks \(WOT\)

</td><td>

Field technicians report that time card entries aren't created when using the record time feature on WOTs after an upgrade was applied. Investigation identified a code change in the TimeRecordingHelper Script Include where getRefRecord\(\) calls were replaced by a new getTaskRecord\(\) function, which fails to resolve task records correctly. This causes the business rule condition to evaluate as false, preventing time card creation. The issue started immediately after patch deployment.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Work Order Management

 PRB2097852

</td><td>

After an Australia upgrade, a work order task \(WOT\) substate remains in 'Work in Progress' after the WOT is closed as 'closed incomplete'

</td><td>

 

</td><td>

1.  Navigate to an instance.
2.  Search for a WOT in 'Work In Progress'.
3.  Impersonate the **Assigned to** user.
4.  Select **Close incomplete**.

 Observe that the WOT remains active. The **Closed** field is empty and the substate remains in 'Work in Progress'.

</td></tr><tr><td>

Workplace Central Event Planner

 PRB2088158

</td><td>

'Schedule' view time navigation arrows don't work for dates more than 2 months in the future

</td><td>

The 'Schedule' view should move forwards or backwards through the selected time intervals when the arrows are clicked \(30 or 60 minutes\). However, the arrows don't function as expected and the displayed time doesn't change. The view appears to become unresponsive to the time navigation controls. The issue is consistently reproducible when the selected date is more than two months in the future. The issue occurs in both '1 Hour' view and '30 Minute' view. The 'Week' view isn't affected and behaves as expected.

</td><td>

 

</td></tr><tr><td>

Workplace Reservation Management

 PRB2112219

</td><td>

In 'Browse near a person', 'Card' and 'Schedule' display only the first page of spaces, and the rest never load

</td><td>

In 'Browse near a person', 'Card' and 'Schedule' views list only the first page of available spaces \(the 'default page size' setting, for example 3 or 6\) and never load the rest. The list says 'Showing N results' as if it were complete, and there is no **Show more** button. In 'Browse all', the same search keeps loading pages until the list is complete. Map view loads every space on the floor, so a space that is missing from 'Card' and 'Schedule' can still be booked from the map. An employee booking near a colleague sees only the closest few spaces and cannot see or select the others. If those few do not fit \(capacity, services, time\), or the user wants several desks near the colleague, the other free spaces aren't reachable in 'Card' and 'Schedule', and the user isn't told that more exist. All matching spaces should load as the user scrolls, as in 'Browse all'.

</td><td>

 

</td></tr><tr><td>

Workplace Reservation Management

 PRB2113945

</td><td>

Invitees receive an iCalendar \(.ics\) with the 'series canceled' email, but opening it adds the cancelled series to their calendar

</td><td>

When the organizer cancels a recurring reservation series, each invitee gets the email '&lt;organizer&gt; has canceled their reservation series for ...'. This email has a calendar.ics attached. The file is an ordinary 'add this event' file, so an invitee who opens it adds the cancelled series to their calendar. The organizer's own cancel email \('Reservation series was canceled for ...'\) correctly has no .ics.

</td><td>

 

</td></tr><tr><td>

Zing Text Indexing and Search Engine

 PRB2083455

</td><td>

Allowlisting should be allowed for the kb\_knowledge table for text\_search v4 format

</td><td>

 

</td><td>

 

</td></tr></tbody>
</table>## Fixes included Australia Patch 9

These prior versions contain PRB fixes that are also included with Australia Patch 9. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Australia Patch 8m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238694)
-   [Australia Patch 8m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237332)
-   [Australia Patch 8 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238693)
-   [Australia Patch 8 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237331)
-   [Australia Patch 8 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235241)
-   [Australia Patch 8 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233635)
-   [Australia Patch 8](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-8.md)
-   [Australia Patch 7m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238691)
-   [Australia Patch 7m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237329)
-   [Australia Patch 7m W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235238)
-   [Australia Patch 7m W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233634)
-   [Australia Patch 7 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238685)
-   [Australia Patch 7 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237328)
-   [Australia Patch 7 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235236)
-   [Australia Patch 7 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233633)
-   [Australia Patch 7 Hotfix 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7-hf-3-PO.md)
-   [Australia Patch 7](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7.md)
-   [Australia Patch 6m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238683)
-   [Australia Patch 6m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237327)
-   [Australia Patch 6m W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235233)
-   [Australia Patch 6m W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233632)
-   [Australia Patch 6 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238682)
-   [Australia Patch 6 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237326)
-   [Australia Patch 6 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235232)
-   [Australia Patch 6 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233630)
-   [Australia Patch 6](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-6.md)
-   [Australia Patch 5c W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238681)
-   [Australia Patch 5c W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237325)
-   [Australia Patch 5c](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3231189)
-   [Australia Patch 5b W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238678)
-   [Australia Patch 5b W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237324)
-   [Australia Patch 5b W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235231)
-   [Australia Patch 5b W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233629)
-   [Australia Patch 5a W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238679)
-   [Australia Patch 5a W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237332)
-   [Australia Patch 5a W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235229)
-   [Australia Patch 5a W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233628)
-   [Australia Patch 5](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-5.md)
-   [Australia Patch 4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-4.md)
-   [Australia Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-3.md)
-   [Australia Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-2.md)
-   [Australia Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-1.md)
-   [Australia security and notable fixes](https://www.servicenow.com/docs/r/release-notes/australia-security-notables.html)
-   [All other Australia fixes](https://www.servicenow.com/docs/r/release-notes/australia-all-other-fixes.html)

## Store app versions included in Australia Patch 9m

<table id="table_hsj_l5g_plc"><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

AI Agents for Employee Experience

</td><td>

2.3.5

</td><td>

Updated to support the latest versions of the dependent apps.

</td></tr><tr><td>

AI Agents for ITAM

</td><td>

5.2.1

</td><td>

To improve transparency and consistency, AI Agents for ITAM no longer uses generic, size-based model references \(such as 'small' or 'large'\). All model prompts and configurations now reference specific model versions.

</td></tr><tr><td>

AI Analytics

</td><td>

5.5.4

</td><td>

Fixed: Defects.

</td></tr><tr><td>

AI Experience Framework

</td><td>

1.4.5

</td><td>

Feaature list:

 Security Access to system properties through a REST endpoint is now more tightly restricted.

 Extension pages now keep their host section layouts, and the page and experience APIs serve the correct source AIX project.

 Page metrics no longer record every page load as a customer update.

 Zboot errors in the DMT track are resolved.

</td></tr><tr><td>

AI Experience Framework Builder

</td><td>

1.5.8

</td><td>

-   EmployeeWorks: Pagination controls are missing in widget library \(PRB2128798\).
-   Messaging improvements in loading state and widget ready stage during Otto/Chat, Build Service processing.

</td></tr><tr><td>

AIS ZTSD Gemma

</td><td>

1.0.7

</td><td>

Fixed: Correct the Catalog Item index configuration so that descriptions and variables are indexed and searchable.

</td></tr><tr><td>

Analytics Generation

</td><td>

4.1.25

</td><td>

Fixed an issue where Create a data visualization skill in the ServiceNow Otto Panel \(Now Assist Panel\) showed an error message and prevented users to follow up even after it had displayed the results correctly.

</td></tr><tr><td>

Build Agent \(Trial\)

</td><td>

2.7.2

</td><td>

-   Build Agent now correctly creates metadata records for generative AI logs, ensuring all log entries have corresponding metadata for improved traceability and reporting.
-   Build Agent refreshes authentication tokens for long-running conversations and Autonomous Engineer sessions, preventing unexpected authorization failures during extended operations.

</td></tr><tr><td>

Content Understanding

</td><td>

7.3.2

</td><td>

Renamed the 'Now LLM Integration DocIntel Gen AI' subflow to 'DocIntel Gen AI ML Processing' and updated the description.

</td></tr><tr><td>

Conversational Studio

</td><td>

14.0.4

</td><td>

-   Inactive Assistants are now available for Auto Evaluation. Admins can include inactive Assistants when creating evaluations, select them from the Assistant dropdown, and view evaluation results for these Assistants.
-   AI Agent asset links now route to the new Lux AI Agent Studio. When admins click an AI Agent asset from the Asset Library or Assistant asset pages, the system opens the new Lux AI Agent Studio URL, with all links updated from the previous studio.
-   The Topic-to-AI Agent migration tool API is now exposed to Moveworks. Customers can trigger the Topic-to-AI Agent migration tool directly from the Moveworks translation layer using the provided API or endpoint.
-   Manual Testing panel simulates Premium Chat experience for NextWave. Admins can use the Manual Testing feature to simulate Premium Chat conversations and view analysis results across all Asset Types for Skill Discovery, with designed empty, loading, and error states.
-   Bulk testing support for Topic-to-AI Agent migration tool. The migration tool can now be bulk tested on customer-cloned development instances, with updated evaluation flows supporting Conversational Evals for both Topics and AI Agents. Mock Assistants are created and linked for evaluation runs, and these are excluded from the Assistant Library and Assistants tab.

</td></tr><tr><td>

Employee Center

</td><td>

44.4.4

</td><td>

This release includes accessibility improvements and performance fixes.

</td></tr><tr><td>

Employee Slate \(built for Now Assist\)

</td><td>

1.6.4

</td><td>

The fixes include:

 -   Mobile UI improvements.
-   Non-admin users are unable to view the case status created by them via chat.

</td></tr><tr><td>

Generative AI Controller

</td><td>

15.3.0

</td><td>

New: Enable Claude Opus 5.5 in restricted usage mode.

</td></tr><tr><td>

Goal Framework for SPM

</td><td>

2.13.1

</td><td>

-   Align goals and targets to fiscal periods to match your organization's goal and OKR processes.
-   Select a fiscal or Gregorian calendar for goals using a global system property.
-   Check-in frequencies follow the selected fiscal or Gregorian calendar.

 Added sn\_align\_core, com.snc.financial\_planning\_pmo, and com.snc.sdlc.agile.2.0 as dependencies of Goal Framework for SPM, in addition to the existing sn\_gf dependency.

</td></tr><tr><td>

Hardware Asset Management - Advanced

</td><td>

1.1.1

</td><td>

To improve transparency and consistency, Hardware Asset Management \(Advanced\) no longer uses generic model references \(such as 'small' or 'large'\). All model prompts and configurations now reference specific model versions.

</td></tr><tr><td>

Hardware Asset Management - Prime

</td><td>

1.1.1

</td><td>

To improve transparency and consistency, Hardware Asset Management \(Prime\) no longer uses generic model references \(such as 'small' or 'large'\). All model prompts and configurations now reference specific model versions.

</td></tr><tr><td>

Human Resources: Service Portal

</td><td>

44.4.4

</td><td>

This release includes accessibility improvements and performance fixes.

</td></tr><tr><td>

IT Service Management AI agent collection

</td><td>

12.1.1

</td><td>

Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on the incident assist task context, with the previous configurations kept at a lower priority.

 -   The Create change request AI agent could not add a work note to the change request it created unless the L1 Service Desk AI Specialist was installed.
-   The Get Okta Account Status tool used by the Okta subject-matter-expert AI agent had no role on its access control.

</td></tr><tr><td>

ITSM - Advanced

</td><td>

2.4.4

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

ITSM Autonomous Workforce

</td><td>

1.3.3

</td><td>

AI Admins can clear the assignment groups on the base L1 AI Specialist profile, because assignment groups are no longer a required section of the profile.

 -   The Catalog Agent ran its catalog submission and engagement tools with every role of the session that invoked it, so a privileged user or a prompt injection could submit catalog requests at that privilege level. The agent now runs with only the AI Specialist worker and service desk agent roles.
-   The AI Specialist's solution review treated personal data copied from the incident description, such as the caller's signature or a colleague's name, as exposed personal data, and reassigned incidents it would otherwise have resolved.
-   The incident outcomes on the Overview tab of the AI Specialist Performance dashboard included a User Exited outcome. Incidents the AI Specialist handed off that way, including ones recorded before the upgrade, now show as reopened, with rejected solution as the reassignment reason.
-   The Reasons for reassignment, Reasons for reassignment over time, and Routing decision criteria over time charts on the AI Specialist Performance dashboard counted incidents by the date the AI Specialist's run record was created and included incidents not yet closed, so they reported more reassignments than the Reassigned slice of the All incident outcomes chart. The dashboard's Date filter now applies to the incident closed date.
-   Work notes the AI Specialist posted when it asked the requester for more information or reassigned an incident to a human agent read as proposed solutions, because every work note was written from the Solution Proposed template.
-   Resolution notes lost their list numbering, bullets, headings, and table rows when the AI Specialist removed HTML formatting from them.
-   Links in comments the AI Specialist posted could break when HTML code tags were turned off, because formatting was removed before citations and links were processed.
-   Email addresses the AI Specialist redacted from incident comments showed as blank, because the redaction marker was rendered as an unknown HTML tag. Email addresses are now partly masked, and other redacted personal data shows a visible \[REDACTED\] marker.
-   The customer interaction limit took effect after three requester interactions, instead of the default of 10, when the maximum customer interactions setting was empty or zero.
-   The L1 Service Desk AI Specialist did not appear in the AI specialists list in Agent Studio after a fresh install.
-   The AI Specialist did not search the external search sources configured for it, such as web crawler search configurations, when it searched for knowledge articles.
-   Catalog submission failed with a misleading error stating that security constraints prevented access to the catalog item when the AI Specialist passed a knowledge article attachment in place of a catalog item.

</td></tr><tr><td>

ITSM - Foundation

</td><td>

2.4.4

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

ITSM L1 AI Specialist

</td><td>

1.3.4

</td><td>

AI Admins can clear the assignment groups on the base L1 AI Specialist profile, because assignment groups are no longer a required section of the profile.

 -   The Catalog Agent ran its catalog submission and engagement tools with every role of the session that invoked it, so a privileged user or a prompt injection could submit catalog requests at that privilege level. The agent now runs with only the AI Specialist worker and service desk agent roles.
-   The AI Specialist's solution review treated personal data copied from the incident description, such as the caller's signature or a colleague's name, as exposed personal data, and reassigned incidents it would otherwise have resolved.
-   The incident outcomes on the Overview tab of the AI Specialist Performance dashboard included a User Exited outcome. Incidents the AI Specialist handed off that way, including ones recorded before the upgrade, now show as reopened, with rejected solution as the reassignment reason.
-   The Reasons for reassignment, Reasons for reassignment over time, and Routing decision criteria over time charts on the AI Specialist Performance dashboard counted incidents by the date the AI Specialist's run record was created and included incidents not yet closed, so they reported more reassignments than the Reassigned slice of the All incident outcomes chart. The dashboard's Date filter now applies to the incident closed date.
-   Work notes the AI Specialist posted when it asked the requester for more information or reassigned an incident to a human agent read as proposed solutions, because every work note was written from the Solution Proposed template.
-   Resolution notes lost their list numbering, bullets, headings, and table rows when the AI Specialist removed HTML formatting from them.
-   Links in comments the AI Specialist posted could break when HTML code tags were turned off, because formatting was removed before citations and links were processed.
-   Email addresses the AI Specialist redacted from incident comments showed as blank, because the redaction marker was rendered as an unknown HTML tag. Email addresses are now partly masked, and other redacted personal data shows a visible \[REDACTED\] marker.
-   The customer interaction limit took effect after three requester interactions, instead of the default of 10, when the maximum customer interactions setting was empty or zero.
-   The L1 Service Desk AI Specialist did not appear in the AI specialists list in Agent Studio after a fresh install.
-   The AI Specialist did not search the external search sources configured for it, such as web crawler search configurations, when it searched for knowledge articles.
-   Catalog submission failed with a misleading error stating that security constraints prevented access to the catalog item when the AI Specialist passed a knowledge article attachment in place of a catalog item.

</td></tr><tr><td>

ITSM - Prime

</td><td>

2.4.4

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

Knowledge Graph

</td><td>

8.4.3

</td><td>

Minor defect fixes.

</td></tr><tr><td>

Milestones

</td><td>

2.9.2

</td><td>

Added Deny Unless ACLs for the sn\_milestones\_milestone table, aligned with the Enterprise-Wide Deployment Security September 2026 release.

 Moved the dictionary entry that adds the Partition column to the Milestones table from the Enterprise-Wide Deployment application to the Milestones application.

</td></tr><tr><td>

Portfolio Planning integrations for Shared Infrastructure

</td><td>

3.12.5

</td><td>

Updated supporting components in Strategic Planning Workspace and Portfolio Planning Workspace for compatibility with recent fixes and improvements.

 Resolved an issue where the planning item table was created in the Shared Infra scope.

</td></tr><tr><td>

Privacy Management Advanced

</td><td>

23.2.1

</td><td>

Privacy Management is now a required dependency for Privacy Management Advanced.

</td></tr><tr><td>

Process Mining

</td><td>

29.7.18

</td><td>

Fixes:

 -   The Improvement opportunities table on the Review and mine page of a draft project was empty despite the count displayed in the header. It now includes every improvement opportunity, with the header count matching the number of rows.
-   The variant filters were not applied when clicking the 'Preview' button in the Notes feature. This issue is now fixed.

</td></tr><tr><td>

Process Mining Workspace Components

</td><td>

29.7.18

</td><td>

Fixes:

 -   The Improvement opportunities table on the Review and mine page of a draft project was empty despite the count displayed in the header. It now includes every improvement opportunity, with the header count matching the number of rows.
-   The variant filters were not applied when clicking the 'Preview' button in the Notes feature. This issue is now fixed.

</td></tr><tr><td>

Service Graph Experience

</td><td>

1.0.3

</td><td>

Issue with loading widgets for Stale CI remediation, De-duplication CI remediation, and Impact analysis fixed.

</td></tr><tr><td>

ServiceNow EmployeeWorks Web App Base

</td><td>

2.5.4

</td><td>

Fixes include:

 -   Approval filter issues.
-   Request counts.
-   Pagination in Tasks and requests.

 A11y fixes include:

 Right-to-left language and dark theme display fixes across Tasks and Requests, Org Chart, Browse, and Quick Links.

</td></tr><tr><td>

ServiceNow Otto for Employee Experience

</td><td>

4.4.4

</td><td>

-   Added support for Claude Sonnet 4.6 and Google Flash 3.5 models as the default for summarization skill.
-   Retired the older models of Claude and Google Flash.

</td></tr><tr><td>

ServiceNow Otto for Hardware Asset Management

</td><td>

5.2.1

</td><td>

To maintain platform reliability and performance, several legacy models that have reached end of support are being retired. Each retired model has been replaced with its current, fully supported successor.

 Retired models: Claude \(small\), GPT \(small\), and Gemini \(small\).

 Replacement models: Claude Haiku 4.5, GPT-5.4 mini, and Gemini 3.5 Flash.

</td></tr><tr><td>

ServiceNow Otto for IT Service Management \(ITSM\)

</td><td>

18.1.1

</td><td>

-   Now Assist Admins find the Problem Summarization skill off by default.
-   Now Assist Admins get new default prompt configurations for Claude Sonnet 4.6, Gemini 3.5 Flash, and Gemma 4 on deflection ticket responses, deflection query rephrasing, record status summaries, service disruption summaries, the ITSM interaction dashboard, and the incident assist task context, with the previous configurations kept at a lower priority.
-   Requested item summaries presented a zero price or recurring cost as real pricing for catalog items with no pricing configured, and worded unpriced items differently each time a summary was regenerated.
-   On a new install, topic clustering setup tried to activate its skills before they were active, so the clustering job was not created and an error was logged.

</td></tr><tr><td>

ServiceNow Otto for Platform

</td><td>

13.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Advanced

</td><td>

3.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Foundation

</td><td>

3.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Prime

</td><td>

3.3.0

</td><td>

Updated plugin and app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Setup

</td><td>

6.2.2

</td><td>

New: Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

ServiceNow Otto for Setup Core

</td><td>

5.2.2

</td><td>

New: Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent

</td><td>

25.0.5

</td><td>

-   New: Admins can now configure advanced voice assistant behaviors through a unified user interface. Admins can enable or disable user interruption management, utterance labeling, transfer deflection, conversation cache, threat detection, dynamic voice pacing, agent matching, and live transfer safeguards directly in the admin interface. Each feature includes editable prompts and settings for granular control.
-   Admins can now enhance the Language and Voice admin page with improved layout and controls. The updated page covers all relevant states, supports auto-populated welcome messages when a secondary language exists, and exposes a dropdown for adding secondary languages. The 'What is a welcome message?' section is now presented as an accordion.
-   Admins can now adjust bot pacing \(TTS response speed\) in advanced settings. The response speed slider allows selection from slower to faster, with values stored for each assistant.
-   Admins can now link to UI16 condition setup for Promoted Items from the Assistant edit flow. A direct link enables admins to add conditions for Promoted Items, automatically adjusting their order based on defined criteria.
-   Admins can now pull persona customization data for audit purposes. Instance analyzer exports assistant persona and default persona values for all customer instances in a structured format.
-   Admins can now enable voice mode in Chat UI across all assistant deployments. A new configuration option allows the voice mode button to be shown for all assistants.
-   Admins can now test DTMF input in the Testing UI. During active voice mode test calls, a keypad icon opens a popup with a standard 12-key layout. Keypad input is sent as tones and displayed in the test transcript, supporting both single and multi-language scenarios.
-   Admins can now add omni agents alongside voice agents in the add voice agents modal and landing page. The interface supports adding both agent types for expanded coverage.
-   Changed: Admins experience improved user interface for Language and Voice page configuration. The welcome message auto-populates in English when a secondary language is present, the opening message and language input selection sections are updated, and the '+Add language' button is replaced by a dropdown.
-   Testing UI transcript bubbles have updated styling. Bubble padding is reduced, bubble size is wider, colors match the latest requester experience, and timestamp size is decreased for improved readability.
-   Testing UI now alerts when no AI agents are linked and moves the 'Switch to voice mode' banner to a tooltip. The interface provides clearer feedback and guidance during testing.
-   Admin Test UI now sends authentication tokens via request headers. This change improves authentication reliability during testing.
-   Fixed: Positive feedback header for Virtual Agent now matches the preview shown in Assistant Designer.
-   Conversation history is now correctly flushed before applying sensitivity filters, ensuring accurate filtering and transcript management.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent Configurations

</td><td>

20.0.2

</td><td>

Fixed: Defect fixes.

</td></tr><tr><td>

Setup Hub

</td><td>

4.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

Setup Hub Common

</td><td>

6.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

Setup Hub Config

</td><td>

6.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

Setup Hub Content

</td><td>

6.2.2

</td><td>

Customer admins can enable AI capabilities for their org from 'enable AI' module in Otto for Setup.

 Chat experience enhancements with Otto for Setup.

</td></tr><tr><td>

SPM Enterprise-Wide Deployment

</td><td>

1.1.1

</td><td>

-   Map dashboards to partitions in Demand Management to provide tailored layouts and settings for each partition. Administrators and users can view and manage dashboard-partition associations within the application.
-   Added partition support for portfolio and project mappings in the Portfolio Project \(pm\_m2m\_portfolio\_project\) table.
-   Users now see only the partitions they have access to when selecting from the Partition drop-down list in Demand Workspace, ensuring accurate visibility based on permissions.

</td></tr><tr><td>

Zero Touch Service Desk

</td><td>

3.4.8

</td><td>

-   Search and citations: Catalog Item is now a search source in the ZTSD Search Profile.
-   Domain-approved external citations are supported.
-   Admins can now see assignment groups on the specialist profile.
-   The agent preview pane opens automatically from the AI Agent card.
-   Hovering over agent and node map cards shows the full agent description.
-   Routing: A routing-only work note is posted when a routing rule reassigns the case.
-   The worker-specific reassign template is used when routing to a human.
-   Routing criteria are copied to a cloned AI Worker.
-   Links open in a new tab.
-   Portal URLs are now correct in the work notes.
-   KB and search: KB references are visible in ZTSD resolution when the caller has access to the article.
-   Transitively obtained references are checked against the search profile's scope.
-   Follow-up attachments are processed before a reply is posted.
-   The DARE MMS Attachment Extraction flow runs as the user instead of the system.

 Security: published support email addresses are now exempt from resolution redaction.

</td></tr></tbody>
</table>|App name|Last updated|Version number|
|--------|------------|--------------|
|@devsnc/behavior-form-intent-translator|2026-03-12|29.0.9|
|@devsnc/behavior-list-intent-translator|2026-03-12|29.0.9|
|@devsnc/behavior-ui-interaction|2026-09-10|29.4.8|
|@devsnc/behavior-uibtk-media|2026-09-10|29.6.6|
|@devsnc/behavior-uibtk-supporting-records|2026-09-10|29.6.6|
|@devsnc/library-uibtk-caching|2026-09-10|29.6.6|
|@devsnc/library-uibtk-commons|2026-09-10|29.6.6|
|@devsnc/library-uibtk-macroponent|2026-09-10|29.6.6|
|@devsnc/library-uibtk-screen|2026-09-10|29.6.6|
|@devsnc/library-uibtk-undo-redo|2026-09-10|29.6.6|
|@devsnc/library-uibtk-ux-value-resolver|2026-09-10|29.6.6|
|@devsnc/library-uibtk-uxvalue|2026-09-10|29.6.6|
|@devsnc/sn-customer-activity|2026-12-08|30.2.2|
|@devsnc/sn-customer-information|2026-03-12|25.2.0|
|@devsnc/sn-customer-information|2026-03-12|25.2.0|
|@devsnc/sn-customer-information|2026-03-12|25.2.0|
|@devsnc/sn-customer-information|2026-03-12|25.2.0|
|@devsnc/sn-customer-information|2026-03-12|25.2.0|
|@devsnc/sn-customer-information|2026-03-12|25.2.0|
|@devsnc/sn-devops-pipeline|2022-08-04|21.0.5|
|@devsnc/sn-feedback|2025-12-11|2.0.0|
|@devsnc/sn-help-setup|2026-03-12|29.0.0|
|@devsnc/sn-interaction-builder|2026-09-10|29.4.16|
|@devsnc/sn-list-selector|2026-03-12|26.1.3|
|@devsnc/sn-ui-interaction-modals|2026-09-10|29.4.8|
|@devsnc/sn-uibtk-actionable-list-item|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-builder-in-builder|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-client-state-config-panel|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-conditional-renderer|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-content-tree-picker|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-create-page|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-data-navigator|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-diff-renderer|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-domain-picker|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-draggable-dialog|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-draggable-list|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-editor-header|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-element-context-menu|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-element-navigator|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-element-properties-configuration-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-events-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-experience-assistant|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-extension-point-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-features-catalog-modal|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-form-factor-controls|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-formula-builder|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-icon|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-instance-config-editor|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-is-hidden-property-input|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-json-navigator|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-loader|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-mcp-event-definitions-config-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-mcp-props-config-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-menu-elements|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-minimized-dialogs-dropdown|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-modal|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-param-row|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-placeholder|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-preset-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-props-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-replace-component|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-scope-picker|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-script-config-panel|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-shelf-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-site-map|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-stage-preview|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-stage-scale-controls|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-style-pane|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-style-provider|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-style-select|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-tabs|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-test-values-editor|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-text-link|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-toolbox|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-transaction-alert|2026-09-10|29.6.6|
|@devsnc/sn-uibtk-viewport-config-panel|2026-09-10|29.6.6|
|@devsnc/sn-vtb|2025-12-11|26.0.0|
|@devsnc/uibtk-api|2026-09-10|29.6.6|
|@devsnc/uibtk-uxf-assets|2026-09-10|29.6.6|
|@servicenow/sn-ai-engagement-experience|2026-11-05|3.8.0|
|@servicenow/sn-builder-core|2026-09-10|29.5.14|
|@servicenow/sn-cb-api|2025-05-01|27.2.29|
|@servicenow/sn-cb-asset-picker|2025-05-01|27.2.29|
|@servicenow/sn-cb-commons|2025-05-01|27.2.29|
|@servicenow/sn-cb-events-navigator|2025-05-01|27.2.29|
|@servicenow/sn-cb-experiences|2025-05-01|27.2.29|
|@servicenow/sn-cb-presets|2025-05-01|27.2.29|
|@servicenow/sn-cb-property-navigator|2025-05-01|27.2.29|
|@servicenow/sn-cb-property-pane|2025-05-01|27.2.29|
|@servicenow/sn-cb-slide-modal|2025-05-01|27.2.29|
|@servicenow/sn-cb-theme-picker|2025-05-01|27.2.29|
|@servicenow/sn-cb-usage|2025-05-01|27.2.29|
|@servicenow/sn-component-builder|2026-09-10|29.5.13|
|@servicenow/sn-controller-builder|2026-09-10|29.5.10|
|@servicenow/sn-enhanced-content-editor|2026-10-08|32.7.5|
|@servicenow/sn-preset-builder|2026-09-10|29.5.10|
|360 degree relationship visualization|2026-06-16|22.3.0|
|ACC Admin Workspace|2025-12-11|1.0.0|
|Access Analyzer|2026-11-25|6.0.93|
|Access Management Automation|2023-12-07|2.1.0|
|Access Management Flow Wizards|2021-09-16|1.0.1|
|Accounts Payable Invoice Processing|2026-09-10|13.2.7|
|Accounts Payable Operations integration with Document Intelligence|2026-09-10|13.2.5|
|ACL Assessment for Reports|2025-01-30|3.1.2|
|Action Status Automation|2026-03-12|2.0.0|
|Activity Timer|2026-03-12|1.0.2|
|Admin Center|2026-08-07|6.2.1|
|Admin Experience for Hardware Asset Management|2026-09-10|1.0.0|
|Admin Experience Framework|2026-03-12|5.3.0|
|Admin Workspace for Service Providers \(SPs\)|2025-07-31|1.1.4|
|Adobe Experience Platform Spoke|2025-01-02|2.2.0|
|Adobe Sign Spoke|2025-10-16|2.7.2|
|Advanced AI Search Management Tools|2025-12-11|8.0.1|
|Advanced Appointment Booking|2026-03-12|30.0.1|
|Advanced Approval Management|2026-10-08|2.7.0|
|Advanced Promotion Engine|2025-12-11|4.2.1|
|Advanced Recommended actions for ITSM|2025-09-10|8.1.0|
|Advanced Response Automation for Smart assessments|2026-09-10|23.0.2|
|Advanced Work Assignment for CSM|2026-03-12|1.0.4|
|Advanced Work Assignment for Legal Service Delivery|2025-06-05|1.1.1|
|Advanced Work Assignment for Source-to-Pay Operations|2025-12-11|3.1.1|
|Advanced Work Assignment for Supplier Lifecycle Operations|2026-09-10|10.0.0|
|Advanced Work Assignment for Supplier Lifecycle Operations|2026-09-10|10.0.0|
|AES Application Object Templates|2026-10-08|30.1.2|
|AES Application Object Wizard Components|2026-10-08|30.1.2|
|AES Catalog Builder|2025-12-11|28.2.1|
|AES Catalog Builder Wizard|2025-12-11|28.2.1|
|AES Decision Table Builder Templates|2023-02-02|4.0.0|
|AES Decision Table Builder Wizard|2023-02-02|4.0.0|
|AES Flow Templates|2025-12-11|28.2.1|
|AES Flow Wizards|2025-12-11|28.2.1|
|AES Mobile Templates|2025-12-11|28.2.1|
|AES Mobile Wizards|2025-12-11|28.2.1|
|AES Notification Builder Component|2025-12-11|28.2.1|
|AES Portal UI Template|2025-12-11|28.2.1|
|AES Role Builder|2025-12-11|28.2.1|
|AES Role Builder Component|2025-12-11|28.2.1|
|AES Table Builder Wizard|2025-12-11|28.2.1|
|AES UI Template Wizards|2025-12-11|28.2.1|
|AES Workspace UI Template|2025-12-11|28.2.1|
|Agency Support Model|2026-09-10|4.0.1|
|Agency Support Model|2026-09-10|4.0.1|
|Agent Client Collector for Investigation|2026-09-10|9.4.2|
|Agent Client Collector for Security Incident Response|2023-05-04|20.2.0|
|Agent Client Collector for Visibility Content|2026-09-10|2.0.4|
|Agent Client Collector Framework|2026-09-10|7.0.4|
|Agent Client Collector Log Analytics|2025-12-11|3.9.1|
|Agent Client Collector Monitoring|2026-01-20|3.16.1|
|Agent Client Collector Spoke|2024-01-04|1.1.5|
|Agent Forecast|2025-12-11|5.7.0|
|Agent Messaging Component|2026-03-12|3.0.17|
|Agent Workspace for HR Case Management|2026-08-07|4.6.2|
|Agent-Initiated Messaging Interface|2026-03-12|1.0.22|
|Agentic Contact Center for Banking|2026-09-04|1.4.5|
|Agentic Contact Center for Insurance|2026-09-04|1.3.3|
|Agentic Usage Overview Dashboard|2026-09-10|1.2.0|
|Agile Development v2|2023-02-02|1.1.0|
|Agile Integrations Common|2025-12-11|1.4.0|
|Aha! Spoke|2026-01-20|1.7.2|
|AI Admin Center|2026-11-05|6.2.5|
|AI Admin Hub|2026-11-05|11.1.3|
|AI Agent Advisor|2026-11-05|1.5.1|
|AI agents and skills for Quote Management|2026-07-09|3.0.1|
|AI Agents for ACC|2026-04-09|1.0.3|
|AI Agents for AIOps|2026-11-05|1.16.1|
|AI Agents for Core Business Suite|2026-08-07|3.3.2|
|AI Agents for CSM - Complaint Case|2026-11-05|1.5.2|
|AI Agents for CSM - Major Issue Management|2026-11-05|1.0.0|
|AI Agents for Customer Success Management|2026-10-08|2.7.22|
|AI Agents for Discovery|2026-09-10|3.2.2|
|AI Agents for Domain Separation|2026-04-09|1.0.5|
|AI Agents for Employee Experience|2026-11-19|2.3.5|
|AI Agents for Enterprise|2026-11-05|1.1.1|
|AI Agents for Health and Safety|2026-10-08|1.4.3|
|AI Agents for Health Log Analytics|2026-10-08|2.7.2|
|AI Agents for HR Service Delivery|2026-10-08|7.4.3|
|AI Agents for ITAM|2026-11-19|5.2.1|
|AI Agents for Meetings|2026-10-08|1.0.11|
|AI Agents for Retail Service Management|2026-09-10|1.6.0|
|AI Agents for Service Exchange Provider|2026-11-05|1.1.13|
|AI agents for SLO|2026-11-05|2.4.0|
|AI agents for Synthetic Monitoring|2026-07-09|1.4.4|
|AI Agents for Talent|2026-10-08|6.1.0|
|AI Agents for Telecommunications, Media and Technology|2026-10-08|6.3.2|
|AI Agents for Telecommunications, Media and Technology|2026-10-08|6.3.2|
|AI Agents for Universal Request|2026-09-10|1.1.3|
|AI Agents for Workplace Service Delivery|2026-10-08|3.3.12|
|AI Agents Platform Usecase|2025-03-12|1.0.5|
|AI Analytics|2026-11-19|5.5.4|
|AI Asset Management|2026-11-05|6.3.4|
|AI Authoring for Catalog Builder|2026-09-10|8.0.3|
|AI Case Management|2026-10-08|23.1.1|
|AI Control Tower|2026-11-05|7.1.9|
|AI Control Tower - Evaluations|2026-11-05|4.2.3|
|AI Control Tower Core|2026-11-05|9.1.2|
|AI Control Tower for Enterprise AI Foundation|2026-11-05|1.9.7|
|AI Control Tower for ServiceNow Otto|2026-11-05|7.1.2|
|AI Dashboard Insights|2026-08-07|1.3.4|
|AI Data Explorer|2026-11-05|5.2.14|
|AI Data Kit|2026-11-05|9.1.6|
|AI Desktop Actions|2026-10-08|7.0.0|
|AI Desktop Actions Core|2026-10-08|7.0.0|
|AI Discovery|2026-11-05|2.11.2|
|AI Enhanced Recommended Actions|2026-08-07|1.0.5|
|AI Experience Framework|2026-11-19|1.4.5|
|AI Experience Framework Builder|2026-11-19|1.5.8|
|AI Experience Framework Components|2026-11-05|1.6.0|
|AI Experience Framework Components for Setup Hub|2026-11-05|1.6.0|
|AI Experience Framework Skills|2026-09-10|1.4.4|
|AI features for Deal Registration|2026-10-08|1.0.3|
|AI for document designer|2026-10-08|23.1.2|
|AI Help Framework|2026-11-05|2.0.7|
|AI Insight Engine|2026-11-05|4.2.1|
|AI Metric Engine|2026-11-05|2.3.1|
|AI Native Experience for AI Control Tower - ServicenowAI|2026-11-05|4.0.6|
|AI Platform skills|2026-09-10|3.2.2|
|AI Policy Framework|2026-11-05|2.0.12|
|AI Readiness Evaluation|2026-09-10|1.5.2|
|AI Risk and Asset Management for ServiceNow AI|2026-11-05|1.7.1|
|AI Risk and Compliance Content|2025-12-11|21.1.1|
|AI Risk and Compliance Integration with Control Tower|2026-11-05|23.2.1|
|AI Risk and Compliance Management|2026-11-05|23.2.1|
|AI sales activity association|2026-09-10|1.2.1|
|AI Search Admin Console|2026-09-04|9.2.4|
|AI Search for Customer Portals|2025-12-11|1.1.0|
|AI Search For Next Experience|2026-02-05|5.0.2|
|AI Search RAG|2026-09-10|7.0.3|
|AI Search Spoke|2023-09-20|2.0.3|
|AI Security and Privacy|2026-11-05|6.3.3|
|AI Service Graph Connector for Amazon|2026-11-05|2.3.4|
|AI Service Graph Connector for Google|2026-11-05|1.5.2|
|AI Service Graph Connector for Microsoft|2026-11-05|3.3.1|
|AI SGC Discovery|2026-11-05|2.2.0|
|AI Skill Kit|2026-11-05|10.2.1|
|AI slot-filling for catalog items|2026-08-07|1.4.5|
|AI Specialists for HR Service Delivery|2026-11-05|1.1.1|
|AI Specialists for Security Incident Response|2026-09-10|1.0.10|
|AI Trace Collector|2026-11-05|3.2.2|
|AI Troubleshooting|2026-11-05|4.1.7|
|AI Websearch|2026-10-08|4.1.2|
|AICT UI Application|2026-11-05|5.0.10|
|AIOps AI Specialist|2026-11-05|3.0.0|
|AIOps Dashboards|2025-12-11|26.2.0|
|AIOps Experience|2026-03-12|27.0.0|
|AIS ZTSD Gemma|2026-11-19|1.0.7|
|Aleph Alpha Spoke|2025-01-30|1.0.2|
|Alert Assist|2026-11-05|3.16.3|
|Alert Rules Management|2026-03-12|18.15.3|
|Amazon Alexa Spoke|2024-11-07|1.1.0|
|Amazon Bedrock Spoke|2026-10-08|1.6.0|
|Amazon CloudWatch Spoke|2022-12-01|1.0.2|
|Amazon Connect Spoke|2025-03-12|1.2.0|
|Amazon DynamoDB Spoke|2022-09-01|1.0.1|
|Amazon EBS Spoke|2023-09-20|1.0.2|
|Amazon EC2 Spoke|2025-09-10|1.4.0|
|Amazon Elastic Container Service Spoke|2023-09-07|1.0.2|
|Amazon RDS Spoke|2025-06-05|1.0.5|
|Amazon Route 53 Spoke|2022-12-01|1.0.2|
|Amazon S3 Spoke|2024-09-10|1.2.1|
|Amazon SNS Spoke|2023-09-07|1.1.0|
|Amazon SQS Spoke|2025-01-02|1.0.1|
|Amazon VPC Spoke|2023-09-07|1.0.3|
|Analytics Generation|2026-11-19|4.1.25|
|Analytics Pack for Contract Management Pro|2025-05-01|1.2.0|
|Analytics toolkit|2026-11-05|8.4.12|
|Ansible Spoke|2024-12-05|2.2.9|
|API Insights|2025-12-11|2.2.1|
|API Notification Management|2025-12-11|4.0.1|
|API Service Graph Connector for Apigee X|2025-10-16|2.2.2|
|API Service Graph Connector for AWS API Gateway|2025-09-10|2.2.0|
|API Service Graph Connector for Azure API Management|2025-07-31|2.2.0|
|API Service Graph Connector for Kong Gateway|2025-10-16|2.1.0|
|API Service Graph Connector for Kong Konnect|2025-10-16|1.0.0|
|APO - Foundation|2026-09-10|2.0.0|
|APO - Foundation|2026-09-10|2.0.0|
|APO - Prime|2026-09-10|2.0.0|
|APO - Prime|2026-09-10|2.0.0|
|App AutoUpgrade Client|2026-07-09|1.0.0|
|App Best Practices Shared|2026-06-16|29.2.0|
|App Collaboration Component|2025-12-11|28.2.1|
|App Engine - Prime|2026-10-08|30.2.4|
|App Engine Management Center|2026-06-16|29.2.1|
|App Engine Notifications|2026-10-08|30.1.2|
|App Engine Studio|2025-12-11|28.2.1|
|App Generation|2026-07-09|28.3.12|
|App Life Cycle AI Agents|2026-08-07|29.5.2|
|App Shell Utils|2026-03-12|29.0.0|
|App Studio Commons|2026-10-08|30.1.1|
|App Summary|2026-07-09|29.4.0|
|app-ai-metric-ui|2026-11-05|2.3.1|
|app-ent-data-map-components|2026-09-10|1.0.0|
|Applicant Center|2026-07-09|8.0.2|
|Application Common Configuration|2026-03-12|29.0.8|
|Application Insights|2021-11-18|2.0.3|
|Application Intake|2026-06-16|29.2.1|
|Application Portfolio Management integration with Policy and Compliance|2023-05-04|1.0.3|
|Application Portfolio Management integration with Risk Management|2023-05-04|1.0.2|
|Application Service Extensions|2024-11-07|1.1.7|
|Application spoke selector|2026-08-07|1.6.0|
|Appointment calendar component|2025-12-11|28.1.1|
|Approvals Hub integration with Workday|2025-07-31|2.0.1|
|Approvals Hub integration with Workday|2025-07-31|2.0.1|
|Approvals Hub integration with Workday|2025-07-31|2.0.1|
|Approvals Hub integration with Workday|2025-07-31|2.0.1|
|Approvals Hub integration with Workday|2025-07-31|2.0.1|
|ArcSight ESM Event Ingestion for Security Operations|2025-12-11|10.5.0|
|ArcSight Logger Integration for Security Operations|2024-11-07|10.4.1|
|Aria Systems Spoke|2023-04-06|2.1.2|
|Asana Spoke|2024-08-01|1.0.3|
|Asset Audit Response|2026-09-10|2.0.6|
|Asset Audit Response AI Advanced|2026-04-09|1.0.0|
|Asset Audits|2026-03-12|1.0.0|
|Asset Management - Procurement Integration|2024-11-07|1.0.1|
|Asset Management Common|2026-09-10|16.0.0|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Management for mobile|2025-07-31|27.0.2|
|Asset Security Posture Management|2025-12-11|5.5.1|
|Asset Shipments|2026-03-12|1.0.0|
|Assist Order Management AI Agent|2026-11-05|2.1.7|
|ATF Test Generator and Cloud Runner|2026-08-27|3.2.1|
|ATF troubleshooting agent|2026-03-12|1.0.6|
|Atlassian Administration Spoke|2025-01-30|1.0.1|
|Atlassian Jira Integration for Agile Development|2025-12-23|2.3.2|
|Atlassian Jira Integrations Common|2025-12-23|2.4.2|
|Attribute Pack|2025-07-31|5.0.0|
|Attribute Pack|2025-07-31|5.0.0|
|Attribute Pack|2025-07-31|5.0.0|
|Attribute propagation|2026-09-10|9.4.3|
|Attribute propagation|2026-09-10|9.4.3|
|Audio player component|2026-03-12|27.3.1|
|Authentication for conversational channels|2026-03-12|1.1.0|
|Automation Anywhere Spoke|2025-05-01|1.2.1|
|Automation Center|2026-08-07|15.1.1|
|Autonomous Engineer|2026-10-08|30.1.0|
|Autonomous workforce for Strategic Portfolio Management|2026-10-08|1.0.1|
|AWH for AI Control Tower|2026-11-05|4.0.4|
|AWS Certificate Manager Spoke|2022-09-21|1.0.1|
|AWS CloudFormation Spoke|2024-03-20|1.1.4|
|AWS Elastic Beanstalk Spoke|2024-06-06|1.0.3|
|AWS Elastic Load Balancing Spoke|2022-09-01|1.0.1|
|AWS IAM Spoke|2023-07-06|1.1.0|
|AWS Lambda Spoke|2023-09-07|1.1.3|
|AWS OpsWorks Spoke|2023-09-20|1.0.2|
|AWS Translate Spoke|2022-11-03|1.0.0|
|Azure Active Directory User Mapping|2026-07-09|1.13.0|
|Basic Scoring for Smart Assessments|2026-09-10|23.0.3|
|BCM mobile app|2025-12-11|9.1.3|
|Beans.ai Spoke|2026-03-12|29.0.7|
|BigFix Inventory Spoke|2023-09-07|1.5.4|
|Blue Prism Spoke|2022-09-21|1.0.2|
|BMC Remedy Spoke|2024-10-03|1.4.1|
|Bot Interconnect|2025-07-31|1.7.0|
|Box Spoke|2026-06-26|3.7.1|
|Breadcrumb navigation demo|2025-06-05|27.0.0|
|Breakdown Data Grid UI Component|2023-05-04|1.4.0|
|Broadcom Rally Integration with DevOps|2026-06-16|7.0.0|
|Browser Extension for Employee Center|2025-12-11|1.1.1|
|Bubble trend|2025-05-01|1.0.0|
|Build Agent \(Trial\)|2026-11-19|2.7.2|
|Build Agent Glide Tools|2026-03-12|1.0.10|
|Build Agent Premium|2026-10-08|1.7.0|
|Business Continuity Management Advanced|2026-10-08|2.1.2|
|Business Continuity Management Foundation|2026-10-08|2.1.3|
|Business Continuity Management Prime|2026-10-08|1.0.3|
|Business domain|2026-09-10|23.0.2|
|Business Location|2026-09-10|5.7.3|
|Business Object Core|2025-12-11|2.1.0|
|Business Object Core|2025-12-11|2.1.0|
|Business Portal|2026-06-16|2.4.0|
|Calendar component|2026-06-16|27.0.1|
|Calendly Spoke|2023-08-03|1.2.0|
|Capacity Management|2025-12-11|4.1.0|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Card data security|2025-07-31|1.0.1|
|Care Team Mobile|2026-03-12|1.2.0|
|Care Team Mobile|2026-03-12|1.2.0|
|Care Team Mobile|2026-03-12|1.2.0|
|Care Team Mobile|2026-03-12|1.2.0|
|Care Team Operations AI agent collection|2026-10-08|2.2.0|
|Care Team Portal|2026-03-12|2.2.0|
|Care Team Portal|2026-03-12|2.2.0|
|Care Team Portal|2026-03-12|2.2.0|
|Career Assessment|2026-06-16|3.3.0|
|Career Conversations|2026-08-07|3.11.2|
|Carousel component|2026-03-12|28.0.1|
|Case Digests|2026-03-12|2.0.0|
|Case lines and workflows|2026-10-08|4.6.2|
|Case Management for Invoice Operations|2026-09-10|2.1.0|
|Case Management for Invoice Operations|2026-09-10|2.1.0|
|Case Management for Invoice Operations|2026-09-10|2.1.0|
|Case Management for Invoice Operations|2026-09-10|2.1.0|
|Case Playbook for Complaints|2026-07-09|9.1.1|
|Case Playbook for Onboarding|2025-12-11|8.1.0|
|Case Playbook for Product Support|2025-07-31|6.0.1|
|Catalog Conversational Coverage|2026-09-10|6.2.1|
|CCG Content Pack|2024-11-07|1.3.12|
|CCO Dashboard|2025-12-11|2.0.8|
|CDM File Uploader|2023-11-02|1.0.1|
|CDO Dashboard|2025-12-11|2.0.5|
|Certificate Inventory and Management|2026-09-10|4.5.0|
|CFO Dashboard|2025-12-11|2.0.1|
|Change Management AI Orchestrator|2026-09-10|1.0.4|
|Change Management for Field Service|2025-01-02|1.1.2|
|Change Management for Service Operations Workspace|2026-09-10|9.4.2|
|Change Password Custom Component|2025-12-11|1.3.0|
|Channel Management|2025-12-11|7.0.0|
|Chat integration with Security Incident Management|2025-07-31|1.2.10|
|Chat Recommendation|2026-10-08|1.10.0|
|Chat Summarization for Virtual Agent|2026-11-05|1.12.10|
|Chat Zoom Connector|2023-01-12|1.0.6|
|Check Point Integration for Security Operations|2025-07-31|10.4.10|
|Checklist component|2025-12-11|26.0.0|
|CHRO Dashboard|2025-12-11|2.0.4|
|CIO Dashboard|2025-12-11|2.1.1|
|Cisco Webex Meetings Spoke|2024-08-01|2.3.3|
|Cisco Webex Teams Spoke|2025-12-11|2.3.6|
|CISO Dashboard|2025-12-11|2.0.5|
|Claim Common|2025-12-11|2.3.3|
|Claim Common|2025-12-11|2.3.3|
|Claim Common|2025-12-11|2.3.3|
|CLI Metadata|2021-04-15|1.1.2|
|Client Software Distribution 2.0|2025-12-11|1.4.0|
|Cloud Access Interface|2026-06-23|1.1.3|
|Cloud Action Library|2024-11-07|1.4.0|
|Cloud Configuration Governance|2025-12-11|1.6.0|
|Cloud Cost Management|2026-09-10|11.0.0|
|Cloud Cost Management Advanced|2026-11-05|1.1.1|
|Cloud Cost Management AWS|2026-09-10|11.0.0|
|Cloud Cost Management Azure|2026-09-10|11.0.0|
|Cloud Cost Management Core|2026-09-10|11.0.0|
|Cloud Cost Management GCP|2026-09-10|11.0.0|
|Cloud Cost Management Infra Stack|2026-09-10|11.0.0|
|Cloud Deployment Automation|2024-12-05|1.0.3|
|Cloud Discovery Workspace|2025-05-01|1.7.1|
|Cloud Flow Wizards|2022-08-24|1.2.1|
|Cloud Insights Billing|2024-04-04|6.0.1|
|Cloud Insights Billing|2024-04-04|6.0.1|
|Cloud Integrations AWS|2026-09-10|11.0.0|
|Cloud Integrations Azure|2026-09-10|11.0.0|
|Cloud Integrations Core|2026-09-10|11.0.0|
|Cloud Integrations GCP|2026-09-10|11.0.0|
|Cloud Migration Assessment|2024-11-07|1.4.0|
|Cloud Security Posture Management|2024-02-01|2.5.0|
|Cloud Services Catalog|2025-12-11|1.5.1|
|Cloud Services Catalog Terraform Connector|2025-12-11|1.9.1|
|Cloud Spend Dashboard|2022-06-02|1.0.3|
|Cloud Spend Reports AWS|2026-09-10|11.0.0|
|Cloud Spend Reports Azure|2026-09-10|11.0.0|
|Cloud Spend Reports Core|2026-09-10|11.0.0|
|Cloud Spend Reports GCP|2026-09-10|11.0.0|
|Cloud Storage|2026-03-12|6.1.0|
|Cloud Workspace|2025-12-11|2.2.0|
|Cloudify Spoke|2023-04-06|2.1.1|
|CMDB and CSDM Data Foundations Dashboards|2025-12-11|4.2.0|
|CMDB Application for APIs and CLI|2021-07-22|1.0.1|
|CMDB CI Class Models|2026-09-10|1.94.3|
|CMDB MCP Server|2026-11-05|2.1.0|
|CMDB Page Templates|2026-06-16|3.2.6|
|CMDB success advisor|2026-10-08|3.2.0|
|CMDB Workspace|2026-10-08|9.7.0|
|Coaching|2026-10-08|9.9.3|
|Coaching With Learning|2026-03-12|5.4.2|
|Coaching with Learning Migration Utility|2021-09-16|1.0.1|
|Collaboration applications - common|2025-12-11|1.1.0|
|Collaboration Request|2025-12-11|28.2.1|
|Collaboration Services|2025-12-11|3.12.2|
|Collaboration Services for Service Operations Workspace|2026-09-10|9.4.3|
|Collaboration UI Component for Major Security Incident Management Workspace|2024-11-07|1.2.1|
|Collaborative Work Management|2026-09-10|11.0.1|
|Collaborative Work Management - Advanced|2026-10-08|2.2.2|
|Commercial Lines Claims|2026-03-12|4.4.0|
|Commercial Lines Claims|2026-03-12|4.4.0|
|Commercial Lines Claims|2026-03-12|4.4.0|
|Commercial Lines Servicing|2026-03-12|2.5.0|
|Commercial Lines Servicing|2026-03-12|2.5.0|
|Commercial Lines Servicing|2026-03-12|2.5.0|
|Commercial Lines Underwriting|2026-03-12|2.5.0|
|Commercial Lines Underwriting|2026-03-12|2.5.0|
|Commercial Lines Underwriting|2026-03-12|2.5.0|
|Common AI Framework|2026-10-08|2.1.1|
|Common Guidances|2026-09-10|16.0.2|
|Common Service Delivery|2026-09-10|15.0.0|
|Common UIB Wrapper Components|2025-12-11|1.5.1|
|Common Vendor Core|2026-09-10|5.0.2|
|Compatibility Management|2026-09-10|6.7.0|
|Compatibility Management|2026-09-10|6.7.0|
|Compatibility Management|2026-09-10|6.7.0|
|Compatibility Management|2026-09-10|6.7.0|
|Configurable Workspace for Order Management|2026-09-10|16.1.0|
|Configurable Workspace for Order Management|2026-09-10|16.1.0|
|Configuration Compliance|2025-12-11|15.5.3|
|Configuration Data Management|2024-03-20|5.0.2|
|Configuration Hub|2026-08-07|1.0.11|
|Configure, Price an Quote for Technology Provider - Advanced|2026-04-09|1.0.2|
|Configure, Price an Quote for Technology Provider - Foundation|2026-04-09|1.0.2|
|Configure, Price an Quote for Telecommunications - Advanced|2026-04-09|1.0.2|
|Configure, Price an Quote for Telecommunications - Foundation|2026-04-09|1.0.1|
|Configure, Price and Quote for Telecommunications, Media and Technology - Advanced|2026-04-09|1.0.1|
|Configure, Price and Quote for Telecommunications, Media and Technology - Foundation|2026-04-09|1.0.2|
|Confluence Cloud Spoke|2026-01-20|1.2.6|
|Confluent Kafka REST Proxy Spoke|2021-03-11|1.0.0|
|Contact card component|2025-12-11|26.0.0|
|Contact Center Integration Core|2025-12-11|1.4.4|
|Contact Tracing|2025-07-31|1.30.0|
|Content Engagement for Employee Center Pro|2026-03-12|1.4.1|
|Content Experiences|2026-07-09|33.1.0|
|Content Experiences|2026-07-09|33.1.0|
|Content Experiences|2026-07-09|33.1.0|
|Content library portal|2026-07-09|4.1.1|
|Content Pack for CMDB|2026-08-07|2.1.1|
|Content Publishing|2026-08-07|37.3.3|
|Content Understanding|2026-11-19|7.3.2|
|Context Menu Component for Configuration Data Management UI|2023-05-04|1.2.1|
|Context Rule Management|2026-09-10|10.8.1|
|Contract Management for Sales and Order Management|2025-12-11|1.1.0|
|Contract Management Pro|2025-12-11|1.6.0|
|Contract Management Pro - Prime|2026-10-08|1.0.23|
|Contract Management Pro for Legal Service Delivery|2025-12-11|3.0.2|
|Contract Management Pro MCP Server|2026-09-10|1.0.4|
|Contract Workspace|2025-12-11|1.7.2|
|Contractor Service Center|2025-12-11|1.0.7|
|Contracts and Entitlement Workflows|2025-12-11|13.0.0|
|Contracts Core components|2025-07-31|1.4.1|
|Conversation Evaluator|2026-10-08|3.2.2|
|Conversation Insights|2026-10-08|3.2.0|
|Conversational Analytics|2026-09-10|9.3.1|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Analytics UI Builder Components|2025-05-01|3.0.5|
|Conversational Appointment Booking Components|2023-09-07|2.0.5|
|Conversational Catalog Requests|2026-10-08|8.1.2|
|Conversational Help|2026-03-12|2.0.3|
|Conversational Integration with Alexa|2024-08-01|1.5.5|
|Conversational Integration with Apple Messages for Business|2026-03-12|1.3.0|
|Conversational Integration with Facebook Messenger|2025-12-11|3.0.8|
|Conversational Integration with Google Business Messages|2024-02-01|1.1.1|
|Conversational Integration with Google Chat|2025-12-11|2.0.4|
|Conversational Integration with LINE|2025-01-30|2.0.7|
|Conversational Integration with Microsoft Teams|2026-10-08|10.6.4|
|Conversational Integration with Slack|2026-11-05|6.1.6|
|Conversational Integration with WhatsApp \(powered by Twilio\)|2025-12-11|2.0.11|
|Conversational Interfaces - Diagnostics|2024-11-07|2.2.1|
|Conversational IVR with Amazon Connect|2025-07-31|1.6.3|
|Conversational SMS Integration with AWS End User Messaging|2025-01-30|1.0.2|
|Conversational SMS Integration with Twilio|2026-10-08|4.3.0|
|Conversational SMS Service Channel|2026-03-12|2.0.23|
|Conversational Studio|2026-11-19|14.0.4|
|Conversational subflows and actions|2026-08-07|30.0.4|
|Core Business Suite|2026-08-07|3.3.2|
|Core Business Suite Advanced|2026-08-07|3.3.2|
|Core Business Suite Advanced for Finance|2026-08-07|3.3.2|
|Core Business Suite Advanced for Health and Safety|2026-08-07|3.3.2|
|Core Business Suite Advanced for Health and Safety|2026-08-07|3.3.2|
|Core Business Suite Advanced for Human Resources|2026-08-07|3.3.2|
|Core Business Suite Advanced for Legal|2026-08-07|3.3.2|
|Core Business Suite Advanced for Source to Pay|2026-08-07|3.3.2|
|Core Business Suite Advanced for Workplace Services|2026-11-05|3.3.5|
|Core Business Suite Analytics|2026-08-07|3.3.1|
|Core Business Suite for Finance|2026-08-07|3.3.2|
|Core Business Suite for Health and Safety|2026-08-07|3.3.2|
|Core Business Suite for Health and Safety|2026-08-07|3.3.2|
|Core Business Suite for Human Resources|2026-08-07|3.3.2|
|Core Business Suite for Legal|2026-08-07|3.3.2|
|Core Business Suite For Source To Pay|2026-08-07|3.3.2|
|Core Business Suite For Workplace Service Delivery|2026-08-07|3.3.3|
|Core Business Suite For Workplace Service Delivery|2026-08-07|3.3.3|
|Core Business Suite Foundation|2026-08-07|3.3.2|
|Core Business Suite Foundation for Finance|2026-08-07|3.3.2|
|Core Business Suite Foundation for Health and Safety|2026-08-07|3.3.2|
|Core Business Suite Foundation for Health and Safety|2026-08-07|3.3.2|
|Core Business Suite Foundation for Human Resources|2026-08-07|3.3.2|
|Core Business Suite Foundation for Legal|2026-08-07|3.3.2|
|Core Business Suite Foundation for Source to Pay|2026-08-07|3.3.2|
|Core Business Suite Foundation for Workplace Services|2026-08-07|3.3.3|
|Core Business Suite Foundation for Workplace Services|2026-08-07|3.3.3|
|Core Business Suite Prime|2026-08-07|3.3.2|
|Core Business Suite Prime for Finance|2026-08-07|3.3.2|
|Core Business Suite Prime for Health and Safety|2026-09-10|3.3.3|
|Core Business Suite Prime for Human Resources|2026-08-07|3.3.2|
|Core Business Suite Prime for Legal|2026-08-07|3.3.2|
|Core Business Suite Prime for Source to Pay|2026-08-07|3.3.2|
|Core Business Suite Prime for Workplace Services|2026-11-05|3.3.5|
|Cornerstone Spoke|2026-07-09|1.6.0|
|Coupa Spoke|2025-10-16|4.14.0|
|COVID-19 Global Health Data Set|2024-05-09|1.20.3|
|CPQ - Advanced|2026-04-09|1.0.1|
|CPQ - Foundation|2026-04-09|1.0.1|
|CPQ Config Agent A2A|2026-09-10|1.1.7|
|CPQ Configurator|2026-06-16|1.4.0|
|CPQ for Manufacturing Advanced|2026-10-08|4.0.0|
|CPQ for Manufacturing Advanced|2026-10-08|4.0.0|
|CPQ for Manufacturing Foundation|2026-10-08|4.0.0|
|CPQ for Manufacturing Foundation|2026-10-08|4.0.0|
|CPQ Integration|2026-07-09|3.3.0|
|CPRO Dashboard|2025-12-11|2.0.5|
|Craft Spoke|2024-11-07|1.0.0|
|Craft.co Integration for Supplier Lifecycle Operations|2026-09-10|9.0.0|
|Craft.co Integration for Supplier Lifecycle Operations|2026-09-10|9.0.0|
|Creator Studio|2025-12-11|28.2.1|
|Creator Studio Configurations|2025-12-11|28.2.1|
|Creator Studio Configurations|2025-12-11|28.2.1|
|Credentials Core|2026-06-16|1.2.0|
|Credly Spoke|2026-06-16|1.1.0|
|Critical Event Management|2026-07-09|1.2.5|
|CRM API Core|2026-09-10|7.4.1|
|CRM Core|2026-09-10|1.10.1|
|CRM Flow Wizards|2023-04-06|1.0.1|
|CRM Outlook Add-in|2026-09-10|1.2.1|
|CRM Territory Extensions|2026-03-12|2.0.3|
|CRM Touchpoint|2026-09-10|1.6.1|
|CRO Dashboard|2025-12-11|2.0.10|
|CrowdStrike Falcon EDR Integration for Threat Intelligence Security Center|2024-11-07|3.0.0|
|CrowdStrike Falcon Host for Security Operations|2024-11-07|10.4.5|
|CrowdStrike Falcon Insight Integration for Security Operations|2026-01-20|1.4.1|
|CrowdStrike Falcon Sandbox Integration for Security Operations|2024-09-10|11.0.10|
|CrowdStrike Spoke|2025-01-30|1.1.0|
|Cryptographic Asset Compliance|2026-10-08|1.1.1|
|CSC Content Pack|2025-12-11|1.7.0|
|CSM - Advanced|2026-11-05|2.2.3|
|CSM - Foundation|2026-11-05|2.2.3|
|CSM - Prime|2026-11-05|2.2.3|
|CSM Account Hierarchy|2026-03-12|30.0.3|
|CSM Account Hierarchy|2026-03-12|30.0.3|
|CSM Configurable Workspace|2026-12-11|26.0.4|
|CSM Contributor User|2026-09-10|2.5.3|
|CSM Data Classification|2025-07-31|1.0.0|
|CSM Extension for Proxy Contacts|2026-03-12|2.0.0|
|CSM MCP Server|2026-10-08|1.4.6|
|CTO Voice AI Agents|2026-10-08|2.2.0|
|Custom App Record Summarization|2026-10-08|30.2.3|
|Customer Central|2026-12-08|30.2.3|
|Customer Contracts and Entitlements|2026-09-10|15.0.1|
|Customer Data Models for B2B2C|2025-07-31|2.1.0|
|Customer Discovery Hub|2026-07-09|1.2.2|
|Customer Discovery Hub|2026-07-09|1.2.2|
|Customer Engagement Sequences|2025-12-11|2.0.1|
|Customer Household Data Model|2026-09-10|2.0.11|
|Customer Install Base Characteristics|2026-09-10|2.5.4|
|Customer Install Base Management|2026-09-10|4.10.3|
|Customer Life Cycle Management Self Service|2025-12-11|2.1.1|
|Customer Life Cycle Management Workflows|2025-12-11|5.1.1|
|Customer Project Management|2026-03-12|2.0.0|
|Customer Request for Quote|2025-12-11|1.0.0|
|Customer Request for Quote|2025-12-11|1.0.0|
|Customer Request for Quote|2025-12-11|1.0.0|
|Customer Request for Quote|2025-12-11|1.0.0|
|Customer Request for Quote|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Request for Quote Data Model|2025-12-11|1.0.0|
|Customer Service Case Action Status|2026-06-16|2.0.2|
|Customer Service Case Types|2026-09-10|4.5.3|
|Customer Service Document Template|2026-03-12|2.0.0|
|Customer Service integration with Social Media Store|2026-03-12|1.0.2|
|Customer Service Management AI agent collection|2026-11-05|9.0.2|
|Customer Service NLU Model for Virtual Agent Conversations|2026-03-12|1.0.5|
|Customer Service Portal|2026-06-16|25.3.3|
|Customer Service Problem Management|2025-12-11|5.0.2|
|Customer Service RMA AI Agents|2026-09-10|1.1.4|
|Customer Service Virtual Agent Conversations|2026-04-09|1.0.5|
|Customer Service with Request Management|2026-04-09|2.1.0|
|Customer Service with Service Management|2026-03-12|2.0.1|
|Customer Service with Service Portfolio Management \(SPM\)|2025-01-30|2.0.1|
|Cyber Physical Systems Control Tower Advanced|2026-09-10|1.0.2|
|Cyber Physical Systems Control Tower Foundation|2026-09-10|1.0.2|
|Cyber Physical Systems Control Tower Prime|2026-09-10|1.0.2|
|Cybersecurity Executive Dashboard|2025-05-01|2.4.3|
|Dashboard and visualization export|2026-09-10|1.4.1|
|Data Collection for Oracle Global Licensing and Advisory Services|2025-12-11|1.11.0|
|Data Context Engine|2026-06-16|3.3.2|
|Data Context Engine|2026-06-16|3.3.2|
|Data Context Engine|2026-06-16|3.3.2|
|Data Discovery|2026-12-22|9.1.1|
|Data Foundation Model|2026-09-10|1.13.2|
|Data Grid UI Component|2026-11-05|26.0.15|
|Data Loss Prevention Incident Response|2026-02-05|2.2.2|
|Data Model for Order Management|2026-09-10|17.1.0|
|Data Model for SBOM|2025-12-11|4.2.1|
|Data Model Navigator|2026-09-10|1.1.3|
|Data Privacy|2026-12-22|9.1.2|
|Data registry|2026-09-10|23.0.1|
|Data Relationships Framework|2026-09-10|12.0.2|
|DCNAM - Advanced|2026-09-10|2.3.0|
|DCNAM - Advanced|2026-09-10|2.3.0|
|DCNAM - Advanced|2026-09-10|2.3.0|
|Decision Builder|2026-04-09|29.1.4|
|Decision Table Builder|2026-04-09|29.1.6|
|Deployment Pipeline|2026-10-08|30.1.2|
|DevOps Change Health Scan Content Pack|2025-12-11|6.2.0|
|DevOps Change Velocity|2026-06-16|7.0.0|
|DevOps Config|2024-11-07|5.2.0|
|DevOps Config Exporter Content Pack|2023-08-03|2.3.0|
|DevOps Config Policy Content Pack|2023-11-02|1.6.0|
|DevOps Data Model|2026-06-16|7.0.0|
|DevOps Feature Flag Integrations|2026-06-16|7.0.0|
|DevOps Flow Wizards|2022-09-21|1.1.1|
|DevOps Insights|2026-06-16|7.0.0|
|DevOps Integration with Argo CD|2026-06-16|7.0.0|
|DevOps Integrations|2026-06-16|7.0.0|
|DevOps Vulnerability Integrations|2026-06-16|7.0.0|
|DevOps Workspace|2026-06-16|7.0.0|
|DEX Application and Device Health|2026-09-10|5.2.3|
|DEX Content Playbook|2026-09-10|5.2.2|
|DEX Desktop Assistant|2026-08-07|5.1.1|
|DEX Desktop Assistant|2026-08-07|5.1.1|
|DEX Desktop Assistant|2026-08-07|5.1.1|
|DEX for Microsoft 365|2026-06-16|4.3.0|
|DEX for Microsoft 365|2026-06-16|4.3.0|
|DEX for Microsoft 365|2026-06-16|4.3.0|
|DEX for Microsoft 365|2026-06-16|4.3.0|
|DEX for Microsoft 365|2026-06-16|4.3.0|
|DEX for Microsoft 365|2026-06-16|4.3.0|
|DEX for Zoom|2026-07-09|5.0.0|
|DEX for Zoom|2026-07-09|5.0.0|
|DEX for Zoom|2026-07-09|5.0.0|
|DEX for Zoom|2026-07-09|5.0.0|
|DEX for Zoom|2026-07-09|5.0.0|
|DEX Self Service|2026-08-07|5.1.1|
|DEX Self Service|2026-08-07|5.1.1|
|Diagram Builder|2026-05-05|30.0.0|
|Digital Experience Feedback Survey|2026-07-09|5.0.0|
|Digital Experience Feedback Survey|2026-07-09|5.0.0|
|Digital Experience Feedback Survey|2026-07-09|5.0.0|
|Digital Experience Feedback Survey|2026-07-09|5.0.0|
|Digital Experience Feedback Survey|2026-07-09|5.0.0|
|Digital Experience Score|2026-08-07|5.1.1|
|Digital Experience Score|2026-08-07|5.1.1|
|Digital Experience Score|2026-08-07|5.1.1|
|Digital Integration Management|2026-08-07|1.6.4|
|Digital Portfolio Management|2026-01-20|7.4.1|
|Digital Product Release|2025-12-11|2.3.2|
|Digital Product Release Data Model|2026-09-10|2.6.1|
|Digital Product Release Policy Content Pack|2025-07-31|2.2.0|
|Digital Product Release Workspace|2025-12-11|2.3.0|
|Digital Resilience Third-party Information Register|2025-12-11|21.1.7|
|Digital Signature API|2024-08-01|26.0.0|
|Digital Signature API|2024-08-01|26.0.0|
|Digital Signature API|2024-08-01|26.0.0|
|Digital Signature API|2024-08-01|26.0.0|
|Digital Signature API|2024-08-01|26.0.0|
|Digital Signature API|2024-08-01|26.0.0|
|Digital signature component|2025-07-31|27.1.0|
|Discovery Admin Workspace|2026-06-16|1.17.0|
|Discovery and Service Mapping Patterns|2026-11-24|1.35.2|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Content Pack for US Regulations|2025-12-11|1.1.3|
|Dispute Rules Content Pack for Mastercard|2025-12-11|3.0.0|
|Dispute Rules Content Pack for Mastercard|2025-12-11|3.0.0|
|Dispute Rules Content Pack for Mastercard|2025-12-11|3.0.0|
|Dispute Rules Content Pack for Mastercard|2025-12-11|3.0.0|
|Dispute Rules Content Pack for Mastercard|2025-12-11|3.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Nacha|2025-12-11|1.0.0|
|Dispute Rules Content Pack for Visa|2025-12-11|5.5.0|
|Dispute Rules Content Pack for Visa|2025-12-11|5.5.0|
|Dispute Rules Content Pack for Visa|2025-12-11|5.5.0|
|Dispute Rules Content Pack for Visa|2025-12-11|5.5.0|
|Dispute Rules Content Pack for Visa|2025-12-11|5.5.0|
|DLP Incident Response integration with ICAP|2026-01-20|1.1.1|
|DLP Incident Response integration with Microsoft|2026-01-20|1.3.1|
|DLP Incident Response integration with Netskope|2026-01-20|1.2.1|
|DLP Incident Response integration with Proofpoint|2025-12-11|1.1.0|
|DLP Incident Response integration with Symantec|2026-01-20|1.3.1|
|DocIntel Vision AI Agent|2026-06-16|2.0.1|
|Docker Spoke|2025-07-10|2.3.4|
|Document Approval App Template|2025-12-11|28.2.1|
|Document display component|2025-05-01|27.0.0|
|Document Flow Wizards|2022-09-21|2.0.2|
|Document Intelligence|2026-08-07|8.0.9|
|Document Intelligence Admin|2025-12-11|4.1.0|
|Document Intelligence for Accounts Payable Operations Content Pack|2025-12-11|2.0.0|
|Document Intelligence for Contract Management Content Pack|2026-07-09|1.5.0|
|Document Processor|2026-07-09|1.8.6|
|Document Processor|2026-07-09|1.8.6|
|Document Processor|2026-07-09|1.8.6|
|Document Processor|2026-07-09|1.8.6|
|Document Processor|2026-07-09|1.8.6|
|Document Processor|2026-07-09|1.8.6|
|Document Processor|2026-07-09|1.8.6|
|Document Service Framework for Google Drive|2025-07-31|3.0.0|
|Document Service Framework for OneDrive|2025-07-31|3.0.0|
|Document Template Integration with AdobeSign|2025-12-11|1.7.0|
|Document Template integration with DocuSign|2026-03-12|1.7.1|
|Document Templates|2026-07-09|29.0.1|
|DocuSign Activities for PAD|2023-01-12|1.1.3|
|Docusign eSignature Spoke|2026-02-05|4.2.2|
|Dropbox Business Spoke|2024-03-07|1.0.5|
|Dun and Bradstreet DirectPlus Spoke|2025-01-30|1.0.0|
|Dynamic Guidance|2026-10-08|28.6.2|
|Dynamic Related Records for Configurable Workspace|2026-06-16|25.7.0|
|EA MCP Server|2026-10-08|2.0.2|
|Elasticsearch Integration for Security Operations|2024-11-07|10.3.4|
|Email Interaction Core|2025-12-11|1.0.3|
|Email Interaction for CSM|2025-12-11|1.5.0|
|Emergency Alert App Template|2025-12-11|28.2.1|
|Emergency Exposure Management|2025-07-31|1.27.0|
|Emergency Outreach|2025-07-31|1.34.0|
|Emergency Self Report|2025-07-31|1.21.0|
|Employee Center|2026-11-19|44.4.4|
|Employee Center for Microsoft Viva Connections|2025-07-31|2.0.8|
|Employee Center integration with Zoom|2025-12-11|2.0.16|
|Employee Center Pro|2026-07-09|42.0.4|
|Employee Center Pro Kiosk|2025-12-11|2.3.4|
|Employee Experience Foundation|2026-11-05|30.0.4|
|Employee experience taxonomy|2026-10-08|28.3.0|
|Employee Experience VA Components|2023-08-03|1.0.0|
|Employee Experience VA topics and topic blocks|2023-05-04|1.1.2|
|Employee Goals|2026-08-07|1.4.3|
|Employee Health Screening|2025-07-31|1.28.0|
|Employee Profile|2026-11-05|14.3.3|
|Employee Readiness Core|2025-12-11|1.42.0|
|Employee Readiness Surveys|2025-07-31|1.5.3|
|Employee Slate \(built for Now Assist\)|2026-11-19|1.6.4|
|Employee Travel Safety|2025-12-11|1.22.0|
|Engagement dashboard for AI Control Tower|2025-12-12|3.0.11|
|Engagement Messenger|2026-01-20|5.12.1|
|Enhanced Features for IRM Enterprise|2026-10-08|23.1.0|
|Enhanced Features for IRM Professional|2026-10-08|23.1.0|
|Enterprise Architecture - Advanced|2026-06-16|1.0.1|
|Enterprise Architecture - Prime|2026-06-16|1.0.1|
|Enterprise Architecture Cloud Assessment|2025-01-30|1.0.1|
|Enterprise Architecture for AICT|2026-10-08|1.0.1|
|Enterprise Architecture Workspace|2026-10-08|10.1.3|
|Enterprise Asset Management Advanced|2026-09-10|2.0.0|
|Enterprise Asset Management for DCNAM|2026-09-10|2.0.0|
|Enterprise Asset Management for DCNAM Advanced|2026-09-10|2.0.0|
|Enterprise Asset Management for Facilities|2024-08-01|1.0.0|
|Enterprise Asset Management for Healthcare|2026-09-10|2.0.0|
|Enterprise Asset Management for Healthcare Advanced|2026-09-10|2.0.1|
|Enterprise Asset Management for Providers|2025-12-11|1.0.0|
|Enterprise Data Transform|2026-11-05|1.0.3|
|Enterprise Modeling and Visualization|2026-06-16|6.2.2|
|Enterprise Modeling Common|2026-06-16|3.8.0|
|Enterprise Portfolio|2025-12-11|1.3.0|
|Enterprise Service Management Integrations Framework|2025-07-31|3.8.2|
|Entitlements Verification|2026-09-10|6.2.1|
|Equifax Spoke|2023-08-03|1.0.0|
|ER integration with NAVEX|2024-02-01|1.1.1|
|ERP Customization Mining|2025-05-01|7.0.5|
|ERP Integration Framework|2026-06-16|19.0.3|
|ESG integration with DEX|2025-12-11|21.1.0|
|ESG Risk Management|2025-12-11|21.0.1|
|Ethoca Spoke|2025-07-31|3.0.1|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Inquiry|2025-07-31|1.4.0|
|Event Management Connectors|2026-03-12|2.18.2|
|Event Management Core|2026-03-12|23.14.3|
|Event Registration App Template|2025-12-11|28.2.1|
|Expanded Model and Asset Classes|2026-09-10|2.17.1|
|Expense Pre-Approval Template|2025-12-11|28.2.1|
|Experimentation Framework Core|2026-10-08|1.1.20|
|Export entities|2026-10-08|3.6.0|
|Export entities|2026-10-08|3.6.0|
|Export to PowerPoint|2025-12-11|2.3.0|
|Export to PowerPoint for Application Portfolio Management|2024-02-01|1.0.1|
|Export to PowerPoint for Strategic Portfolio Management|2025-12-11|1.4.2|
|External Agent Management Util Pack|2025-07-31|1.2.0|
|External Content Connectors|2026-09-10|9.0.6|
|External Content Connectors Admin|2026-09-10|9.0.6|
|External Content Connectors Adobe Acrobat Sign|2026-05-28|7.0.7|
|External Content Connectors Adobe AEM|2026-05-28|7.0.7|
|External Content Connectors Aha Roadmaps|2026-05-28|7.0.7|
|External Content Connectors Amazon S3|2026-05-28|7.0.7|
|External Content Connectors Application Suite|2026-05-28|7.0.7|
|External Content Connectors Asana|2026-05-28|7.0.7|
|External Content Connectors Box|2026-05-28|7.0.7|
|External Content Connectors Confluence Cloud|2026-05-28|7.0.7|
|External Content Connectors Cornerstone|2026-05-28|7.0.7|
|External Content Connectors Docusign|2026-05-28|7.0.7|
|External Content Connectors Dropbox|2026-05-28|7.0.7|
|External Content Connectors FluidTopics|2026-05-28|7.0.7|
|External Content Connectors GitHub Enterprise Cloud|2026-05-28|7.0.7|
|External Content Connectors Gitlab|2026-05-28|7.0.7|
|External Content Connectors Google Drive|2026-05-28|7.0.7|
|External Content Connectors Hubspot|2026-05-28|7.0.7|
|External Content Connectors Jira Cloud|2026-05-28|7.0.7|
|External Content Connectors Lucid|2026-05-28|7.0.7|
|External Content Connectors Microsoft OneDrive|2026-05-28|7.0.7|
|External Content Connectors Microsoft Teams|2026-05-28|7.0.7|
|External Content Connectors Miro|2026-05-28|7.0.7|
|External Content Connectors Monday.com|2026-05-28|7.0.7|
|External Content Connectors Notion|2026-05-28|7.0.7|
|External Content Connectors SAP Document Management System|2026-05-28|7.0.7|
|External Content Connectors ServiceNow Instance|2026-05-28|7.0.7|
|External Content Connectors Sharepoint Online|2026-05-28|7.0.7|
|External Content Connectors Slack|2026-05-28|7.0.7|
|External Content Connectors Smartsheet|2026-05-28|7.0.7|
|External Content Connectors SN Docs|2026-09-10|9.0.6|
|External Content Connectors Trello|2026-05-28|7.0.7|
|External Content Connectors Viva Engage|2026-05-28|7.0.7|
|External Content Connectors Wordpress|2026-05-28|7.0.7|
|External Content Connectors Workday|2026-05-28|7.0.7|
|External Content Connectors Workvivo|2026-05-28|7.0.7|
|External Content Connectors Zendesk|2026-05-28|7.0.7|
|External Content Connectors Zoom|2026-05-28|7.0.7|
|External Credential Storage and Management Application|2025-12-11|1.3.1|
|External Legal Service Center|2025-12-11|1.2.0|
|External Trigger Builder|2026-03-12|1.1.0|
|F5 BIG-IP Spoke|2025-09-10|1.3.0|
|Fallout management|2026-09-10|8.0.0|
|Fallout management|2026-09-10|8.0.0|
|Fallout management|2026-09-10|8.0.0|
|FDIH Dashboard|2024-11-07|25.0.5|
|Field Service Advanced Capacity and Reservations Management|2026-03-12|30.0.3|
|Field Service Capacity and Reservations Management|2026-03-12|30.0.3|
|Field Service Contractor for mobile|2026-03-12|4.8.3|
|Field Service Contractor Management|2026-03-12|30.0.2|
|Field Service Management AI agent collection|2026-11-05|4.2.1|
|Field Service Management for Telecommunications|2025-12-11|3.0.2|
|Field Service Management Intelligent Task Recommendations|2026-03-12|29.0.6|
|Field Service Management Scheduling Automations|2026-03-12|29.0.6|
|Field Service Management Virtual Conferencing Integration|2026-03-12|30.0.0|
|Field Service Manager Mobile|2026-04-09|1.1.0|
|Field Service Manager Workforce|2026-04-09|1.1.0|
|Field Service Marketplace|2026-03-12|30.0.1|
|Field Service Mobile|2026-08-07|29.2.3|
|Field Service NLU Model for Virtual Agent Conversations|2025-07-31|1.3.0|
|Field Service Quality Management|2026-03-12|29.1.1|
|Field Service Territory Planning|2026-03-12|30.0.3|
|Field Service Virtual Agent Conversations|2025-07-31|1.7.0|
|Field Service with Service Locations support|2026-03-12|30.0.3|
|File Explorer Component for Security Operations|2025-08-22|1.2.13|
|File Explorer for Security Incident Response|2025-12-11|1.3.0|
|Finance and Procurement - Foundation|2026-09-10|2.0.0|
|Finance and Procurement - Foundation|2026-09-10|2.0.0|
|Finance and Procurement - Prime|2026-09-10|2.0.0|
|Finance and Procurement - Prime|2026-09-10|2.0.0|
|Finance Case Management|2026-06-16|1.5.1|
|Finance Common Architecture|2026-09-10|15.0.0|
|Finance Operations Workspace|2026-06-16|1.5.1|
|Financial Services Business Deposit Operations|2026-03-12|3.6.0|
|Financial Services Business Deposit Operations|2026-03-12|3.6.0|
|Financial Services Business Deposit Operations|2026-03-12|3.6.0|
|Financial Services Business Lifecycle|2026-03-12|3.6.0|
|Financial Services Business Lifecycle|2026-03-12|3.6.0|
|Financial Services Business Lifecycle|2026-03-12|3.6.0|
|Financial Services Business Loan Operations|2026-03-12|3.6.0|
|Financial Services Business Loan Operations|2026-03-12|3.6.0|
|Financial Services Business Loan Operations|2026-03-12|3.6.0|
|Financial Services Client Lifecycle|2026-03-12|3.6.0|
|Financial Services Client Lifecycle|2026-03-12|3.6.0|
|Financial Services Client Lifecycle|2026-03-12|3.6.0|
|Financial Services Complaint Management|2026-03-12|2.6.0|
|Financial Services Complaint Management|2026-03-12|2.6.0|
|Financial Services Complaint Management|2026-03-12|2.6.0|
|Financial Services Credit Operations|2026-03-12|3.7.0|
|Financial Services Credit Operations|2026-03-12|3.7.0|
|Financial Services Credit Operations|2026-03-12|3.7.0|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Document Management|2022-02-03|1.3.1|
|Financial Services Know Your Customer|2026-03-12|2.5.0|
|Financial Services Know Your Customer|2026-03-12|2.5.0|
|Financial Services Know Your Customer|2026-03-12|2.5.0|
|Financial Services Operations AI agent collection|2026-08-07|4.3.1|
|Financial Services Operations AI agent collection|2026-08-07|4.3.1|
|Financial Services Operations AI agent collection|2026-08-07|4.3.1|
|Financial Services Operations Core|2026-08-07|12.4.2|
|Financial Services Operations Core|2026-08-07|12.4.2|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with FRISS|2026-03-12|1.3.0|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Guidewire|2024-05-09|1.0.1|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Jack Henry jXchange|2025-07-31|1.2.0|
|Financial Services Operations Integration with Mastercard|2025-12-11|2.0.0|
|Financial Services Operations Integration with Mastercard|2025-12-11|2.0.0|
|Financial Services Operations Integration with Mastercard|2025-12-11|2.0.0|
|Financial Services Operations Integration with Mastercard|2025-12-11|2.0.0|
|Financial Services Operations Integration with Mastercard|2025-12-11|2.0.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Socure|2026-03-12|1.2.0|
|Financial Services Operations Integration with Visa|2025-12-11|3.4.0|
|Financial Services Operations Integration with Visa|2025-12-11|3.4.0|
|Financial Services Operations Integration with Visa|2025-12-11|3.4.0|
|Financial Services Operations Integration with Visa|2025-12-11|3.4.0|
|Financial Services Payment Operations|2026-03-12|2.6.0|
|Financial Services Payment Operations|2026-03-12|2.6.0|
|Financial Services Payment Operations|2026-03-12|2.6.0|
|Financial Services Personal Deposit Operations|2026-03-12|3.6.0|
|Financial Services Personal Deposit Operations|2026-03-12|3.6.0|
|Financial Services Personal Deposit Operations|2026-03-12|3.6.0|
|Financial Services Personal Loan Operations|2026-03-12|3.6.0|
|Financial Services Personal Loan Operations|2026-03-12|3.6.0|
|Financial Services Personal Loan Operations|2026-03-12|3.6.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Remote Tables|2026-03-12|1.5.0|
|Financial Services Treasury Operations|2026-03-12|3.6.0|
|Financial Services Treasury Operations|2026-03-12|3.6.0|
|Financial Services Treasury Operations|2026-03-12|3.6.0|
|Financials Core|2026-10-08|6.2.15|
|Firewall Audits and Reporting|2025-12-11|1.8.0|
|First Advantage Spoke|2025-11-06|1.8.0|
|Flow Designer - Designer|2026-08-07|29.5.2|
|Flow Designer GenAI|2026-09-10|30.1.4|
|Flow Diagramming|2026-08-07|29.1.1|
|Flow Execution Analysis|2026-06-16|29.2.8|
|Flow Generation|2026-08-07|29.4.4|
|Flow Summarization|2026-08-07|29.4.4|
|Flow Template Builder|2023-05-04|1.0.9|
|Flow Templates for Access Management|2023-04-06|1.0.4|
|Flow Templates for Cloud Services|2023-01-12|1.2.3|
|Flow Templates for CRM|2023-04-06|1.0.3|
|Flow Templates for DevOps|2023-04-06|1.1.3|
|Flow Templates for Document Management|2023-04-06|1.1.10|
|Flow Templates for HR Management|2023-04-06|1.4.4|
|Flow Templates for IntegrationHub Enterprise|2023-04-06|1.0.2|
|Flow Templates for Notifications|2024-06-06|1.2.4|
|Flow Templates for Service Desk|2023-04-06|1.0.3|
|Flow troubleshooting agent|2026-09-10|1.0.12|
|Forecast planning analysis|2025-12-11|21.1.0|
|Form data collector|2026-08-07|2.3.1|
|Form data collector|2026-08-07|2.3.1|
|Form data collector|2026-08-07|2.3.1|
|Formula Builder|2026-03-12|29.1.1|
|Formula builder connected|2026-09-10|23.0.2|
|Fortify Application Vulnerability Integration|2025-09-10|2.7.1|
|Foundation Data Sync|2026-08-07|2.2.25|
|Foundation Data Sync for Consumers|2026-08-07|2.2.25|
|Foundation Data Sync for Providers|2026-08-07|2.2.25|
|FRISS Spoke|2026-03-12|1.1.1|
|FSM - Advanced|2026-11-05|2.2.1|
|FSM - Foundation|2026-11-05|2.2.1|
|FSM Scheduling AI Agent Collection|2026-09-10|2.0.4|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Advanced|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Foundation|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO - Prime|2026-04-09|1.0.0|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|FSO Process Mining Content Pack|2025-07-31|1.8.2|
|Gantt UI Builder Component|2026-09-10|26.1.4|
|GC Dashboard|2025-12-11|2.0.5|
|Generative AI Controller|2026-11-19|15.3.0|
|Geo Map component|2025-07-31|1.2.0|
|Gifts and Entertainment Compliance|2025-12-11|1.3.0|
|Github Application Vulnerability Integration|2025-12-11|2.3.1|
|GitHub Spoke|2026-01-20|3.5.1|
|GitLab Spoke|2025-11-06|2.4.0|
|Gmail Spoke|2025-12-11|1.3.3|
|Goal Framework|2026-11-05|4.17.0|
|Goal Framework for SPM|2026-11-19|2.13.1|
|Google Calendar Spoke|2025-09-10|2.6.0|
|Google Chat Spoke|2025-09-10|1.2.0|
|Google Cloud Datastore Spoke|2023-09-07|1.0.3|
|Google Cloud DNS Spoke|2022-09-01|1.0.2|
|Google Cloud Functions Spoke|2025-06-05|1.0.3|
|Google Cloud Load Balancer Spoke|2023-09-07|1.0.2|
|Google Cloud Pub Sub Spoke|2024-09-10|1.0.4|
|Google Cloud SQL Spoke|2023-09-07|1.0.2|
|Google Cloud Storage Spoke|2025-12-11|1.1.1|
|Google Cloud Translator Service Spoke|2025-05-01|3.2.6|
|Google Cloud Virtual Network Spoke|2023-09-07|1.0.5|
|Google Cloud VPC Access Spoke|2022-09-01|1.0.1|
|Google Compute Engine Spoke|2024-09-10|1.0.5|
|Google Directory Spoke|2024-10-03|1.5.2|
|Google Docs Spoke|2025-09-10|1.3.0|
|Google Drive Spoke|2025-09-10|2.3.0|
|Google Gemini Spoke|2026-11-05|1.6.3|
|Google Identity And Access Spoke|2022-09-01|1.1.1|
|Google Meet Spoke|2025-11-06|1.2.1|
|Google Persistent Disk Spoke|2022-09-01|1.0.2|
|Google Sheets Spoke|2023-09-20|1.0.7|
|Google Tasks Spoke|2025-09-10|1.4.0|
|GoTo Spoke|2021-08-19|2.0.1|
|GovNotify Spoke|2025-09-10|1.2.0|
|GRC Case Management Core|2026-09-10|23.0.2|
|GRC Change Management Core|2026-09-10|23.0.3|
|GRC Common GenAI|2026-10-08|23.1.3|
|GRC Compliance Case Management Advanced|2024-06-06|18.1.1|
|GRC Compliance Case Management Full Access|2024-06-06|18.1.1|
|GRC Employee User|2024-08-01|19.0.1|
|GRC Feature roles|2026-09-10|23.0.3|
|GRC integration with Thomson Reuters Regulatory Intelligence|2025-12-11|21.1.0|
|GRC Privacy Case Management Integration with RadarFirst|2025-12-11|21.1.0|
|GRC Shared GenAI|2026-10-08|23.1.1|
|GRC: Advanced Audit|2026-09-10|23.0.2|
|GRC: Advanced Core|2026-09-10|23.0.3|
|GRC: Advanced Dashboards|2025-12-11|21.1.1|
|GRC: Advanced Risk|2026-10-08|23.1.2|
|GRC: Advanced Risk Assessment|2026-09-10|23.0.3|
|GRC: Approver Configurator|2026-09-10|23.0.5|
|GRC: Audit Management|2026-09-10|23.0.2|
|GRC: Audit Management Workspace|2026-09-10|23.0.1|
|GRC: Business Continuity Management - Core|2026-10-08|12.1.1|
|GRC: Business Continuity Management User - Lite|2026-06-16|11.0.0|
|GRC: Business Continuity Planning|2026-10-08|12.1.2|
|GRC: Business Impact Analysis|2026-10-08|12.1.3|
|GRC: Business User - Lite|2024-02-01|18.0.0|
|GRC: Common Dashboard Elements|2024-06-06|18.1.4|
|GRC: Common Workspace Elements|2026-10-08|23.1.4|
|GRC: Compliance Assessment|2026-09-10|23.0.2|
|GRC: Compliance Case Management|2026-09-10|23.0.2|
|GRC: Compliance Management Workspace|2026-09-10|23.0.5|
|GRC: Compliance UCF|2026-09-10|23.0.3|
|GRC: Composite Entity|2026-06-16|22.3.4|
|GRC: Continuous Authorization and Monitoring|2026-09-10|23.0.3|
|GRC: Continuous Authorization and Monitoring Advanced|2025-12-11|21.1.1|
|GRC: Continuous Authorization and Monitoring Workspace|2026-09-10|23.0.1|
|GRC: Crisis Management|2026-10-08|12.1.2|
|GRC: Crisis Management integration with Everbridge Notifications|2026-10-08|12.1.2|
|GRC: Crisis Map|2026-10-08|12.1.1|
|GRC: Cyber Risk Institute \(CRI\) Profile Accelerator|2025-12-11|21.1.0|
|GRC: Cybersecurity Controls Accelerator|2024-06-06|18.1.0|
|GRC: Entity Based Access|2026-09-10|23.0.2|
|GRC: Financial Services Controls Accelerator|2026-03-12|22.0.1|
|GRC: integrations with third-party content|2024-06-06|18.1.0|
|GRC: Management Reporting|2024-06-06|18.1.0|
|GRC: Metrics|2026-10-08|23.1.2|
|GRC: Mobile|2024-02-01|18.0.0|
|GRC: Model Risk Management|2026-09-10|23.0.5|
|GRC: NIST CSF Use Case Accelerator|2025-12-11|21.1.0|
|GRC: Operational Resilience|2026-09-10|23.0.9|
|GRC: Performance Analytics Premium Integration|2024-11-07|19.1.0|
|GRC: Policy and Compliance integrator|2025-12-11|21.1.0|
|GRC: Policy and Compliance Management|2026-09-10|23.0.2|
|GRC: Predictive Intelligence|2025-12-11|21.1.0|
|GRC: Privacy Case Management|2026-09-10|23.0.2|
|GRC: Privacy Lite User|2024-08-01|19.0.0|
|GRC: Privacy Management|2026-09-10|23.0.1|
|GRC: Profiles|2026-10-08|23.1.2|
|GRC: Regulatory Change Management|2026-09-10|23.0.3|
|GRC: Regulatory Change Management integration with RSS Feeds|2025-12-11|21.1.0|
|GRC: Risk Heatmap|2026-06-16|22.3.2|
|GRC: Risk Management|2026-09-10|23.0.3|
|GRC: Risk Management Workspace|2026-10-08|23.1.0|
|GRC: Risk Shared Common Components|2026-09-10|23.0.5|
|GRC: SIG Questionnaire Integration|2025-12-11|21.1.0|
|GRC: SOX Content Pack|2025-12-11|21.1.0|
|GRC: taxonomy management|2026-09-10|23.0.2|
|GRC: Technology Controls Monitoring Accelerator|2025-12-11|21.1.0|
|GRC: Vendor Portal|2026-09-10|23.0.5|
|GRC: Vendor Risk Management Workspace|2026-09-10|23.0.5|
|GRC: Virtual Agent|2024-11-07|19.1.0|
|GRC: Workbench|2025-12-11|21.1.0|
|Group Life Servicing|2026-03-12|2.5.0|
|Group Life Servicing|2026-03-12|2.5.0|
|Group Life Servicing|2026-03-12|2.5.0|
|Group Life Underwriting|2026-03-12|2.5.0|
|Group Life Underwriting|2026-03-12|2.5.0|
|Group Life Underwriting|2026-03-12|2.5.0|
|Group-Action Framework|2026-10-08|8.1.0|
|Guidance|2026-09-10|45.0.2|
|Guidance|2026-09-10|45.0.2|
|Guided Decisions|2025-12-11|38.0.2|
|Guided Decisions|2025-12-11|38.0.2|
|Guided Decisions|2025-12-11|38.0.2|
|Guided Decisions Experience|2025-12-11|39.0.2|
|Guided Decisions Experience|2025-12-11|39.0.2|
|Guided Decisions Experience|2025-12-11|39.0.2|
|Guided Self-Service in Employee Center|2025-12-11|3.2.2|
|Guidewire Spoke|2026-03-12|1.3.0|
|Hardware Asset Management|2026-09-10|16.0.1|
|Hardware Asset Management - Advanced|2026-11-19|1.1.1|
|Hardware Asset Management - Prime|2026-11-19|1.1.1|
|Hardware Asset Management for DaaS|2026-03-12|12.1.1|
|Hardware Asset Management for TNI|2025-11-06|13.0.0|
|Hardware Asset Management for Zero Touch Mobility|2025-01-30|12.0.0|
|HCLS - Advanced|2026-09-10|3.2.0|
|HCLS - Advanced|2026-09-10|3.2.0|
|HCLS - Advanced|2026-09-10|3.2.0|
|HCLS - Foundation|2026-09-10|3.1.0|
|HCLS - Foundation|2026-09-10|3.1.0|
|HCLS - Foundation|2026-09-10|3.1.0|
|HCLS - Prime|2026-09-10|3.1.0|
|HCLS - Prime|2026-09-10|3.1.0|
|HCLS - Prime|2026-09-10|3.1.0|
|Header App Shell|2023-06-01|23.0.0|
|Health and Safety - Advanced|2026-10-08|1.0.9|
|Health and Safety - Foundation|2026-10-08|1.0.9|
|Health and Safety - Prime|2026-10-08|1.0.9|
|Health and Safety Case Management|2026-09-10|6.4.1|
|Health and Safety Case Management|2026-09-10|6.4.1|
|Health and Safety Components|2026-10-08|12.2.2|
|Health and Safety Contractor Management|2026-08-07|5.3.1|
|Health and Safety Core|2026-10-08|13.5.0|
|Health and Safety Incident Management|2026-10-08|13.3.3|
|Health and Safety Incident Management PA Content Pack|2026-09-10|10.1.2|
|Health and Safety Incident Management PA Content Pack|2026-09-10|10.1.2|
|Health and Safety Risk Management|2026-08-07|9.3.1|
|Health and Safety Testing|2025-07-31|1.27.0|
|Health dashboard for AI Control Tower|2025-12-12|3.0.11|
|Health Log Analytics|2025-12-11|38.0.17|
|Healthcare and Life Sciences Service Management Core|2026-03-12|11.3.0|
|Healthcare and Life Sciences Service Management Core|2026-03-12|11.3.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Computerized Maintenance Management System|2024-05-09|7.0.0|
|Healthcare Operations Core|2026-03-12|2.3.0|
|Healthcare Operations Core|2026-03-12|2.3.0|
|Healthcare Professional Data Model|2025-12-11|1.3.0|
|Hiring Connector|2025-12-11|7.0.0|
|Hiring Connector|2025-12-11|7.0.0|
|Hiring Connector|2025-12-11|7.0.0|
|Hiring Core|2026-07-09|5.4.1|
|Hiring tab|2026-07-09|8.0.1|
|Homepage deprecation help tool|2024-11-07|2.0.2|
|HR Flow Wizards|2022-05-05|1.1.0|
|HR License meter|2026-06-16|1.1.6|
|HR Multi Instance Integration Base|2025-07-31|2.0.0|
|HR Multi Instance Integration for Consumer|2025-07-31|2.0.0|
|HR Multi Instance Integration for Provider|2025-07-31|2.0.0|
|HR Service Delivery Advanced Integration with Oracle HCM|2025-12-11|1.3.0|
|HR Service Delivery Advanced Integration with Workday|2025-12-11|2.2.6|
|HR Service Delivery for Healthcare|2025-05-01|1.0.4|
|HR Service Delivery for Microsoft 365|2025-12-11|3.8.0|
|HR Service Delivery for mobile|2025-12-11|21.2.9|
|HR Service Delivery Integration with Cornerstone OnDemand|2025-12-11|1.2.0|
|HR Service Delivery integration with Oracle HCM|2024-11-07|1.0.10|
|HR Service Delivery Integration with Ultimate Kronos Group|2024-06-06|2.0.6|
|HR Service Delivery Integration with Workday|2025-12-11|3.4.11|
|HR Service Delivery NLU Model for Virtual Agent Conversations|2023-11-02|22.2.0|
|HR Service Delivery Portal UI Components|2024-05-09|1.0.5|
|HR Service Delivery Virtual Agent Conversations|2025-05-01|24.2.8|
|HR Success Dashboard indicators|2025-05-01|1.0.15|
|HR taxonomy|2022-12-01|1.2.1|
|HR Voice AI Agents|2026-10-08|2.4.1|
|HRSD - Advanced|2026-10-08|2.3.1|
|HRSD - Foundation|2026-10-08|2.3.1|
|HRSD - Prime|2026-10-08|2.3.1|
|HRSD Process Mining Content Pack|2026-03-12|6.0.3|
|Human Resources Service Delivery Integration with Workday Learning|2025-07-31|1.4.0|
|Human Resources: Service Portal|2026-11-19|44.4.4|
|IBM License Compliance for Software Asset Management|2026-03-12|6.0.7|
|IBM QRadar Integration for Security Operations|2024-11-07|10.3.7|
|IBM watsonx Spoke|2025-01-30|1.0.4|
|ICW - Foundation|2026-05-05|1.0.3|
|ICW Core|2026-05-05|1.0.4|
|Idea Manager Dashboard|2025-12-11|2.2.0|
|iManage Spoke|2026-01-20|1.1.6|
|Impact|2026-10-08|12.0.7|
|Impact Common|2026-10-08|12.0.3|
|Impact Common|2026-10-08|12.0.3|
|Impact Content|2026-10-08|12.0.3|
|Impact Content|2026-10-08|12.0.3|
|Impact Health Content|2026-10-08|7.0.3|
|Impact Value Management - App Engine|2026-10-08|3.0.1|
|Impact Value Management - App Engine|2026-10-08|3.0.1|
|Impact Value Management - Customer Service Management|2026-10-08|3.0.4|
|Impact Value Management - Enterprise Architecture|2026-10-08|3.0.1|
|Impact Value Management - Enterprise Architecture|2026-10-08|3.0.1|
|Impact Value Management - Governance, Risk, and Compliance|2026-10-08|4.0.1|
|Impact Value Management - Governance, Risk, and Compliance|2026-10-08|4.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HAM|2025-12-11|3.0.1|
|Impact Value Management - HR Service Delivery|2026-10-08|5.0.1|
|Impact Value Management - IT Asset Management|2026-10-08|2.0.2|
|Impact Value Management - IT Operations Management|2026-10-08|4.0.3|
|Impact Value Management - IT Service Management|2026-10-08|6.0.2|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - SAM|2025-12-11|3.0.1|
|Impact Value Management - Security Operations|2026-10-08|4.0.4|
|Impact Value Management - Security Operations|2026-10-08|4.0.4|
|Impact Value Management - Strategic Portfolio Management|2026-10-08|4.0.3|
|Impact Value Management - Strategic Portfolio Management|2026-10-08|4.0.3|
|Incident Communications Management for Service Operations Workspace|2026-09-10|9.4.2|
|Incident Management for Field Service|2025-01-02|1.1.1|
|Incident Management for Service Operations Workspace|2026-09-10|9.4.2|
|Individual Life Claims|2026-03-12|1.4.0|
|Individual Life Claims|2026-03-12|1.4.0|
|Individual Life Claims|2026-03-12|1.4.0|
|Individual Life Servicing|2026-03-12|2.5.0|
|Individual Life Servicing|2026-03-12|2.5.0|
|Individual Life Servicing|2026-03-12|2.5.0|
|Individual Life Underwriting|2026-03-12|2.5.0|
|Individual Life Underwriting|2026-03-12|2.5.0|
|Individual Life Underwriting|2026-03-12|2.5.0|
|Indoor Mapping|2026-06-16|1.16.8|
|Indoor Mapping Component|2026-06-16|1.6.1|
|Indoor Mapping for Assets|2025-10-16|1.0.2|
|Indoor Mapping Service|2025-12-11|1.0.8|
|Industrial Process Manager|2026-09-10|4.2.5|
|Industrial Workspace Common|2026-09-10|4.2.4|
|Industrial Workspace Common|2026-09-10|4.2.4|
|Industry Core|2022-12-01|1.0.9|
|Infoblox Spoke|2024-03-20|2.0.4|
|Insights Clustering Utils|2026-11-05|3.5.1|
|Instance Security Center: NLU|2022-09-01|3.0.1|
|Instance Security Center: NLU|2022-09-01|3.0.1|
|Instance Security Center: NLU|2022-09-01|3.0.1|
|Instance Security Center: NLU|2022-09-01|3.0.1|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Instance Security Center: Virtual Agent|2022-02-03|3.0.0|
|Insurance claims|2026-03-12|1.2.2|
|Insurance claims|2026-03-12|1.2.2|
|Insurance claims|2026-03-12|1.2.2|
|Insurance Claims Core|2026-08-07|3.6.2|
|Insurance Claims Core|2026-08-07|3.6.2|
|Insurance Claims Core|2026-08-07|3.6.2|
|Insurance Claims Core|2026-08-07|3.6.2|
|Insurance Claims Core|2026-08-07|3.6.2|
|Insurance Claims Core|2026-08-07|3.6.2|
|Insurance Special Investigations|2026-03-12|2.5.0|
|Insurance Special Investigations|2026-03-12|2.5.0|
|Insurance Special Investigations|2026-03-12|2.5.0|
|Integrated Risk Management Advanced|2026-10-08|23.1.1|
|Integrated Risk Management Enterprise|2026-09-10|23.0.2|
|Integrated Risk Management Foundation|2026-10-08|23.1.1|
|Integrated Risk Management Prime|2026-10-08|23.1.1|
|Integrated Risk Management Professional|2026-09-10|23.0.2|
|Integrated Risk Management Standard|2026-09-10|23.0.2|
|Integration Commons for CMDB|2026-09-10|2.26.0|
|Integration Hub Usage Dashboards|2025-07-31|3.0.0|
|IntegrationHub Enterprise Flow Wizards|2021-08-19|1.0.0|
|IntegrationHub ETL|2025-12-11|3.3.6|
|Intelligent Approvals|2026-11-05|3.2.2|
|Intelligent Servicing for Fraud|2026-03-12|2.6.0|
|Intelligent Servicing for Fraud|2026-03-12|2.6.0|
|Intelligent Servicing for Fraud|2026-03-12|2.6.0|
|Intelligent Task Recommendations|2026-03-12|29.0.7|
|Intent Discovery|2026-05-05|3.3.8|
|Interaction Management for Service Operations Workspace|2026-09-10|9.4.2|
|Interceptor UI for Service Operations Workspace|2026-09-10|9.4.2|
|Interview management|2026-07-09|4.0.2|
|Inventory Number Management|2025-07-31|5.0.0|
|Inventory Number Management|2025-07-31|5.0.0|
|Inventory Number Management|2025-07-31|5.0.0|
|Inventory Tracker App Template|2025-12-11|28.2.1|
|Investigation Framework|2026-09-10|9.4.2|
|Investment Funding|2026-09-10|1.1.3|
|Invicti Application Vulnerability Integration|2024-11-07|1.2.1|
|Invoice Case Management|2026-09-10|13.2.4|
|Invoice Case Self-Service|2026-09-10|1.7.0|
|Invoice Case Self-Service|2026-09-10|1.7.0|
|Invoice Case Self-Service|2026-09-10|1.7.0|
|Invoice Case Self-Service|2026-09-10|1.7.0|
|Invoice Case Self-Service|2026-09-10|1.7.0|
|Invoice Self-Service|2026-09-10|1.5.0|
|Invoice Self-Service|2026-09-10|1.5.0|
|Invoice Self-Service|2026-09-10|1.5.0|
|Invoice Self-Service|2026-09-10|1.5.0|
|Invoice Self-Service|2026-09-10|1.5.0|
|IRM Compliance GenAI|2026-10-08|23.1.0|
|IRM Risk GenAI|2026-10-08|23.1.1|
|ISA Equipment Model|2026-09-10|4.1.1|
|ISA Equipment Model|2026-09-10|4.1.1|
|Issue Auto Resolution for HR|2024-06-06|4.0.3|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Discovery for OT Networks|2025-05-01|2.0.5|
|IT Service Management|2026-10-08|3.4.0|
|IT Service Management Advanced|2026-10-08|3.4.0|
|IT Service Management AI agent collection|2026-11-19|12.1.1|
|IT Service Management AI voice agent collection|2026-06-16|1.4.0|
|IT Service Management for Microsoft 365|2025-12-11|2.11.1|
|ITAM Common for DaaS|2026-03-12|11.2.1|
|ITAM common hub|2025-12-11|1.1.0|
|ITAM Health Check application|2026-03-12|3.0.5|
|ITOM - Advanced|2026-10-08|1.1.7|
|ITOM - Prime|2026-11-05|1.2.6|
|ITOM AI Agents For Service Mapping|2026-10-08|1.4.3|
|ITOM AIOPS Config Center|2026-03-12|27.2.3|
|ITOM Cloud Services Core|2026-08-07|4.3.0|
|ITOM Guided Setup - New|2025-12-11|27.2.1|
|ITOM Infra Services Workspace|2026-07-09|2.0.3|
|ITOM Line chart|2026-03-12|27.1.1|
|ITOM Mobile Agent|2025-05-01|1.0.0|
|ITOM Telemetry Ingest|2025-12-11|1.0.0|
|ITSM - Advanced|2026-11-19|2.4.4|
|ITSM - Foundation|2026-11-19|2.4.4|
|ITSM - Prime|2026-11-19|2.4.4|
|ITSM Admin Experience|2026-10-08|3.4.0|
|ITSM Admin Experience Components|2026-10-08|3.4.0|
|ITSM Advanced Admin Experience|2026-10-08|3.4.0|
|ITSM Autonomous Workforce|2026-11-19|1.3.3|
|ITSM Change Admin Experience|2026-10-08|1.3.1|
|ITSM Common Catalog Content|2026-07-09|3.1.0|
|ITSM Employee Experience|2026-10-08|3.4.0|
|ITSM Enterprise UI Components|2025-12-11|3.5.0|
|ITSM Fulfiller Experience|2026-10-08|3.4.0|
|ITSM L1 AI Specialist|2026-11-19|1.3.4|
|ITSM MCP Server|2026-11-05|3.3.4|
|ITSM Mobile Agent|2025-12-11|10.2.0|
|ITSM NLU Model for Virtual Agent Conversations|2025-05-01|8.2.0|
|ITSM Process Mining Content Pack|2026-03-12|2.0.0|
|ITSM Virtual Agent Conversations|2026-10-08|9.3.6|
|Jack Henry jXchange Spoke|2025-07-31|2.1.0|
|Jamf Spoke|2025-12-11|1.2.1|
|Jenkins Spoke|2025-09-10|2.3.0|
|Jenkins v2 Spoke|2023-02-02|1.2.0|
|Jira Service Management Spoke|2025-10-16|1.2.0|
|Jira Spoke|2026-04-09|6.0.1|
|Journey Accelerator|2026-06-16|6.10.0|
|Journey designer|2026-08-07|7.6.5|
|Kanban board component|2026-02-05|26.0.1|
|Kanban Components|2026-03-12|1.2.0|
|Keyboard Shortcuts AI Skills|2026-08-07|1.0.4|
|KnowBe4 Integration for SecOps|2024-12-05|2.3.3|
|Knowledge API|2026-03-12|29.0.1|
|Knowledge Capabilities in UI Builder|2026-10-08|32.7.5|
|Knowledge Center|2026-11-05|32.8.4|
|Knowledge Graph|2026-11-19|8.4.3|
|Knowledge Graph Affinity Signals|2026-09-10|1.0.1|
|KPI Composer|2025-12-11|4.3.1|
|KPI Framework|2026-09-10|7.0.0|
|Kubernetes Spoke|2025-09-10|1.3.0|
|Kubernetes Visibility Agent|2025-12-11|3.13.0|
|Lead Management Application|2025-12-11|5.0.0|
|Lead Management Data Model|2025-12-11|5.0.1|
|Lead-to-Cash Process Management|2025-12-11|2.2.2|
|Leader Hub|2026-03-12|1.5.0|
|LEAP|2026-10-08|4.4.0|
|Learning|2026-06-16|5.7.0|
|Learning Core|2026-06-16|9.10.0|
|Legal and Contracts Common Utilities|2026-10-08|1.2.4|
|Legal Conflict of Interest|2025-12-11|4.7.0|
|Legal Content Review|2025-12-11|1.3.0|
|Legal Counsel Center|2026-08-07|2.4.0|
|Legal Mobile|2025-12-11|5.6.0|
|Legal Practice Apps Core|2023-02-02|1.0.2|
|Legal Request Management|2026-09-10|10.3.4|
|Legal Service Delivery - Prime|2026-10-08|1.0.18|
|Legal Simple Compliance|2025-12-11|1.1.0|
|Legal Simple Intellectual Property|2025-12-11|1.6.0|
|Legal Simple Privacy|2025-12-11|1.2.5|
|Legal Stock Preclearance|2025-12-11|4.9.0|
|Legal Tracker Spoke|2025-01-30|1.0.4|
|Legal Virtual Agent Conversations|2023-05-04|1.3.2|
|Licensing Engine|2026-11-05|6.6.1|
|List AI Experience|2026-10-08|3.1.6|
|Live CI View|2023-05-04|19.1.2|
|Localization Workspace|2025-05-01|1.0.6|
|Log Export Service|2025-05-01|3.2.0|
|Looker Spoke|2025-01-30|1.0.2|
|Lucidchart Diagramming Spoke|2024-01-04|1.1.1|
|Lucidchart Integration|2025-01-30|2.4.1|
|Magnit Spoke|2023-09-07|1.2.1|
|Major Incident Management for Service Operations Workspace|2026-09-10|9.4.2|
|Major Issue Management|2026-09-10|4.2.1|
|Major Security Incident Management|2026-01-20|3.5.1|
|Manage Invoice Operations|2026-09-10|1.3.0|
|Manage Order Operations|2026-09-10|2.2.0|
|Manage Skills Configurable Page|2025-01-30|1.1.12|
|Manager Hub|2026-06-16|4.9.1|
|Manufacturing Commercial Operations Advanced|2026-10-08|4.0.0|
|Manufacturing Commercial Operations AI agents collection|2026-10-08|5.1.0|
|Manufacturing Commercial Operations Foundation|2026-10-08|4.0.0|
|Manufacturing Commercial Operations Prime|2026-10-08|4.0.0|
|Manufacturing Core|2025-12-11|2.3.3|
|Manufacturing Core|2025-12-11|2.3.3|
|Manufacturing Core|2025-12-11|2.3.3|
|Manufacturing Core|2025-12-11|2.3.3|
|Manufacturing Dealer Management|2025-12-11|2.3.2|
|Manufacturing Dealer Management|2025-12-11|2.3.2|
|Manufacturing Dealer Management|2025-12-11|2.3.2|
|Manufacturing Labor Common|2025-12-11|1.3.1|
|Manufacturing Labor Common|2025-12-11|1.3.1|
|Manufacturing Labor Common|2025-12-11|1.3.1|
|Manufacturing Labor Common|2025-12-11|1.3.1|
|Manufacturing Recall Claim Management|2025-12-11|1.3.3|
|Manufacturing Recall Claim Management|2025-12-11|1.3.3|
|Manufacturing Recall Claim Management|2025-12-11|1.3.3|
|Manufacturing Recall Claim Management Advanced|2025-12-11|1.1.1|
|Manufacturing Recall Claim Management Advanced|2025-12-11|1.1.1|
|Manufacturing Recall Claim Management Advanced|2025-12-11|1.1.1|
|Manufacturing Repair Claim Management|2025-12-11|1.3.3|
|Manufacturing Repair Claim Management|2025-12-11|1.3.3|
|Manufacturing Repair Claim Management|2025-12-11|1.3.3|
|Manufacturing Repair Claim Management Advanced|2025-12-11|1.3.1|
|Manufacturing Repair Claim Management Advanced|2025-12-11|1.3.1|
|Manufacturing Repair Claim Management Advanced|2025-12-11|1.3.1|
|Manufacturing Sales Promotion Claim Management|2025-12-11|2.3.1|
|Manufacturing Sales Promotion Claim Management|2025-12-11|2.3.1|
|Manufacturing Sales Promotion Claim Management|2025-12-11|2.3.1|
|Manufacturing Sales Promotion Management|2025-12-11|2.3.4|
|Manufacturing Sales Promotion Management|2025-12-11|2.3.4|
|Manufacturing Sales Promotion Management|2025-12-11|2.3.4|
|Manufacturing Sales Promotion Management Advanced|2025-12-11|1.3.1|
|Manufacturing Sales Promotion Management Advanced|2025-12-11|1.3.1|
|Manufacturing Sales Promotion Management Advanced|2025-12-11|1.3.1|
|Map Integrations for Field Service|2026-03-12|29.0.8|
|Marketplace Core|2026-03-12|30.0.1|
|Mastercard Spoke|2025-12-11|4.0.1|
|Matrix report|2025-07-31|21.0.1|
|McAfee ePO Integration for Security Operations|2025-12-11|10.6.0|
|MCP for Strategic Portfolio Management|2026-10-08|1.5.0|
|Meeting CAB|2026-09-10|9.4.2|
|Meeting Extensions for Microsoft Teams|2025-12-11|1.8.0|
|Meeting Watcher - UI Builder Data Resource|2026-09-10|9.4.2|
|Mentoring|2026-08-07|2.4.3|
|Metadata Search|2026-09-10|1.2.1|
|Metric data table|2026-08-07|22.5.0|
|Metric Intelligence|2025-12-11|2.7.11|
|Metric Rules|2024-06-06|1.1.4|
|Metrics and CI Actions Framework|2026-09-10|9.4.2|
|Microsoft 365 for ServiceNow Reporting|2026-09-10|23.0.2|
|Microsoft Active Directory v2 Spoke|2025-10-16|2.5.1|
|Microsoft Azure AI Speech Spoke|2025-06-05|1.0.1|
|Microsoft Azure AI Spoke|2025-01-30|1.0.3|
|Microsoft Azure Application Insights Spoke|2024-11-07|2.0.0|
|Microsoft Azure Artifacts Spoke|2024-11-07|1.1.0|
|Microsoft Azure Automation Spoke|2024-11-07|2.0.0|
|Microsoft Azure Blob Storage Spoke|2024-11-07|2.0.0|
|Microsoft Azure Cosmos DB Spoke|2024-11-07|2.0.0|
|Microsoft Azure DevOps Boards Spoke|2025-09-10|3.1.0|
|Microsoft Azure DevOps Integration for Agile Development|2025-12-11|1.7.0|
|Microsoft Azure DevOps Integrations Common|2025-12-11|1.9.0|
|Microsoft Azure DevOps Pipelines Spoke|2023-08-03|1.0.0|
|Microsoft Azure Managed Storage Spoke|2024-11-07|2.0.1|
|Microsoft Azure Notification Hub Spoke|2024-11-07|2.0.0|
|Microsoft Azure OEM Translator Service Spoke|2025-07-10|4.0.2|
|Microsoft Azure OpenAI Generative AI Spoke|2026-10-08|3.13.0|
|Microsoft Azure RBAC Spoke|2025-09-10|1.0.2|
|Microsoft Azure Resource Management Spoke|2024-11-07|2.0.0|
|Microsoft Azure Sentinel Incident Ingestion Integration For Security Operations|2026-05-05|11.2.3|
|Microsoft Azure SQL Database Spoke|2024-11-07|2.0.0|
|Microsoft Azure Traffic Manager Spoke|2024-11-07|2.0.0|
|Microsoft Azure Virtual Machine Spoke|2024-11-07|2.0.0|
|Microsoft Azure Virtual Network Spoke|2024-11-07|2.0.0|
|Microsoft Defender for Cloud Integration for Security Operations|2025-12-11|2.8.0|
|Microsoft Defender for Office365 Integration for SecOps|2024-12-05|2.3.4|
|Microsoft Dynamics 365 for Finance and Operations Spoke|2026-01-20|2.4.3|
|Microsoft Dynamics 365 Spoke|2025-07-31|1.1.0|
|Microsoft Dynamics CRM Spoke|2025-11-06|1.9.0|
|Microsoft Endpoint Configuration Manager for Investigation|2026-09-10|9.4.2|
|Microsoft Endpoint Configuration Manager Spoke|2025-06-05|1.8.1|
|Microsoft Entra ID Integration for Password Reset|2025-01-30|3.0.3|
|Microsoft Entra ID Spoke|2025-12-11|4.7.3|
|Microsoft Exchange Online for Security Operations|2026-01-20|10.7.2|
|Microsoft Exchange Online Spoke|2025-11-06|3.12.0|
|Microsoft Exchange Server Spoke|2025-11-06|2.5.1|
|Microsoft Graph Security API Alert Ingestion Integration For Security Operations|2026-07-09|10.5.5|
|Microsoft Integrations - Core|2025-12-11|5.8.1|
|Microsoft Intune Spoke|2025-11-06|1.2.0|
|Microsoft Office add-in|2026-06-16|22.3.0|
|Microsoft OneDrive Spoke|2025-11-06|2.8.1|
|Microsoft Outlook Add-In for Legal Service Delivery|2025-12-11|1.5.0|
|Microsoft Security Response Center Spoke|2025-09-10|1.3.0|
|Microsoft SharePoint File Explorer Connector for Security Incident Response integration|2025-12-11|1.3.0|
|Microsoft SharePoint Online Spoke|2025-09-10|2.10.0|
|Microsoft Teams Chat Connector for Security Incident Management|2025-10-16|1.2.30|
|Microsoft Teams Communications Spoke|2025-12-11|1.5.0|
|Microsoft Teams Graph Spoke|2026-02-05|4.4.1|
|Microsoft Word Add-in for ServiceNow Contracts|2025-12-11|1.6.7|
|MID Admin Workspace|2026-07-09|2.0.1|
|MID Guardian|2025-12-11|1.0.4|
|MID Server Infrastructure|2026-07-09|2.0.1|
|MIF Customer Instance|2026-08-07|4.1.3|
|Migration Utility for Service Operations Workspace|2025-05-01|2.3.1|
|Milestones|2026-11-19|2.9.2|
|Miro Spoke|2025-12-11|3.3.1|
|MISP integration for Security Operations|2026-02-05|1.4.4|
|Mitigation Controls Monitoring|2025-12-11|4.1.4|
|Mobile App Builder|2025-07-31|27.11.0|
|Mobile App Builder API|2025-07-31|27.11.0|
|Mobile Builder AI|2026-07-09|27.6.0|
|Mobile Card Builder|2025-07-31|26.12.0|
|Mobile Publishing|2025-12-11|24.0.0|
|Mobile SDK|2025-03-12|2.2.0|
|Mobile Time Sheets|2025-12-11|2.3.0|
|Model Context Protocol Client|2026-10-08|2.4.5|
|Model Context Protocol Server|2026-11-05|1.9.5|
|monday.com Spoke|2025-06-05|1.1.5|
|MS Teams Activities for PAD|2023-01-12|1.0.3|
|MSIM VTB Task Card|2024-02-01|1.0.1|
|Multi-case creation framework|2025-07-31|2.1.0|
|Natural Language Understanding Models for Sourcing and Procurement Operations|2023-05-04|2.0.5|
|Navex EthicsPoint Spoke|2025-12-11|1.0.3|
|News Integration for Supplier Lifecycle Operations|2026-09-10|10.0.0|
|News Integration for Supplier Lifecycle Operations|2026-09-10|10.0.0|
|Next Experience All Menu Editing|2026-09-10|29.6.9|
|NLU Workbench - Advanced Features|2025-07-10|7.0.22|
|Node map Experience Component|2026-08-07|27.3.2|
|Notification Flow Wizards|2022-09-21|2.0.1|
|Notifications Email Agents|2026-09-10|3.0.2|
|Notifications for Employee Center|2026-07-09|2.2.0|
|Notify Connector for Microsoft Teams|2025-12-11|2.10.0|
|Notify UI Components for Configurable Workspaces|2026-09-10|9.4.2|
|Notify Webex Connector|2025-12-11|1.4.0|
|Notify Zoom Connector|2025-07-31|1.9.0|
|Now Assist for Employee Center Pro|2025-12-11|1.1.9|
|Now Assist for Platform for Requestor|2026-05-05|3.1.0|
|Now Assist for Playbook|2025-12-11|28.0.1|
|Now Assist for Prompt Assistance|2026-10-08|6.1.5|
|Now Assist for Service Graph Connectors|2025-01-30|1.1.0|
|Now Assist for Vulnerability Response|2025-12-11|3.0.1|
|Now Learning Integration|2024-02-01|1.0.3|
|Obligation Management|2025-12-11|1.5.5|
|observ-ai-agents-app|2026-11-05|6.4.2|
|Observability Commons for CMDB|2023-11-02|1.1.0|
|Okta Spoke|2025-11-06|4.7.1|
|Omni-Experience Standard Feature Set|2026-11-05|9.2.0|
|Omnichannel Callback|2026-11-05|2.1.1|
|Omnichannel Callback for Customer Service Management|2025-12-11|1.5.1|
|On Call Scheduling for Service Operations Workspace|2026-09-10|9.4.3|
|On-Call UI Components for Configurable Workspaces|2026-09-10|9.4.2|
|One-time Password Generator|2025-12-11|1.1.0|
|OneLogin Spoke|2023-09-07|1.0.2|
|OpenAI Generative AI Spoke|2025-07-31|3.4.0|
|Operational Sustainability Management|2026-10-08|23.1.0|
|Operational Sustainability Management Advanced|2026-09-10|23.0.1|
|Operational Sustainability Management Prime|2026-09-10|23.0.3|
|Operational Technology Change Management|2026-09-10|4.1.7|
|Operational Technology Change Management|2026-09-10|4.1.7|
|Operational Technology Hardware Vulnerability Assessment|2025-12-11|3.0.0|
|Operational Technology Hardware Vulnerability Assessment|2025-12-11|3.0.0|
|Operational Technology Health|2025-12-11|3.0.0|
|Operational Technology Health|2025-12-11|3.0.0|
|Operational Technology Incident Management|2026-09-10|4.1.5|
|Operational Technology Incident Management|2026-09-10|4.1.5|
|Operational Technology Manager|2026-06-16|4.0.0|
|Operational Technology Manager|2026-06-16|4.0.0|
|Operational Technology Manager|2026-06-16|4.0.0|
|Opportunity Management Application|2026-10-08|14.1.12|
|Opportunity Management Data Model|2026-10-08|14.2.12|
|Opportunity Management for Business Locations|2026-03-12|2.0.0|
|Opportunity Marketplace|2026-06-16|2.7.0|
|Oracle Autonomous DB Spoke|2022-12-01|1.0.6|
|Oracle Block Storage Spoke|2022-12-01|1.0.4|
|Oracle Boot Volume Spoke|2022-12-01|1.0.6|
|Oracle Cloud IAM Spoke|2022-09-21|1.1.3|
|Oracle Compute Engine Spoke|2022-12-01|1.0.4|
|Oracle EBS Spoke|2025-07-10|1.13.2|
|Oracle Financial Cloud Spoke|2025-11-06|1.2.0|
|Oracle HCM Cloud Spoke|2025-12-11|4.3.0|
|Oracle Netsuite Spoke|2025-09-10|1.0.3|
|Oracle Object Storage Management Spoke|2022-09-21|1.0.3|
|Oracle Peoplesoft Financial Spoke|2024-03-07|1.1.0|
|Oracle Virtual Cloud Network Spoke|2022-12-01|1.0.4|
|Order Case Playbook|2025-12-11|1.4.1|
|Order Case Playbook|2025-12-11|1.4.1|
|Order Case Self Service|2026-09-10|2.2.0|
|Order Case Self Service|2026-09-10|2.2.0|
|Order Case Self Service|2026-09-10|2.2.0|
|Order Case Self Service|2026-09-10|2.2.0|
|Order Case Self Service|2026-09-10|2.2.0|
|Order Management|2026-09-10|18.3.3|
|Order Management|2023-02-02|5.0.0|
|Order Management for Business Locations|2026-03-12|2.0.0|
|Order Management for Telecom, Media and Tech|2025-12-11|13.1.2|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Management Portal|2025-07-31|2.1.0|
|Order Operations Case Management|2026-09-10|3.1.3|
|Order Operations Case Management|2026-09-10|3.1.3|
|Order Operations Case Management|2026-09-10|3.1.3|
|Order Operations Case Management|2026-09-10|3.1.3|
|Order Operations Case Management|2026-09-10|3.1.3|
|Order Qualification Management|2026-09-10|5.2.1|
|Order Qualification Management|2026-09-10|5.2.1|
|Order Qualification Management|2026-09-10|5.2.1|
|Order to cash common architecture|2026-09-10|1.6.6|
|OT Asset Management|2026-09-10|2.2.1|
|OT Asset Management Advanced|2026-09-10|2.0.1|
|OT Manager Foundation|2026-06-16|3.3.3|
|OTSM Advanced|2026-04-09|1.0.1|
|OTSM Foundation|2026-04-09|1.0.1|
|OTSM Prime|2026-04-09|1.0.1|
|Outlook Actionable Messages|2026-06-16|4.7.0|
|Outsourced Customer Service|2026-03-12|2.1.2|
|PA AI Tools|2026-09-10|1.0.4|
|PagerDuty Spoke|2026-01-20|1.5.1|
|Palo Alto Networks NGFW for Security Operations|2025-12-11|10.5.2|
|PAR CoreUI Migration Scripts|2026-03-12|4.0.3|
|Parallel Review and Feedback|2026-09-10|23.0.6|
|Participant Suggestions|2024-08-01|2.0.1|
|Password Reset for Service Operations Workspace|2026-09-10|9.4.2|
|Password Reset for Virtual Agent|2025-07-31|5.0.6|
|Password Reset integration for Microsoft Active Directory|2025-07-31|4.0.0|
|Password Reset integration with Google Directory|2023-06-01|1.0.3|
|Password Reset integration with Okta|2023-04-06|1.1.2|
|Password Reset UI components for Configurable Workspaces|2026-09-10|9.4.2|
|Patch Management Data Model|2025-05-01|1.0.4|
|Pattern Designer Enhancements|2025-12-11|3.9.0|
|Payment Card|2026-08-07|1.5.1|
|Payment Card|2026-08-07|1.5.1|
|Payment Card|2026-08-07|1.5.1|
|Payment Card|2026-08-07|1.5.1|
|Payment Card|2026-08-07|1.5.1|
|Payment Card|2026-08-07|1.5.1|
|Payment framework for conversational channels|2026-03-12|1.1.0|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Engagement Analytics|2025-01-30|30.0.4|
|Performance Analytics - Content Pack - Guided Tours|2026-03-12|1.4.0|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics - Portal Analytics|2025-05-01|29.1.1|
|Performance Analytics Content Pack for Agile 2.0|2025-12-11|1.4.6|
|Performance Analytics Content Pack for Cloud Resources|2024-11-07|1.5.0|
|Performance Analytics Content Pack for Essential SAFe|2023-09-20|1.4.2|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for FSO|2026-03-12|1.12.1|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Healthcare CDM|2024-05-09|4.0.0|
|Performance Analytics Content Pack for Legal Service Delivery|2025-12-11|2.7.0|
|Performance Analytics Content Pack for Public Sector Digital Services|2024-09-10|2.0.3|
|Performance Analytics for Configuration Compliance|2025-12-11|1.5.2|
|Performance Analytics for Security Incident Response|2025-05-01|10.5.2|
|Performance Analytics for Sourcing and Procurement Operations|2024-08-01|3.0.9|
|Performance Analytics for Vulnerability Response|2025-12-11|12.16.1|
|Performance Appraisal App Template|2025-12-11|28.2.1|
|Personal Lines Claims|2026-03-12|4.4.0|
|Personal Lines Claims|2026-03-12|4.4.0|
|Personal Lines Claims|2026-03-12|4.4.0|
|Personal Lines Servicing|2026-03-12|2.5.0|
|Personal Lines Servicing|2026-03-12|2.5.0|
|Personal Lines Servicing|2026-03-12|2.5.0|
|Personal Lines Underwriting|2026-03-12|2.5.0|
|Personal Lines Underwriting|2026-03-12|2.5.0|
|Personal Lines Underwriting|2026-03-12|2.5.0|
|Physical Assets|2026-03-12|2.3.0|
|Pipeline|2026-10-08|30.1.2|
|Planned Maintenance Management|2026-06-16|2.14.0|
|Planned Task Common|2025-12-11|1.1.0|
|Platform AI Agents and Skills|2026-11-05|14.2.5|
|Platform Analytics|2026-11-05|8.4.12|
|Playbook Experience|2026-11-05|29.7.8|
|Playbook Experience Components|2026-11-05|29.7.3|
|Playbook Experience Components|2026-11-05|29.7.3|
|Playbooks for Customer Service Management|2026-06-16|6.5.1|
|Plivo Spoke|2025-11-06|1.2.0|
|Pluralsight Spoke|2026-08-07|1.3.0|
|Policy as Code Engine|2026-09-10|3.3.1|
|policy-as-code-engine-ui|2026-06-16|3.3.0|
|POM - Foundation|2026-06-16|1.1.2|
|POM - Prime|2026-09-10|1.3.1|
|Portal navigation demo|2025-06-05|27.0.0|
|Portal Next Experience Theme|2026-06-16|24.3.2|
|Portfolio Planning|2026-11-05|8.20.0|
|Portfolio Planning Core|2026-11-05|5.14.0|
|Portfolio Planning integrations for Shared Infrastructure|2026-11-19|3.12.5|
|Portfolio Planning with PPM, Agile 2.0, and SAFe|2026-10-08|4.7.4|
|Post Assessment Actions for Smart Assessments|2026-09-10|23.0.3|
|PPM Collaboration|2024-11-07|2.1.0|
|Predictive Intelligence for Legal Service Delivery|2025-12-11|1.2.0|
|Predictive Intelligence for User Reported Phishing|2024-09-10|10.3.7|
|Predictive Intelligence Store App|2025-12-11|1.0.3|
|Preferred tables|2026-03-12|29.1.1|
|Price Management|2026-09-10|18.0.4|
|Privacy Employee User|2024-08-01|19.0.1|
|Privacy Management Advanced|2026-11-19|23.2.1|
|Privacy Management Prime|2026-10-08|23.1.0|
|Private cloud orchestration|2025-12-11|1.0.0|
|Proactive Customer Service Operations|2026-03-12|25.0.1|
|Proactive Customer Service Operations with Event Management|2026-03-12|25.0.2|
|Proactive Engagement|2026-09-10|5.2.0|
|Proactive Engagement|2026-09-10|5.2.0|
|Proactive Prompts|2026-06-16|3.5.1|
|Proactive Triggers|2025-12-11|3.0.10|
|Problem Management for Service Operations Workspace|2026-09-10|9.4.2|
|Problem Management Migration Utility|2026-03-12|2.3.0|
|Process Automation Content|2025-09-10|28.1.4|
|Process Automation Designer|2026-11-05|29.7.11|
|Process Automation Experience Demo|2024-10-03|24.1.4|
|Process Mining|2026-11-19|29.7.18|
|Process Mining Content Pack for CSM|2025-07-31|23.2.0|
|Process Mining Content Pack for FSM|2026-03-12|1.5.0|
|Process Mining Content Pack for SPM|2026-03-12|1.0.2|
|Process Mining for external data|2026-10-08|29.5.10|
|Process Mining for external data|2026-10-08|29.5.10|
|Process Mining for external data|2026-10-08|29.5.10|
|Process Mining for external data|2026-10-08|29.5.10|
|Process Mining for Source-to-Pay Operations|2024-08-01|1.0.1|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining for Telecommunications|2024-02-01|5.0.0|
|Process Mining Workspace Components|2026-11-19|29.7.18|
|Procurement Case Management|2026-09-10|20.0.0|
|Procurement File Transfer Framework|2023-05-04|2.2.2|
|Procurement for Field Service|2026-03-12|3.0.0|
|Product and pricing rules|2025-12-11|9.0.0|
|Product and pricing rules|2025-12-11|9.0.0|
|Product Capability Core|2026-07-09|2.2.2|
|Product Capability Core|2026-07-09|2.2.2|
|Product Catalog Advanced|2026-09-10|10.5.0|
|Product Catalog Advanced|2026-09-10|10.5.0|
|Product Catalog Management Core|2026-10-08|20.2.0|
|Product Catalog Management Portal|2025-12-11|2.2.0|
|Product Catalog Management Portal|2025-12-11|2.2.0|
|Product Catalog Management Portal|2025-12-11|2.2.0|
|Product Catalog Management Portal|2025-12-11|2.2.0|
|Product Catalog Management Portal|2025-12-11|2.2.0|
|Product Catalog Management Portal|2025-12-11|2.2.0|
|Product Conditions Core|2026-09-10|4.6.9|
|Product Configurator|2024-11-07|1.0.1|
|Product Configurator|2024-11-07|1.0.1|
|Product Configurator|2024-11-07|1.0.1|
|Product Configurator|2024-11-07|1.0.1|
|Product Configurator|2024-11-07|1.0.1|
|Product Configurator|2024-11-07|1.0.1|
|Product Configurator|2024-11-07|1.0.1|
|Product Inventory Advanced|2026-09-10|14.3.3|
|Product Inventory Advanced|2026-09-10|14.3.3|
|Product Offering Recommendations|2025-12-11|1.2.0|
|Product Offering Recommendations|2025-12-11|1.2.0|
|Product Offering Recommendations|2025-12-11|1.2.0|
|Product Offering Recommendations|2025-12-11|1.2.0|
|Product Support for Technology|2026-07-09|4.3.6|
|Product Support for Technology|2026-07-09|4.3.6|
|Profanity filter for agent chat|2026-09-10|3.0.17|
|Professional Data Model|2025-12-11|1.1.0|
|Project Status Report|2023-02-02|1.1.0|
|Project Workspace|2026-11-05|7.7.4|
|prompt-management|2026-10-08|3.0.2|
|PSDS - Advanced|2026-04-09|1.0.1|
|PSDS - Foundation|2026-04-09|1.0.1|
|PSDS - Prime|2026-04-09|1.0.1|
|Public Sector Digital Services AI Agent Collection|2026-10-08|2.1.1|
|Public Sector Digital Services Core|2026-09-10|15.0.6|
|Purchase Order Management|2026-09-10|3.0.4|
|Qualtrics Spoke|2025-11-06|1.3.0|
|Qualys Integration for Security Operations|2025-12-11|12.19.6|
|Query Generation|2026-12-03|7.0.2|
|Query Orchestrator|2026-10-08|1.4.0|
|Quick filter component|2026-06-16|27.2.3|
|Quick links component for Service Operations Workspace|2026-09-10|9.4.2|
|Quote AI agent|2026-09-10|3.0.8|
|Quote Management Application|2025-12-11|9.1.0|
|Quote Management for Business Locations|2026-03-12|2.0.0|
|RAG for code generation|2026-09-10|1.1.14|
|Rally Spoke|2023-05-04|1.0.3|
|Rapid7 Integration for Security Operations|2025-12-11|13.16.4|
|Recommendation template|2026-09-10|23.0.2|
|Recommended Actions|2026-09-10|44.0.4|
|Recommended Actions - Advanced|2025-12-11|12.0.1|
|Recommended Actions - Advanced|2025-12-11|12.0.1|
|Recommended Actions - Advanced|2025-12-11|12.0.1|
|Recommended Actions - Advanced|2025-12-11|12.0.1|
|Recommended Actions - Advanced|2025-12-11|12.0.1|
|Recommended Actions for Customer Service|2025-07-31|30.0.1|
|Recommended Actions for ITSM|2026-08-07|3.4.1|
|Recommended Actions for OTSM|2026-03-12|3.1.0|
|Recommended Actions for Security Operations|2026-10-08|2.3.7|
|Record - vertical|2026-10-08|23.1.2|
|Record lookup connected component|2025-12-11|28.0.1|
|Record Page for Service Operations Workspace|2026-09-10|9.4.2|
|Record Related Items Connected|2025-12-11|2.2.0|
|Recruiter Workspace|2026-07-09|8.0.1|
|Redox Inbound Integration|2024-08-01|6.0.0|
|Redox Inbound Integration|2024-08-01|6.0.0|
|Redox Inbound Integration|2024-08-01|6.0.0|
|Redox Inbound Integration|2024-08-01|6.0.0|
|Redox Inbound Integration|2024-08-01|6.0.0|
|Regulatory Agency Library|2026-09-10|23.0.2|
|Related party|2023-02-02|1.0.6|
|Related party|2023-02-02|1.0.6|
|Release Timeline Component|2025-12-11|1.4.0|
|ReleaseOps|2026-11-05|2.5.1|
|Remedial Actions Framework|2026-08-07|9.3.3|
|Remediation Playbooks|2022-11-03|1.1.0|
|Reporting UI Component for Workspace|2026-07-09|2.5.0|
|Request Management for Service Operations Workspace|2026-09-10|9.4.2|
|Requester Experience Templates|2024-11-07|1.0.0|
|Requirement Intake Diagram|2024-12-05|1.0.1|
|Resizable panes component|2025-12-11|28.0.3|
|Resolution Shaper|2026-03-12|29.0.10|
|Resolution Shaper|2026-03-12|29.0.10|
|Resource Management Workspace|2026-11-05|5.11.3|
|Retail Core|2026-10-08|7.6.1|
|Retail MCP Server|2026-10-08|1.0.1|
|Retry Handler Framework|2022-09-21|1.0.2|
|Rich Text Editor Component for Security Operations|2026-06-16|2.0.1|
|Risk Assessments for Supplier Lifecycle Operations|2026-09-10|8.0.1|
|Risk Assessments for Supplier Lifecycle Operations|2026-09-10|8.0.1|
|RMA Case Management|2026-09-10|2.3.4|
|Roadmap UI Builder Component|2026-10-08|22.14.3|
|Roadmunk Spoke|2024-07-11|1.6.5|
|RPA Hub|2026-08-07|18.1.2|
|RPA Plugin Bundle|2026-08-07|18.0.4|
|RSM - Advanced|2026-08-07|1.1.1|
|RSM - Advanced|2026-08-07|1.1.1|
|RSM - Foundation|2026-08-07|1.1.1|
|RSM - Foundation|2026-08-07|1.1.1|
|RSM - Prime|2026-08-07|1.1.1|
|RSM - Prime|2026-08-07|1.1.1|
|Saba Spoke|2026-06-16|1.2.2|
|Safe Workplace Dashboard|2025-07-31|1.41.0|
|Safe Workplace for mobile|2025-07-31|2.10.3|
|Safe Workplace suite|2025-07-31|1.34.2|
|Safe Workplace suite Professional|2025-07-31|1.25.2|
|Sales Agreement Data Model|2025-12-11|8.0.0|
|Sales Agreement Management|2025-12-11|8.0.0|
|Sales and Order Management for Technology Provider - Advanced|2026-10-08|1.0.10|
|Sales and Order Management for Technology Provider - Prime|2026-10-08|1.0.9|
|Sales and Order Management for Telecommunications - Advanced|2026-10-08|3.0.4|
|Sales and Order Management for Telecommunications - Advanced|2026-10-08|3.0.4|
|Sales and Order Management for Telecommunications - Prime|2026-10-08|3.0.2|
|Sales and Order Management for Telecommunications - Prime|2026-10-08|3.0.2|
|Sales and Order Management for Telecommunications, Media and Technology - Advanced|2026-10-08|1.0.10|
|Sales and Order Management for Telecommunications, Media and Technology - Prime|2026-10-08|1.0.12|
|Sales and Order Management Mobile Common|2026-03-12|29.1.2|
|Sales Cart|2025-12-11|2.1.0|
|Sales Cart|2025-12-11|2.1.0|
|Sales Common|2026-09-10|8.1.2|
|Sales Development AI Agents|2026-09-10|1.0.12|
|Sales Forecasting|2025-12-11|2.0.1|
|Sales Quota Application|2025-12-11|1.1.0|
|Sales Quota Data Model|2025-12-11|1.1.0|
|Sales Territory Management|2026-03-12|2.0.0|
|Salesforce Marketing Cloud Spoke|2025-03-12|1.5.1|
|Salesforce Spoke|2025-11-06|2.3.4|
|SBOM Core|2025-12-11|6.2.2|
|SBOM Response|2025-12-11|6.4.1|
|Scan Engine|2026-10-08|7.0.3|
|Scan Engine|2026-10-08|7.0.3|
|SCCM Usage Metering Spoke|2023-09-07|1.0.2|
|Scenario Planning for PPM|2025-12-11|2.4.0|
|Schedule Optimization|2026-08-07|29.0.22|
|Scope 3 emissions management|2025-12-11|21.1.1|
|Screen Summarization|2026-08-07|1.2.6|
|Scrum Common|2025-01-30|1.4.5|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Search Configurations for mobile|2025-05-01|29.0.7|
|Secops Health Analytics|2025-12-11|2.4.3|
|Secureworks CTP Spoke|2022-09-21|1.0.3|
|Secureworks Ticket Ingestion Integration for Security Operations|2026-02-05|11.1.2|
|Security Case Management common PAD artefacts|2026-01-20|1.1.12|
|Security Case Management common workspace components|2026-09-10|2.1.3|
|Security Center|2026-06-16|3.2.5|
|Security Incident Response|2026-09-10|14.4.0|
|Security Incident Response - Advanced|2026-09-10|1.0.10|
|Security Incident Response - Foundation|2026-09-10|1.0.10|
|Security Incident Response - Prime|2026-09-10|1.0.10|
|Security Incident Response integration with AWS SecurityHub|2025-12-11|1.1.0|
|Security Incident Response Integration with CrowdStrike Next-Gen SIEM|2025-12-11|2.3.1|
|Security Incident Response integration with FireEye HX|2025-12-11|1.1.0|
|Security Incident Response integration with Microsoft Defender for Endpoint|2026-02-05|1.2.1|
|Security Incident Response Integration with Palo Alto Networks XSIAM|2026-01-20|3.0.2|
|Security Incident Response integration with Proofpoint|2025-12-11|1.1.0|
|Security Incident Response Integration with Zscaler|2026-02-05|11.2.3|
|Security Incident Response Mobile|2024-11-07|10.4.0|
|Security Incident Response Workspace|2026-09-10|1.10.1|
|Security Incident UI Card Component|2026-09-10|1.0.5|
|Security Integration Framework|2026-07-09|13.13.0|
|Security Operations 'Have I been pwned?' Integration|2025-03-12|10.5.1|
|Security Operations CrowdStrike Intelligence Integration|2025-12-11|10.8.0|
|Security Operations Hybrid Analysis Integration|2026-02-05|10.7.0|
|Security Operations LogRhythm Integration|2025-12-11|11.2.1|
|Security Operations Metadefender Integration|2024-08-01|10.5.0|
|Security Operations Palo Alto Networks - AutoFocus|2025-01-30|10.4.0|
|Security Operations Palo Alto Networks - WildFire|2025-01-30|10.4.0|
|Security Operations PhishTank Integration|2024-08-01|10.5.0|
|Security Operations Reverse WHOIS Integration|2025-12-11|10.5.0|
|Security Operations RiskIQ Integration|2024-08-01|10.4.1|
|Security Operations Setup Assistant|2026-06-16|10.4.41|
|Security Operations Shodan Integration|2024-08-01|10.4.1|
|Security Operations Spoke|2025-06-05|10.6.7|
|Security Operations VirusTotal Integration|2025-12-11|10.4.1|
|Security Posture Control Core|2025-12-11|7.0.1|
|Security Simulation and Training Integration for SecOps|2024-05-09|2.1.3|
|Security Support Common|2026-09-10|30.6.5|
|Security Support Orchestration|2025-01-30|12.13.4|
|Service Bridge for Public Sector Digital Services \(PSDS\)|2025-05-01|1.0.2|
|Service Builder|2025-12-11|3.6.1|
|Service Builder Components|2025-12-11|2.2.0|
|Service Catalog AI Core|2026-10-08|1.1.3|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Catalog for mobile|2025-05-01|29.0.7|
|Service Contractor Base|2026-03-12|2.0.0|
|Service Exchange - Advanced|2026-11-05|1.1.14|
|Service Exchange - Foundation|2026-11-05|1.1.14|
|Service Exchange - Prime|2026-11-05|1.1.14|
|Service Exchange Base|2026-08-07|2.3.29|
|Service Exchange for Consumers|2026-08-07|2.3.29|
|Service Exchange for Providers|2026-08-07|2.2.25|
|Service Exchange Health|2026-08-07|2.3.29|
|Service Exchange Order Management for Providers|2026-08-07|2.2.25|
|Service Exchange Remote Process Sync Transport|2026-08-07|2.3.29|
|Service Graph Connector Dependencies|2021-01-21|1.0.0|
|Service Graph Connector for Akamai API Security|2025-10-16|1.0.0|
|Service Graph Connector for AWS|2025-10-16|2.12.1|
|Service Graph Connector for ExtraHop|2020-09-16|2.0.3|
|Service Graph Connector for GCP|2025-10-16|1.11.0|
|Service Graph Connector for Google Console|2024-08-01|1.0.0|
|Service Graph Connector for Infoblox|2025-07-31|1.4.0|
|Service Graph Connector for Jamf|2025-09-10|2.14.4|
|Service Graph Connector for Microsoft Azure|2025-12-11|1.15.0|
|Service Graph Connector for Microsoft Defender Endpoint|2025-05-01|1.2.0|
|Service Graph Connector for Microsoft Defender for IoT \(Azure\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Service Graph Connector for Microsoft Excel|2026-06-16|4.0.0|
|Service Graph Connector for Microsoft Excel|2026-06-16|4.0.0|
|Service Graph Connector for Microsoft Excel|2026-06-16|4.0.0|
|Service Graph Connector for Microsoft Intune|2025-10-16|2.7.1|
|Service Graph Connector for Microsoft SCCM|2025-12-11|3.8.0|
|Service Graph Connector for NOKIA Altiplano|2025-12-11|1.2.1|
|Service Graph Connector for NOKIA Altiplano|2025-12-11|1.2.1|
|Service Graph Connector for NOKIA Altiplano|2025-12-11|1.2.1|
|Service Graph Connector for NOKIA NSP|2025-12-11|1.2.1|
|Service Graph Connector for NOKIA NSP|2025-12-11|1.2.1|
|Service Graph Connector for NOKIA NSP|2025-12-11|1.2.1|
|Service Graph Connector for Observability - AppDynamics|2025-12-11|1.6.0|
|Service Graph Connector for Observability - Datadog|2025-12-11|1.4.0|
|Service Graph Connector for Observability - Dynatrace|2025-09-10|1.13.1|
|Service Graph Connector for Observability - New Relic|2025-12-11|1.4.0|
|Service Graph Connector for OpenTelemetry|2024-05-09|1.4.1|
|Service Graph Connector for SolarWinds|2025-07-31|2.6.0|
|Service Graph Connector for Tanium|2025-11-06|1.8.2|
|Service Graph Connector for Trellix|2025-06-05|1.0.0|
|Service Graph Connector for VMware Workspace ONE UEM|2025-07-31|1.8.0|
|Service Graph Connector for Wiz|2025-11-06|1.4.0|
|Service Graph Connector Integration for Claroty CTD|2025-05-01|2.1.8|
|Service Graph Connector Integration for Claroty CTD|2025-05-01|2.1.8|
|Service Graph Connector Integration for Claroty CTD|2025-05-01|2.1.8|
|Service Graph Connector Licensing|2022-05-05|1.0.0|
|Service Graph Connector Support Tools|2024-02-01|1.0.0|
|Service Graph Experience|2026-11-19|1.0.3|
|Service Level Management Experience for Workspace|2026-09-10|9.4.2|
|Service Level Objective Management for Service Operations Workspace|2026-06-16|2.0.0|
|Service Mapping Plus|2026-01-20|1.17.2|
|Service Observability UI|2025-12-11|1.10.12|
|Service Operations Workspace Admin Center|2026-09-10|9.4.2|
|Service Operations Workspace Alert Automation|2026-03-12|25.11.1|
|Service Operations Workspace Alert Automation|2026-03-12|25.11.1|
|Service Operations Workspace Alert Automation API|2026-03-12|25.11.0|
|Service Operations Workspace Alert Automation API|2026-03-12|25.11.0|
|Service Operations Workspace Alert Automation UI|2026-03-12|25.11.0|
|Service Operations Workspace Alert Mngmt|2026-03-12|27.0.2|
|Service Operations Workspace Core|2026-09-10|9.4.2|
|Service Operations Workspace Express List|2026-03-12|27.0.8|
|Service Operations Workspace Express List App|2026-03-12|27.0.0|
|Service Operations Workspace Integrations launchpad|2026-03-12|27.0.3|
|Service Operations Workspace Integrations launchpad UI|2026-03-12|27.0.0|
|Service Operations Workspace ITOM Apps|2026-03-12|27.0.0|
|Service Operations Workspace ITSM Admin Center|2026-09-10|9.4.2|
|Service Operations Workspace ITSM Advanced Applications|2026-09-10|9.4.2|
|Service Operations Workspace ITSM Applications|2026-09-10|9.4.2|
|Service Operations Workspace ITSM Common|2026-09-10|9.4.2|
|Service Operations Workspace Link View|2026-03-12|27.0.0|
|Service Operations Workspace Log Analytics|2025-12-11|26.5.0|
|Service Operations Workspace Metric Explorer|2026-03-12|27.0.0|
|Service Operations Workspace Metric Explorer APIs|2025-07-31|23.4.0|
|Service Operations Workspace Service Dashboard|2025-12-11|27.1.0|
|Service Operations Workspace Service Map Monitoring|2025-07-31|26.5.0|
|Service Operations Workspace Service Reliability Management \(SRM\) Common|2026-06-16|7.0.0|
|Service Operations Workspace UI Components|2026-03-12|27.0.5|
|Service Organization|2026-09-10|2.10.1|
|Service Reliability Management|2026-06-16|7.0.0|
|Service Request Criteria|2026-06-16|3.1.0|
|Service Request Management App Template|2025-12-11|28.2.1|
|Service Test Management|2025-12-11|5.0.1|
|service-observability-app|2025-12-11|1.10.12|
|ServiceNow Add-Ins for Microsoft Office|2025-12-11|7.4.0|
|ServiceNow AI Lens|2026-11-05|8.2.1|
|ServiceNow AI Lens Core|2026-11-05|8.2.1|
|ServiceNow Arc|2026-11-05|1.1.2|
|ServiceNow Document Designer with Word|2026-09-10|23.0.3|
|ServiceNow EmployeeWorks Web App Base|2026-11-19|2.5.4|
|ServiceNow Enterprise Asset Management|2026-09-10|11.0.0|
|ServiceNow IDE|2026-10-08|5.1.1|
|ServiceNow ITOM/OT SU Licensing|2026-07-09|3.13.1|
|ServiceNow Kafka Consumer|2023-04-06|1.0.1|
|ServiceNow Otto Agents for requestor|2026-10-08|3.7.9|
|ServiceNow Otto AI Agents|2026-12-03|9.2.3|
|ServiceNow Otto AI web agent|2026-10-08|34.0.3|
|ServiceNow Otto context menu|2026-11-05|3.11.3|
|ServiceNow Otto Conversational Data Collection|2026-11-05|10.2.41|
|ServiceNow Otto for Accounts Payable Operations \(APO\)|2026-09-10|9.0.0|
|ServiceNow Otto for Advanced Approval Management|2026-10-08|1.3.0|
|ServiceNow Otto for AI Control Tower|2026-11-05|26.0.2|
|ServiceNow Otto for AI Search|2026-10-08|18.1.2|
|ServiceNow Otto for AIRC|2026-10-08|23.1.1|
|ServiceNow Otto for App Engine|2026-10-08|30.2.1|
|ServiceNow Otto for Automation Center|2026-08-07|1.3.0|
|ServiceNow Otto for Care Team Operations|2026-09-10|2.1.1|
|ServiceNow Otto for Care Team Operations|2026-09-10|2.1.1|
|ServiceNow Otto for Care Team Operations|2026-09-10|2.1.1|
|ServiceNow Otto for Cloud Cost Management|2026-11-05|1.1.1|
|ServiceNow Otto for Code|2026-09-10|28.5.32|
|ServiceNow Otto for Collaborative Work Management \(CWM\)|2026-10-08|7.1.0|
|ServiceNow Otto for Configuration Management Database \(CMDB\)|2026-10-08|4.5.1|
|ServiceNow Otto for Contract Analysis|2026-10-08|1.1.0|
|ServiceNow Otto for Contract Management Pro|2026-10-08|2.6.1|
|ServiceNow Otto for Conversational Spokes|2026-08-07|1.1.2|
|ServiceNow Otto for Core Business Suite|2026-08-07|3.3.2|
|ServiceNow Otto for CPQ|2026-09-10|1.1.8|
|ServiceNow Otto for Creator|2026-10-08|29.7.2|
|ServiceNow Otto for CSM Complaint Case|2026-11-05|2.3.3|
|ServiceNow Otto for CSM Major Issue Management|2026-11-05|1.3.1|
|ServiceNow Otto for Customer Service Management \(CSM\)|2026-12-03|17.0.2|
|ServiceNow Otto for Digital End-user Experience \(DEX\)|2026-11-05|5.3.0|
|ServiceNow Otto for Document Voice|2026-11-05|2.0.13|
|ServiceNow Otto for Employee Experience|2026-11-19|4.4.4|
|ServiceNow Otto for Enterprise Architecture \(EA\)|2026-10-08|7.6.1|
|ServiceNow Otto for Enterprise Asset Management|2026-09-10|2.0.1|
|ServiceNow Otto for Error Framework|2026-09-10|1.2.0|
|ServiceNow Otto for Field Service Management|2026-11-05|11.2.1|
|ServiceNow Otto for Finance and Procurement|2026-09-10|8.0.0|
|ServiceNow Otto for Financial Services Operations \(FSO\)|2026-09-04|3.4.3|
|ServiceNow Otto for Hardware Asset Management|2026-11-19|5.2.1|
|ServiceNow Otto for Health and Safety|2026-10-08|1.6.2|
|ServiceNow Otto for HR Service Delivery \(HRSD\)|2026-10-08|13.6.4|
|ServiceNow Otto for HRSD - Galileo Inside|2026-09-10|2.3.7|
|ServiceNow Otto for ICW|2026-08-07|1.1.0|
|ServiceNow Otto for Impact|2026-10-08|7.0.6|
|ServiceNow Otto for Integrated Risk Management|2026-10-08|23.1.1|
|ServiceNow Otto for Integration Hub|2026-08-07|2.3.2|
|ServiceNow Otto for IT Operations Management \(ITOM\)|2026-11-05|2.10.0|
|ServiceNow Otto for IT Service Management \(ITSM\)|2026-11-19|18.1.1|
|ServiceNow Otto for Knowledge Management|2026-11-05|32.8.5|
|ServiceNow Otto for Legal Service Delivery|2026-09-10|1.9.7|
|ServiceNow Otto for Lux Builder|2026-11-05|1.0.14|
|ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)|2026-10-08|5.1.0|
|ServiceNow Otto for Operational Sustainability|2026-10-08|23.1.2|
|ServiceNow Otto for Opportunity Management|2026-10-08|1.2.4|
|ServiceNow Otto for Order Management|2026-10-08|2.4.1|
|ServiceNow Otto for OT Service Management|2026-11-05|3.1.6|
|ServiceNow Otto for Platform|2026-11-19|13.3.0|
|ServiceNow Otto for Platform Advanced|2026-11-19|3.3.0|
|ServiceNow Otto for Platform Foundation|2026-11-19|3.3.0|
|ServiceNow Otto for Platform Prime|2026-11-19|3.3.0|
|ServiceNow Otto for Privacy Management|2026-10-08|23.1.1|
|ServiceNow Otto for Process Mining|2026-09-10|4.1.5|
|ServiceNow Otto for Public Sector Digital Services \(PSDS\)|2026-10-08|2.6.1|
|ServiceNow Otto for Purchase Order Management \(POM\)|2026-09-10|1.4.1|
|ServiceNow Otto for Retail Service Management|2026-09-10|1.6.0|
|ServiceNow Otto for RPA Hub|2026-08-07|5.1.1|
|ServiceNow Otto for Sales and Order Management for Telecommunications|2026-10-08|5.0.2|
|ServiceNow Otto for Sales and Order Management for Telecommunications|2026-10-08|5.0.2|
|ServiceNow Otto for Sales Automation|2026-10-08|1.2.2|
|ServiceNow Otto for Security Incident Response \(SIR\)|2026-10-08|6.6.1|
|ServiceNow Otto for Security Incident Response Integration Toolkit|2026-08-07|1.2.5|
|ServiceNow Otto for Service Exchange|2026-11-05|1.1.13|
|ServiceNow Otto for Service Quality|2026-10-08|2.3.2|
|ServiceNow Otto for Setup|2026-11-19|6.2.2|
|ServiceNow Otto for Setup Core|2026-11-19|5.2.2|
|ServiceNow Otto for Smart Assessment Engine|2026-10-08|23.1.1|
|ServiceNow Otto for Software Asset Management \(SAM\)|2026-11-05|13.0.0|
|ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)|2026-11-05|11.0.2|
|ServiceNow Otto for Spoke Generation|2026-08-07|2.0.1|
|ServiceNow Otto for Strategic Portfolio Management|2026-11-05|9.13.0|
|ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)|2026-09-10|9.0.1|
|ServiceNow Otto for Talent|2026-10-08|1.9.3|
|ServiceNow Otto for Talent|2026-10-08|1.9.3|
|ServiceNow Otto for Telecommunications Service Management|2026-11-05|2.5.2|
|ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)|2026-10-08|6.0.17|
|ServiceNow Otto for Third-Party Risk Management|2026-10-08|23.1.1|
|ServiceNow Otto for Threat Intelligence Security Center|2026-09-10|2.6.1|
|ServiceNow Otto for Vault|2026-08-07|2.2.2|
|ServiceNow Otto for Virtual Agent|2026-11-19|25.0.5|
|ServiceNow Otto for Virtual Agent Configurations|2026-11-19|20.0.2|
|ServiceNow Otto for Voice Agents|2026-12-10|6.3.3|
|ServiceNow Otto for WDF|2026-08-07|2.3.4|
|ServiceNow Otto for Workplace Service Delivery \(WSD\)|2026-08-07|1.1.20|
|ServiceNow Otto for Wrap Up|2026-08-07|1.0.4|
|ServiceNow Otto for Zero Copy Connector|2026-08-07|2.0.6|
|ServiceNow Otto in Document Management|2026-09-18|4.0.11|
|ServiceNow Remote Instance Spoke|2025-11-06|2.2.9|
|ServiceNow Studio|2026-10-08|30.1.3|
|ServiceNow Studio for App Engine|2025-12-11|28.2.1|
|ServiceNow Voice|2026-02-05|5.0.1|
|ServiceNow Voice for CSM|2026-02-05|3.10.0|
|ServiceNow Voice for HR Service Delivery \(HRSD\)|2025-12-11|1.0.5|
|ServiceNow Voice for ITSM|2025-12-11|4.1.1|
|ServiceNow Voice UI components|2026-02-05|3.8.0|
|Setup Hub|2026-11-19|4.2.2|
|Setup Hub Common|2026-11-19|6.2.2|
|Setup Hub Config|2026-11-19|6.2.2|
|Setup Hub Content|2026-11-19|6.2.2|
|SGC Central|2026-10-08|2.7.9|
|Shared Library for Talent Development|2026-06-16|2.5.0|
|SharePoint Online Search Connector|2024-11-07|6.1.2|
|Shift Handover Application|2026-09-10|2.1.0|
|Shift Planning for Configurable Workspace|2025-12-11|3.7.0|
|Shodan Exploit Integration for Security Operations|2024-11-07|10.8.0|
|Shopping Hub|2026-06-16|11.1.1|
|Shopping Hub Mobile|2025-07-31|7.6.24|
|Site Mapping for Field Service Management|2026-03-12|2.1.1|
|Site Reliability Metrics|2023-11-02|2.1.7|
|Site Reliability Metrics UX|2023-11-02|2.1.7|
|Site Reliability Operations|2024-05-09|14.2.3|
|Sitemap Generator|2025-07-31|1.2.0|
|Skill Rule|2026-03-12|1.0.3|
|Skills foundation|2026-06-16|10.1.0|
|Skills Industry Data|2026-06-16|2.2.0|
|Skills Workspace|2025-12-11|6.1.0|
|Slack Activities for PAD|2023-01-12|1.0.3|
|Slack Chat Connector for Security Incident Management|2025-05-01|1.0.1|
|Slack Spoke|2025-09-10|1.8.0|
|SLO - Foundation|2026-09-10|2.0.2|
|SLO - Foundation|2026-09-10|2.0.2|
|SLO - Prime|2026-09-10|2.0.0|
|SLO - Prime|2026-09-10|2.0.0|
|Smart Assessment Collaboration|2026-06-16|22.3.0|
|Smart Assessment Collaboration|2026-06-16|22.3.0|
|Smart Assessment Collaboration|2026-06-16|22.3.0|
|Smart Assessment Core|2026-09-10|23.0.2|
|Smart Assessment Migration tools|2026-09-10|23.0.3|
|SmartRecruiters Spoke|2021-11-18|1.0.0|
|Smartsheet Spoke|2026-01-20|2.6.1|
|sn-4q-bubble|2026-06-16|23.2.3|
|sn-actionable-insights|2026-08-07|1.2.1|
|sn-apm-diagram-builder|2026-06-16|3.7.0|
|sn-app-analytics-center|2026-11-05|8.4.7|
|sn-app-analytics-workflow-kpi|2026-11-05|8.0.3|
|sn-app-analytics-workflow-kpi|2026-11-05|8.0.3|
|sn-app-analytics-workflow-source|2026-11-05|8.0.3|
|sn-app-analytics-workflow-source|2026-11-05|8.0.3|
|sn-app-kpi-details|2026-11-05|8.0.3|
|sn-app-kpi-details|2026-11-05|8.0.3|
|sn-app-par-components-chart-drilldown-configuration|2026-11-05|8.4.12|
|sn-app-par-components-component-builder|2026-11-05|8.4.12|
|sn-app-par-components-config-panel|2026-11-05|8.4.12|
|sn-app-par-components-config-panel-section-message|2026-11-05|8.4.12|
|sn-app-par-components-create-dashboard-modal|2026-11-05|8.4.12|
|sn-app-par-components-create-indicator-modal|2026-11-05|8.4.12|
|sn-app-par-components-dashboard-categories|2026-11-05|8.4.12|
|sn-app-par-components-data-visualization-wrapper|2026-11-05|8.4.12|
|sn-app-par-components-divider|2026-11-05|8.4.12|
|sn-app-par-components-dynamic-renderer|2026-11-05|8.4.12|
|sn-app-par-components-export-email-composer|2026-11-05|8.4.12|
|sn-app-par-components-export-modal|2026-11-05|8.4.12|
|sn-app-par-components-info-content|2026-11-05|8.4.12|
|sn-app-par-components-info-panel|2026-11-05|8.4.12|
|sn-app-par-components-insights-panel|2026-11-05|8.4.12|
|sn-app-par-components-library-recommendation-widgets|2026-11-05|8.4.12|
|sn-app-par-components-saved-data-visualization|2026-11-05|8.4.12|
|sn-app-par-components-scheduled-export|2026-11-05|8.4.12|
|sn-app-par-components-share-dialog|2026-11-05|8.4.12|
|sn-app-par-components-share-info|2026-11-05|8.4.12|
|sn-app-par-coreui-migration-center|2026-03-12|4.0.3|
|sn-app-par-coreui-migration-legacy-widget|2026-03-12|4.0.3|
|sn-app-par-nacm-component|2026-11-05|8.4.12|
|sn-attach-article-guidance|2026-09-10|32.0.1|
|sn-attach-article-guidance|2026-09-10|32.0.1|
|sn-attach-article-guidance|2026-09-10|32.0.1|
|sn-attach-article-guidance|2026-09-10|32.0.1|
|sn-circuit-map|2025-07-31|5.0.0|
|sn-circuit-map|2025-07-31|5.0.0|
|sn-circuit-map|2025-07-31|5.0.0|
|sn-cmdb-nlq-search|2024-11-07|2.3.3|
|sn-component-account-hierarchy|2026-03-12|29.0.7|
|sn-component-account-hierarchy|2026-03-12|29.0.7|
|sn-component-guidance-experience|2026-09-10|42.0.2|
|sn-component-guidance-experience|2026-09-10|42.0.2|
|sn-component-workspace-ribbon|2026-03-12|30.0.0|
|sn-component-workspace-ribbon|2026-03-12|30.0.0|
|sn-component-workspace-shn|2026-03-12|29.0.7|
|sn-component-workspace-shn|2026-03-12|29.0.7|
|sn-csm-custom-activity-tile|2026-03-12|4.3.1|
|sn-csm-custom-activity-tile|2026-03-12|4.3.1|
|sn-csm-custom-activity-tile|2026-03-12|4.3.1|
|sn-cwm-agile|2026-09-10|2.2.1|
|sn-dashboard|2026-11-05|8.4.12|
|sn-dashboards-view|2026-11-05|29.0.3|
|sn-dashboards-view|2026-11-05|29.0.3|
|sn-docintel-iframe|2024-02-01|1.0.4|
|sn-docs|2026-09-10|7.9.1|
|sn-experiment-ui|2026-10-08|1.1.20|
|sn-formula-kit|2026-09-10|1.2.2|
|sn-guided-action-experience|2025-12-11|39.0.1|
|sn-guided-action-experience|2025-12-11|39.0.1|
|sn-guided-action-experience|2025-12-11|39.0.1|
|sn-guided-action-playbook-card|2025-12-11|33.0.1|
|sn-guided-action-playbook-card|2025-12-11|33.0.1|
|sn-guided-action-playbook-card|2025-12-11|33.0.1|
|sn-guided-action-playbook-card|2025-12-11|33.0.1|
|sn-guided-action-playbook-card|2025-12-11|33.0.1|
|sn-hla-admin-experience|2026-01-20|1.0.2|
|sn-hr-casecard|2025-12-11|1.3.2|
|sn-ia-summary-card|2026-08-07|1.1.0|
|sn-itom-ui-internal|2025-12-11|27.1.1|
|sn-next-best-action-list|2026-09-10|41.0.4|
|sn-next-best-action-list|2026-09-10|41.0.4|
|sn-next-best-action-list|2026-09-10|41.0.4|
|sn-nlq-analytics|2026-11-05|29.0.3|
|sn-nlq-analytics|2026-11-05|29.0.3|
|sn-nlq-query-input|2026-11-05|30.1.2|
|sn-quick-filter-popover|2026-05-05|24.3.1|
|sn-rack|2025-07-31|4.0.0|
|sn-rack|2025-07-31|4.0.0|
|sn-rack|2025-07-31|4.0.0|
|sn-reusable-impact-framework|2026-06-16|22.3.2|
|sn-reusable-impact-framework|2026-06-16|22.3.2|
|sn-reusable-impact-framework|2026-06-16|22.3.2|
|sn-smart-assessment-connected|2026-09-10|23.0.4|
|sn-smart-assessment-designer|2026-09-10|23.0.5|
|sn-task-planner|2026-10-08|22.16.1|
|sn-timer|2026-03-12|2.0.1|
|sn-topology-map|2025-07-31|4.0.0|
|sn-topology-map|2025-07-31|4.0.0|
|sn-topology-map|2025-07-31|4.0.0|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-ui-builder-templates|2024-02-01|25.0.4|
|sn-uxf-formula-parser|2026-03-12|29.1.0|
|sn-viz-designer|2026-11-05|8.4.8|
|Snowflake Spoke|2025-09-10|1.0.3|
|Socure Spoke|2026-03-12|1.2.2|
|Software Asset Management|2026-10-08|4.1.8|
|Software Asset Management AI Advanced|2026-11-05|2.8.0|
|Software Asset Management AI Prime|2026-11-05|2.8.0|
|Software Asset Management for CPE support|2022-08-04|1.0.0|
|Software Asset Management Guided Experiences|2026-03-12|7.0.1|
|Software Asset Management integration with Salesforce CRM|2025-12-11|2.0.1|
|Software Asset Management integration with Salesforce Marketing Cloud|2025-03-12|1.2.7|
|Software Asset Management integration with Tableau|2024-08-01|1.0.1|
|Software Asset Management integration with Workday|2025-01-30|1.0.12|
|Software Asset Management Professional for Engineering Applications|2026-03-12|1.0.3|
|SOM - Advanced|2026-04-09|1.0.1|
|SOM - Prime|2026-04-09|1.0.1|
|SOM for Manufacturing Advanced|2026-10-08|4.0.0|
|SOM for Manufacturing Advanced|2026-10-08|4.0.0|
|SOM for Manufacturing Prime|2026-10-08|4.0.0|
|SOM for Manufacturing Prime|2026-10-08|4.0.0|
|Source-to-Pay Common Architecture|2026-09-10|25.0.0|
|Source-to-Pay Integration Framework|2026-06-16|14.0.2|
|Source-to-Pay Operations with Contract Management Pro|2025-05-01|2.0.1|
|Source-to-Pay Workspace|2026-09-10|21.0.0|
|Sourcing and Purchasing Automation|2026-09-10|11.7.0|
|SOW Funnel Highchart Component|2026-03-12|28.3.1|
|Special Handling Instruction|2026-05-05|26.0.3|
|Spend and Savings Management|2026-08-07|5.0.5|
|Splunk Search Integration for Security Operations|2025-07-31|10.5.0|
|SPM Benchmarking|2022-11-03|1.0.0|
|SPM Common UI Component|2026-09-10|4.1.1|
|SPM Enterprise-Wide Deployment|2026-11-19|1.1.1|
|SPM Planning Attributes Core|2026-11-05|1.19.2|
|SPM Team Member|2026-04-09|1.0.0|
|SPO - Foundation|2026-11-05|2.0.2|
|SPO - Prime|2026-11-05|2.0.2|
|Spoke Generator|2026-03-12|4.2.4|
|SPW Jira Integrations|2025-12-11|1.0.0|
|Standard ticket page summarization|2026-08-07|1.3.3|
|Status Report UI Component for MSIM Workspace|2024-11-07|1.0.2|
|Strategic Planning|2026-11-05|4.20.0|
|Strategic Portfolio Management - Advanced|2026-11-05|1.3.2|
|Strategic Portfolio Management - Prime|2026-11-05|1.2.3|
|Strategic Portfolio Management for Telecom Project Templates|2025-12-11|2.0.0|
|Strategic Portfolio Management for Telecom Project Templates|2025-12-11|2.0.0|
|Strategic Portfolio Management for Telecom Project Templates|2025-12-11|2.0.0|
|Strategic Portfolio Management for Telecom Project Templates|2025-12-11|2.0.0|
|Strategic Spend Tracking for PPM|2025-12-11|1.2.0|
|Stream Connect Designer|2026-09-10|6.0.7|
|Subscription Management v2|2026-11-05|6.6.1|
|SuccessFactors Learning Spoke|2025-01-30|1.0.0|
|Summarization for Order Management|2026-09-10|2.2.4|
|SumTotal Spoke|2023-03-02|1.1.0|
|Supplier Case Management|2026-09-10|12.0.0|
|Supplier Collaboration Portal|2026-09-10|12.0.0|
|Supplier Common Architecture|2026-09-10|12.0.0|
|Supplier Operations|2026-09-10|8.0.0|
|Supplier Operations|2026-09-10|8.0.0|
|Supplier Payment Optimization|2026-09-10|7.0.0|
|Supplier Payment Optimization|2026-09-10|7.0.0|
|Supplier Relationship and Performance Management|2026-09-10|11.0.0|
|Supplier Relationship and Performance Management|2026-09-10|11.0.0|
|SurveyMonkey Spoke|2024-08-01|2.0.6|
|Surveys for mobile|2021-09-16|1.0.2|
|Sustainable IT|2025-12-11|21.1.0|
|Synthetic Monitoring|2025-12-11|1.4.4|
|System Events and Jobs Dashboard|2026-03-12|3.1.5|
|Tableau Spoke|2024-08-01|1.0.2|
|Tag Based Alert Clustering Engine|2026-03-12|18.20.2|
|Tag Governance|2025-12-11|1.8.0|
|Talent Development Core|2026-06-16|5.5.0|
|Talent feedback|2026-08-07|1.4.1|
|Talent profile|2026-07-09|7.0.1|
|Targeted Communications|2026-09-10|30.4.1|
|Task activity timeline|2025-12-11|25.4.0|
|Task activity timeline|2025-12-11|25.4.0|
|Task activity timeline|2025-12-11|25.4.0|
|Task activity timeline|2025-12-11|25.4.0|
|Task Communications Management UI Components for Configurable Workspaces|2026-09-10|9.4.3|
|Task Intelligence Admin Console|2025-12-11|5.2.1|
|Task Intelligence for Customer Service|2025-12-11|25.4.0|
|Task Intelligence for ITSM|2025-12-11|8.2.1|
|Task Plan Template AI Agents|2026-09-10|2.0.1|
|Task Plan Templates|2026-09-10|5.0.0|
|Task Quality Review Management|2026-03-12|29.1.1|
|Task SLA cards|2026-03-12|26.0.0|
|Task SLA cards|2026-03-12|26.0.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Tasks for mobile|2024-11-07|27.1.0|
|Team Contacts App Template|2025-12-11|28.2.1|
|Team Performance|2025-07-31|202507.0.2|
|Technician driven sales with Field Service|2026-03-12|29.1.2|
|Technology Advanced|2026-10-08|1.0.14|
|Technology Core|2026-06-16|3.8.4|
|Technology Core|2026-06-16|3.8.4|
|Technology Core|2026-06-16|3.8.4|
|Technology Foundation|2026-10-08|1.0.17|
|Technology Portfolio Management|2026-06-16|1.10.0|
|Technology Prime|2026-10-08|1.0.14|
|Telecom Discovery Patterns|2025-12-11|1.0.2|
|Telecom Service Operations Core|2025-12-11|1.2.1|
|Telecommunication Open APIs|2025-12-11|6.0.9|
|Telecommunications Advanced|2026-11-05|2.5.2|
|Telecommunications Alarm Management Open API|2025-12-11|7.0.1|
|Telecommunications Foundation|2026-11-05|2.5.2|
|Telecommunications Prime|2026-11-05|2.5.2|
|Telecommunications, Media and Technology - Advanced|2026-10-08|1.0.13|
|Telecommunications, Media and Technology - Foundation|2026-10-08|1.0.15|
|Telecommunications, Media and Technology - Prime|2026-10-08|1.0.15|
|telemetry-data-connector|2026-08-07|2.1.0|
|Territory Planning|2026-03-12|30.0.3|
|Test Generation|2025-12-11|4.0.11|
|Theme Builder|2026-01-22|6.1.5|
|Theme Builder AI|2026-05-05|1.1.0|
|Third-party Risk Due Diligence|2026-09-10|23.0.5|
|Third-party Risk Management|2026-09-10|23.0.7|
|Third-party Risk Management Advanced|2026-10-08|23.1.0|
|Third-party Risk Management Prime|2026-11-05|23.1.0|
|Third-party Risk Management Professional Plus|2026-10-08|23.1.0|
|Threat and alert data feeds for Crisis Management|2026-10-08|12.1.1|
|Threat Intelligence|2026-02-05|13.4.4|
|Threat Intelligence Security Center - Advanced|2026-09-10|3.3.1|
|Threat Intelligence Security Center for Security Operations|2026-09-10|4.8.1|
|Threat Intelligence Security Center integration with CrowdStrike Intelligence|2025-03-12|3.0.4|
|Threat Intelligence Security Center integration with Elasticsearch|2025-05-01|3.0.4|
|Threat Intelligence Security Center integration with Microsoft Defender for Endpoint|2025-06-05|1.0.4|
|Threat Intelligence Security Center Integration with Palo Alto Networks NGFW|2025-03-12|2.0.1|
|Threat Intelligence Security Center integration with Shodan|2025-05-01|1.0.7|
|Threat Intelligence Security Center integration with Splunk Search|2025-03-12|3.0.5|
|Threat Intelligence Security Center integration with VirusTotal|2025-03-12|3.0.3|
|Threat Intelligence Security Center integration with WHOIS|2025-03-12|5.0.4|
|Threat Intelligence Support Common|2026-09-10|13.8.0|
|Threat Intelligence Support Common UI Components|2025-12-11|1.1.4|
|Time Off Request App Template|2025-12-11|28.2.1|
|Timeline component|2026-03-12|29.0.0|
|TNI - Advanced|2026-09-10|2.3.0|
|TNI - Advanced|2026-09-10|2.3.0|
|TNI - Advanced|2026-09-10|2.3.0|
|TNI and DCNAM AI Content Collection|2026-09-10|2.3.0|
|TNI and DCNAM AI Content Collection|2026-09-10|2.3.0|
|TNI and DCNAM AI Content Collection|2026-09-10|2.3.0|
|Total Cost of Ownership|2026-06-16|1.1.0|
|Touchpoint Meeting|2026-08-07|3.0.7|
|Touchpoint Meeting|2026-08-07|3.0.7|
|Transporter|2026-08-07|2.3.29|
|Trello Spoke|2025-11-06|1.4.0|
|Triggers|2026-03-12|29.0.2|
|TSOM - Advanced|2026-10-08|3.0.5|
|TSOM - Advanced|2026-10-08|3.0.5|
|TSOM - Prime|2026-10-08|3.0.5|
|TSOM - Prime|2026-10-08|3.0.5|
|Twilio Spoke|2023-02-02|1.2.0|
|UCF Spoke|2023-05-04|1.1.0|
|Udemy Spoke|2022-12-01|1.0.2|
|UI Builder|2026-09-10|29.6.11|
|UI Components for Customer Portals|2026-09-10|5.1.0|
|UI Components of Collaboration for Configurable Workspaces|2026-09-10|9.4.2|
|UI Generation|2026-10-08|29.2.14|
|UI shared library|2026-06-16|1.6.2|
|UiPath Spoke|2025-11-06|2.5.1|
|UKG Spoke|2025-12-11|3.5.0|
|Unified Content Management|2026-09-10|23.0.5|
|Unified Developer Core|2026-10-08|30.1.2|
|Universal MCP Client|2026-10-08|1.1.3|
|Universal Request for Source-to-Pay Operations|2026-06-16|1.2.2|
|Universal Request integration with Microsoft Teams|2022-12-01|1.0.2|
|Universal Task|2026-06-16|2.8.0|
|Urjanet ESG integration|2025-12-11|21.1.1|
|Usage Insights Application|2026-09-10|6.4.2|
|Usage Insights Commons|2026-09-10|6.4.2|
|Usage Insights Commons Connected|2026-09-10|6.4.2|
|Usage Insights Funnel|2026-03-12|6.1.12|
|Usage Insights Funnel Core|2026-09-10|6.4.2|
|Usage Insights in Data Visualizations|2026-09-10|6.4.2|
|Usage Insights Pages|2026-09-10|6.4.2|
|Usage Insights Query Builder|2026-09-10|6.4.2|
|Usage Insights Query Builder Core|2026-09-10|6.4.2|
|Usage Insights Request Manager|2026-09-10|6.4.2|
|User Experience Analytics API|2024-02-01|3.1.2|
|User Experience Redirection|2026-11-05|1.0.2|
|User Sense|2025-12-11|1.1.13|
|Utility Actions Spoke|2024-10-03|1.3.0|
|UX Commons|2025-07-31|27.0.2|
|Vaccination Status|2025-12-11|1.25.0|
|Value dashboard for AI Control Tower|2026-11-05|8.0.1|
|Value Engine|2026-11-05|8.0.1|
|Value stream artifacts|2026-06-16|2.3.0|
|Vault Console|2026-12-22|3.1.2|
|Vendor Manager Workspace|2024-11-07|3.5.0|
|Vendor Risk Management integration with EcoVadis|2025-12-11|21.1.1|
|Verifi Spoke|2024-08-01|1.0.0|
|Virtual Agent Adapter Common|2026-10-08|6.2.8|
|Virtual Agent API|2026-11-05|4.4.4|
|Virtual Agent for PPM|2023-05-04|1.0.1|
|Virtual Agent for Source-to-Pay Operations|2025-07-31|3.11.0|
|Virtual Agent Topic Recommendations|2026-09-10|4.5.9|
|Virtual Machine Management for Virtual Agent|2023-08-03|3.0.11|
|Visa Spoke|2025-12-11|2.2.2|
|Visibility Content|2026-11-24|6.35.1|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice Controls Simulator Tool|2025-12-11|1.1.0|
|Voice input for Now Assist|2026-07-09|1.5.0|
|Vonage Spoke|2025-12-11|1.2.0|
|Vulnerability Crisis Management|2024-08-01|1.0.1|
|Vulnerability Exposure Assessment|2025-12-11|5.2.3|
|Vulnerability Response|2025-12-11|26.4.4|
|Vulnerability Response Common|2025-12-11|2.14.5|
|Vulnerability Response Common Workspace|2025-12-11|1.8.1|
|Vulnerability Response Integration Framework|2025-12-11|1.2.1|
|Vulnerability Response Integration with Agile Management|2025-07-31|1.2.2|
|Vulnerability Response Integration with Atlassian Jira|2024-05-09|1.0.4|
|Vulnerability Response Integration with Black Duck|2025-12-11|1.1.1|
|Vulnerability Response Integration with CISA|2025-07-31|1.5.1|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2024-11-07|2.0.2|
|Vulnerability Response Integration with Microsoft Threat and Vulnerability Management|2025-12-11|2.8.1|
|Vulnerability Response Integration with NVD|2025-07-31|1.7.2|
|Vulnerability Response Integration with Palo Alto Networks Prisma Cloud Compute|2025-12-11|3.5.0|
|Vulnerability Response Integration with Palo Alto Prisma Cloud|2025-12-11|2.8.0|
|Vulnerability Response Integration with Tenable|2025-12-11|5.2.1|
|Vulnerability Response Integration with Veracode|2025-12-11|4.7.3|
|Vulnerability Response Licensing and Usage|2026-01-20|2.9.1|
|Vulnerability Response Mobile|2023-05-04|11.1.1|
|Vulnerability Response Patch Orchestration|2025-05-01|2.2.5|
|Vulnerability Response Patch Orchestration with HCL Bigfix|2025-05-01|1.3.0|
|Vulnerability Response Patch Orchestration with Microsoft SCCM|2025-05-01|2.3.1|
|Vulnerability Solution Management|2022-12-01|10.4.3|
|Walk-up Experience for Service Operations Workspace|2026-09-10|9.4.2|
|Walk-Up for CSM|2026-03-12|2.0.1|
|Watershed integration for ESG|2023-02-02|16.0.1|
|WDF Unified Hub|2026-07-09|1.1.0|
|WebRTC Voice|2026-09-10|1.0.7|
|Whats New Framework Core|2026-03-12|1.3.1|
|WHOIS Integration for Security Operations|2024-08-01|10.4.0|
|Word Document Templates|2026-01-20|1.9.7|
|Work Item Integrations Common|2026-06-16|1.15.0|
|Work Progress Status for Agile Teams|2025-06-05|1.0.4|
|Work Progress Status for SAFe|2025-06-05|1.0.4|
|Workday ESG integration|2025-12-11|21.1.1|
|Workday Financials Spoke|2025-07-31|2.1.0|
|Workday HR Spoke|2025-12-11|2.7.0|
|Workday Learning Spoke|2024-04-04|1.1.4|
|Workflow Studio|2026-08-07|29.2.2|
|Workforce Optimization Common|2025-12-11|1.7.0|
|Workforce Optimization Configurable Workspace Core|2025-12-11|1.11.0|
|Workforce Optimization Configurable Workspace UI Components|2025-12-11|4.4.1|
|Workforce Optimization for CSM Configurable Workspace|2025-12-11|4.5.0|
|Workforce Optimization for HR|2025-07-31|1.1.2|
|Workforce Optimization integration with Microsoft Outlook|2025-12-11|1.3.0|
|Workfront Spoke|2025-11-06|1.3.0|
|Workplace Agent for mobile|2026-03-12|1.4.5|
|Workplace Case Management|2026-07-09|1.28.8|
|Workplace Central|2026-07-09|1.16.5|
|Workplace Concierge|2026-07-09|1.7.11|
|Workplace Connectors|2026-08-07|2.3.8|
|Workplace Core|2026-10-08|2.29.9|
|Workplace from Facebook Spoke|2025-11-06|4.2.1|
|Workplace Indoor Map Component|2024-08-01|1.1.1|
|Workplace Indoor Mapping|2026-07-09|1.18.6|
|Workplace Lease Administration|2026-07-09|1.8.5|
|Workplace Maintenance Management|2026-07-09|1.11.5|
|Workplace Move Management|2026-07-09|1.14.5|
|Workplace PPE Inventory Management|2025-07-31|1.18.0|
|Workplace Reservation Management|2026-08-07|3.6.1|
|Workplace Reservations for Microsoft Outlook Add-in|2025-07-31|1.12.2|
|Workplace Service Delivery Enterprise|2025-12-11|1.6.0|
|Workplace Service Delivery for Mobile|2025-12-11|1.16.2|
|Workplace Service Delivery integration with Microsoft Places|2025-12-11|1.2.5|
|Workplace Service Delivery Professional|2025-12-11|1.4.0|
|Workplace Service Delivery Suite|2025-12-11|2.17.2|
|Workplace Services Kiosk|2025-12-11|1.5.2|
|Workplace Space Management|2026-08-07|1.20.13|
|Workplace Space Mapping|2026-06-16|1.20.5|
|Workplace Stack Plan|2026-06-16|1.5.12|
|Workplace Visitor Management|2026-07-09|1.19.20|
|Workspace App Shell|2026-03-12|29.1.1|
|Workspace Builder for App Engine|2025-12-11|28.2.0|
|Workspace Inspector|2025-05-01|20.1.1|
|Workspace navigation and experience demo|2026-03-12|27.1.1|
|Wrike Spoke|2025-09-10|1.3.0|
|WSD - Advanced|2026-06-16|1.0.2|
|WSD - Foundation|2026-06-16|1.0.2|
|WSD - Prime|2026-06-16|1.0.2|
|X Spoke|2025-09-10|2.3.0|
|YouTube Spoke|2025-07-10|1.0.5|
|Zendesk Spoke|2025-11-06|1.8.0|
|Zero Copy Connector for ERP|2026-05-05|10.0.9|
|Zero Touch Service Desk|2026-11-19|3.4.8|
|Zoom extension for Omnichannel Callback|2025-07-31|1.3.6|
|Zoom Spoke|2026-01-20|4.6.2|

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/available-versions.md)

