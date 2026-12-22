---
title: Australia Patch 8m
description: The Australia Patch 8m release contains important problem fixes via Australia Patch 8 and updates to compatible ServiceNow Store applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/release-notes/ap8m-release-notes.html
release: australia
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 230
breadcrumb: [Patches and hotfixes]
---

# Australia Patch 8m

The Australia Patch 8m release contains important problem fixes via Australia Patch 8 and updates to compatible ServiceNow Store applications.

-   **Australia Patch 8m was released on November 20, 2026.**
    -   Build date: 11-18-2026\_1440
    -   Build tag: glide-australia-02-11-2026\_\_patch8m-11-05-2026

For a downloadable, sortable version of the fixed problems in the Australia Patch 8m release, click [here](https://downloads.docs.servicenow.com/enus/australia/rn/patches/PRBs-A08m.00.xlsx).

## Monthly "m" releases

Monthly "m" releases are now available for your ServiceNow AI Platform® instances. These releases, which are identified by an "m" in the release name, contain everything from the base family patches, the latest version of all AI applications, and those apps' supporting non-AI application dependencies.

**Important:** This ServiceNow® release is not available for ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

## Overview

Australia Patch 8 includes 464 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-ap8.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Australia Patch 8 includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Australia Patch 8m, refer to [KB3234975](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3234975).

## Changes in Australia Patch 8

-   **[Provide users with powerful and flexible search](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/explore-features-search-ais.md)**

    Administrators can configure display of auto-complete suggestions as standard HTML anchors that can be opened in new browser tabs using the browser's native right-click/long-press functionality.

-   **[Display relevant and actionable search results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/explore-features-results-ais.md)**

    Administrators can configure display of search results as standard HTML anchors that can be opened in new browser tabs using the browser's native right-click/long-press functionality.

-   **[Auto-complete suggestions in AI Search applications](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/auto-complete-ais.md)**

    When AI Search displays search suggestions for your search, it defaults to rendering suggestions as links that trigger navigation scripts when you select them. These links aren't standard HTML anchor elements, so you can't open a search suggestion in a new browser tab by right-clicking or long-pressing its link.

    Administrators can override this default behavior and configure AI Search to display search suggestions as standard HTML `a` \(anchor\) elements with `href` \(hypertext reference\) attributes. After making this change, you can right-click or long-press a search suggestion to open it in a new tab in your web browser.

-   **[Display search suggestion links as standard HTML anchors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/display-search-suggestion-links-standard.md-anchors.md)**

    Increase search flexibility by configuring AI Search to display search suggestion links as standard HTML anchors. You can open these search suggestion links in new browser tabs using your browser's right-click or long-press functionality.

-   **[Display search result links as standard HTML anchors](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/platform-administration/display-search-result-links-standard.md-anchors.md)**

    Increase search flexibility by configuring AI Search to display search result links as standard HTML anchors. You can open these search result links in new browser tabs using your browser's right-click or long-press functionality.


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

Configuration Management Database \(CMDB\)

 PRB2095766

 [KB3227580](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227580)

</td><td>

KittyScopedEvaluator rejects the CMDB Search tokenized utterance, breaking the CI name search in the global search

</td><td>

An error occurs in the logs after attempting to search for a CI name in the Global Search box.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Document Viewer

 PRB2091075

 [KB3227242](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227242)

</td><td>

External users aren't able to access the new Next Experience document viewer from the Core UI

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Instance Scan

 PRB2007287

</td><td>

DB dump captures the contaminated sys\_status row \(glide.instancescan.queue .status='upgrade paused'\) when the server shutdown races with the active ScanQJob

</td><td>

DB dumps produced by the automated build process may contain a contaminated sys\_status entry \(glide.instancescan .queue.status = 'upgrade paused'\) if the dump server shutdown happens to coincide with an active instance scan queue job. Instances loaded from such dumps have their instance scan queue permanently paused with no automatic recovery — the queue won't process any items until the sys\_status row is manually cleared or a resume is triggered.

</td><td>

 

</td></tr><tr><td>

MID Server

 PRB2059156

</td><td>

A new MID default user is created and produces a 'No login attempts within reporting period' message consistently

</td><td>

This problem is focused on the alert 'User mid\_server\_default with mid\_server role not associated with a MID Server. No login attempts within reporting period' that consistently displays.

</td><td>

 

</td></tr><tr><td>

Performance Analytics

 PRB2060459

</td><td>

PA widget transactions become stuck and run for days

</td><td>

PA widget transactions become stuck causing semaphores to be held up. It is observed that the widgets are different in all cases.

</td><td>

 

</td></tr><tr><td>

Service Catalog Builder

 PRB2091274

</td><td>

Catalog Builder is missing the 'UI policy' section for users with the catalog\_builder\_editor role

</td><td>

Users with the catalog\_builder\_editor role but not the catalog\_admin role are unable to view 'UI policy' and 'Client Script' sections in Catalog Builder.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB1878374

</td><td>

In Teams, conversations are stuck and run into errors after switching between instances

</td><td>

 

</td><td>

1.  Connect the Prod bot to an instance.
2.  Run a few conversations on Teams.
3.  Switch to another instance.
4.  Try running a few conversations.

 Expected behavior: The user is able to run conversations on Teams.

 Actual behavior: The user conversations are stuck and run into errors sometimes.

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

Access Control

 PRB2071424

</td><td>

Delegated developers are blocked from creating/updating records on sysevent\_email\_action due to new ACLs from the 'Notifications Email Agents' plugin

</td><td>

After upgrading the Now Assist suite, new ACLs added by the 'Notifications Email Agents' plugin prevent delegated developers from creating or updating records in the sysevent\_email\_action table within scoped applications. The ACLs require the sn\_notif\_agents .notification\_generator role, which is intended for AI notification agents, not delegated developers. Now Assist features shouldn't impact unrelated platform functionality.

</td><td>

1.  In a development instance, impersonate 'FinanceApp Admin'.
2.  Switch to 'Finance Core' application scope.
3.  Navigate to the sysevent\_email\_action table.

Observe that the **New** button is missing so the user can't create records.

4.  Open an existing record in 'Finance Core' scope.
5.  Attempt to edit the record.

Observe that editing is blocked.

6.  In a sandbox instance without the 'Notifications Email Agents' plugin, repeat the steps.

 Observe that the **New** button is available and records can be edited.

</td></tr><tr><td>

Activity Stream Compose Component

 PRB2032875

</td><td>

Highly threaded emails with multiple block quotes render as unreadable in the 'Conversation' tab

</td><td>

.

</td><td>

1.  Navigate to any workspace, such as Service Operations Workspace.
2.  Open any record from the list.
3.  Reply to that email from inbox.

This reply should appear in the 'Conversation' section.

4.  Reply back to this new email.
5.  Repeat for seven to eight replies.

 Observe that it reaches a point where users see one letter per row.

</td></tr><tr><td>

Activity Stream

 PRB2080954

</td><td>

The statement 'on behalf of AI' incorrectly displays 'AI' and not the user

</td><td>

This was introduced when Audit &amp; Logging changed the attribution model for AI-generated changes. The AuditGroup **Who** field was changed to reflect the identity of the AI agent making a change when generating history sets.

</td><td>

 

</td></tr><tr><td>

Agent Chat

 PRB2085418

</td><td>

The **CRR** icon isn't displayed for non-English languages

</td><td>

 

</td><td>

1.  Log in to an instance as an agent in Japanese.
2.  In another browser, navigate to esc.
3.  Initiate a chat with a live agent.
4.  As the agent, accept the work item.
5.  Type a few words \(less than five\) in Japanese.

 Expected behavior: The **CRR** icon should be displayed as for Japanese there's no constraint for words having spaces in between them.

 Actual behavior: The **CRR** icon isn't displayed as spaces aren't present and the word count is calculated to be less than five.

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2121332

</td><td>

Update the Karuna-glide managed app version in base instance apps

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2095865

</td><td>

AIS deleteSingleRecord's unconditional attachment deleteByQuery blocks the event processor, causing queue backlog and auto-shutoff

</td><td>

AIS indexing was auto-paused because the update event queue backlog grew past 1M due to IngestService.deleteSingleRecord stalling the AIS event processor. During this pause window, updated cases and records were not searchable until the backlog drained and indexing resumed.

</td><td>

1.  Open an instance with AIS/glide-ais.
2.  Configure a datasource/table pair where AIS responds slowly to deleteByQuery \(for example, a very large index or 100M+ docs\) or is intermittently unavailable.

Observe that it triggers the exponential-backoff retry path.

3.  Trigger a sustained burst of record deletes on that table via a retention/cleanup policy's bulk delete—or a scripted bulk delete through the normal GlideRecord delete path—so business rules/listeners fire normally.

 Observe that each deleted record produces one AIS delete event. The AIS event processor calls IngestService.deleteSingleRecord once per event, which unconditionally calls deleteAttachmentDocumentsByQuery to InternalContentIngestionApi .deleteByQuery. This runs synchronously and blocks the event-processing thread on the AIS network call \(and on retry backoff sleeps\)—even when the deleted records have no attachments at all. If AIS is slow/unavailable long enough, the queueShouldNotBeWritable\(\) safeguard disables the update event queue \(glide.ais.update\_event \_queue\_writable=false\). Any record changes during the paused window aren't reflected in Global Search until the queue is manually re-enabled and the backlog drains.

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2096049

 [KB3226033](https://hi.service-now.com/kb_view.do?sysparm_article=KB3226033)

</td><td>

An upgrade causes the instance to log a missing column error during the upgrade due to a missing 'active' column in the ts\_configuration table

</td><td>

It seems this column is being added by the upgrade itself but it's not clear why the nodes expect it before it's being added. An instance can become unavailable in the upgrade process. An emergency schema correction was implemented by adding the missing 'active' column to the ts\_configuration table. Once the schema was corrected, the upgrade process resumed and completed successfully.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Analytics Data API

 PRB2085507

</td><td>

The FilterParser class and getFieldsFromFilter method aren't exposed

</td><td>

FilterParser class and getFieldsFromFilter should be callable from GlideScript scope. FilterParser \(repo: glide/glide\) should be exposed as a Glide Scriptable. Report conditions aren't taken into account on the scan when scanning if a report passes RVACLs.

</td><td>

 

</td></tr><tr><td>

Application Install Engine

 PRB2084237

</td><td>

Support install engine to read the SNAPSHOT version from package.json for the app store path

</td><td>

The installation fails with the following error because the install engine is not able to resolve SNAPSHOT version from store: '\*\*\* ERROR \*\*\* Unable to find the dependency plugin sn\_ai\_csm\_fdn: 2.1.3-SNAPSHOT for sn\_ai\_csm\_advanced \*\*\* WARNING \*\*\* Unable to resolve dependency sn\_ai\_csm\_fdn: 2.1.3-SNAPSHOT for sn\_ai\_csm\_advanced as dependency is unavailable'.

</td><td>

 

</td></tr><tr><td>

Application Install Engine

 PRB2084238

</td><td>

Download of sn\_sam\_saas\_int takes five minutes per plugin when it's not able to find the version in the store

</td><td>

 

</td><td>

1.  Provision an Australia instance with sn\_sam\_saas\_int installed and a version that is withdrawn / non-existent in the app store.
2.  Restart a node.

 Observe that the download of sn\_sam\_saas\_int takes five minutes per plugin.

</td></tr><tr><td>

Application Rationalization

 PRB2082114

</td><td>

ArtifactRelated EntityTableChoices Script Include needs client\_callable=true for tableChoicesScript to work in Enterprise Architecture \(EA\) Workspace

</td><td>

The 'Entity' drop-down list shows all tables instead of the filtered list.

</td><td>

1.  Open the EA Workspace.
2.  Navigate to **Portfolio** &gt; **Architectural Artifacts**.
3.  Open any existing artifact or create a URL type artifact.
4.  Open the 'Related Entities' related list.
5.  Select **New**.
6.  Select the **Entity** drop-down list.

Observe that all tables are shown \(25+ tables\) instead of the filtered list.


 Expected behavior: Only 6 tables should be shown \(Business Application, Business Capability, Business Process, Digital Integration, Digital Interface, TRM Product\).

 Actual behavior: All tables are shown.

</td></tr><tr><td>

Attachments

 PRB2103278

</td><td>

Fix uploader visibility and expose avatar, upload timestamp, and access fields via GraphQL

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Authentication Factors

 PRB2074637

</td><td>

The Glide Authentication API does not support the status-check endpoint for push factor verification

</td><td>

 

</td><td>

1.  Initiate authentication with push factor.
2.  Poll for the status by calling/authenticating with factorType=push, value=null.

 Observe that each poll triggers a new push notification to the user's device.

</td></tr><tr><td>

Authentication Factors

 PRB2091106

</td><td>

Unlocked caller who enters another incorrect answer doesn't get the expected further attempt

</td><td>

The user is transferred to a live agent before schedule job execution. The attempt record still shows the old, pre-expiry count instead of resetting.

</td><td>

1.  Enter an incorrect answer repeatedly until the max retry limit is reached and the caller is locked out.
2.  Wait for the configured lockout window to fully elapse.
3.  Call in again.

Observe that the user is correctly prompted for the PIN \(the lockout has expired correctly\).

4.  Enter an incorrect answer again before the table cleaner scheduled job runs.

 Expected behavior: The user gets a further attempt \(retry or secondary factor\), same as a first-time failure.

 Actual behavior: The user is transferred to a live agent before schedule job execution. The attempt record still shows the old, pre-expiry count instead of resetting.

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2069592

</td><td>

RCAs are missing in the NAE flow for HR core

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Change Management

 PRB2079977

</td><td>

Dynamic CI Groups fail to populate Affected CI records due to an issue in the Australia Dynamic CI Group unpack processing path

</td><td>

Dynamic CI Groups aren't being unpacked into the expected Affected CI records during Change Request processing. The unpack process completes, however, the resulting Affected CI records aren't created as expected due to an issue in the Australia processing path. Affected CI records aren't generated from Dynamic CI Groups, preventing downstream Change Management functionality that relies on Affected CI population from functioning as expected. This impacts processes that depend on Dynamic CI Group members being automatically added during Change Request processing.

</td><td>

1.  Create or open a Change Request.
2.  Add a Dynamic CI Group as the Configuration Item or Affected CI.
3.  Save or submit the Change Request.
4.  Allow the Dynamic CI Group unpack process to execute.

Observe that the Dynamic CI Group processing completes successfully.

5.  Review the Affected CI related list.

 Expected behavior: All applicable CI members associated with the Dynamic CI Group are unpacked and populated into the Affected CI related list.

 Actual behavior: Affected CI records associated with the Dynamic CI Group aren't populated.

</td></tr><tr><td>

Change Management

 PRB2093236

</td><td>

DF Advisor auto-activation causes regressive behavior for Inc, Chg, Prb and Req

</td><td>

The 'com.snc.task. principal\_class\_filter' property should be empty or it should contain the same value as it did prior to upgrading.

</td><td>

1.  Open an instance.
2.  Navigate to sys\_properties.do?sys\_id= 1f2f01ce878010100e3dd61e36cb0b63 \(com.snc.task. principal\_class\_filter\).

 Observe the property. On a zbooted instance, or an upgraded instance with 0 principal CI classes set up prior to upgrading, the property must be empty. On an upgraded instance with at least 1 principal CI class set up prior to upgrading, the property should contain the same value as it did prior to upgrading. The expectation is that this is the IPCR tables.

</td></tr><tr><td>

Client Scripts

 PRB2098096

</td><td>

UI16's g\_modal.showWidget's aiux-kit's aiux-core-loader doesn't support minified now-sdk generated widget files

</td><td>

g\_modal.showWidget is to be removed from the UI16 scripting environment entirely.

</td><td>

1.  Use now-sdk to generate a widget \(which minifies it by default\).
2.  Use g\_modal.showWidget in UI16 to attempt to render it.

 Observe that it fails.

</td></tr><tr><td>

Client Scripts

 PRB2107411

</td><td>

Migrate ShowConfirmUpdateDialog

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2107412

</td><td>

Migrate 'Remove user access from table'

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Client Scripts

 PRB2107413

</td><td>

Migrate 'resize\_user\_photo\_ie'

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Cloud Encryption

 PRB2065769

</td><td>

ES12 should be disabled for EKMSApi

</td><td>

The clone/restore workflow preflight fails intermittently across DCTest, DCDev, and DCProd. The datacenter automation runs checkEKMSStats through run-node-script, and the script fails with EKMSApi is not defined. As a result, clone/restore is blocked or has to be retried whenever the failure occurs.

</td><td>

 

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2086544

</td><td>

Reading an encrypted field results in an error when IRE is invoked through scoped API from application scope

</td><td>

 

</td><td>

1.  Use field encryption and encrypt an identifier.
2.  Run an IRE payload using the scoped IRE API from the application scope.

 Observe the error.

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2088316

</td><td>

Dynamic IRE tie breaker doesn't work as expected/designed

</td><td>

Dynamic IRE matches the unclassed hardware on name, but it matches the computer on lookup only \(serial\_number on the CI conflicts\). Each has score 1, but serial number lookup has a lower order filter condition and should break the tie in favor of the cmdb\_ci\_computer. However, unclassed hardware becomes the match instead.

</td><td>

1.  Create cmdb\_ci\_computer with name=test, serial\_number=123, lookup serial number=12345, and type=system.
2.  Create cmdb\_ci\_unclassed\_hardware with name=test.
3.  Run the payload for cmdb\_ci\_computer with \{name=test, serial\_number=12345\}, with lookup 12345/system.

 Observe that dynamic IRE matches the unclassed hardware on name, but it matches the computer on lookup only \(serial\_number on the CI conflicts\). Unclassed hardware becomes the match instead of cmdb\_ci\_computer.

</td></tr><tr><td>

Column Level Encryption

 PRB2086335

</td><td>

Edge proxy schedule upgrades fail in Brazil

</td><td>

Edge proxy doesn't upgrade and the upgrade status is stuck in 'Running'. The upgrade schedule record shows status running/failed. The failure reason is 'Failed on signature verification for distribution file'.

</td><td>

1.  Request an Australia TD instance with Edge proxy configuration.
2.  Log in as a user with elevated privileges.
3.  Authenticate Edge proxy on the node instance.
4.  Request an upgrade on the TD instance using **Run Upgrade on Existing Instance from Artifacts**.
5.  Select **AP5 or AP6 Instance requested**.
6.  Log in to the Edge instance as a user with elevated privileges.
7.  Navigate to **Edge Encryption Configuration** &gt; **Proxies** &gt; **All**.
8.  Open 'Encryption Proxy Record'.
9.  Select the **Schedule Proxy** button.
10. Schedule the proxy by providing a date and time.
11. Submit.

 Expected behavior: Schedule proxy upgrades to the latest version.

 Actual: Edge proxy doesn't upgrade and the upgrade status is stuck in 'Running'.

</td></tr><tr><td>

Condition Builder in Workspace

 PRB2051562

</td><td>

'Is a' \(Instance Of\) operator displays symbols instead of value in Condition Builder

</td><td>

.

</td><td>

1.  Navigate to **Workspaces** &gt; **CMDB workspace** &gt; **'Home' tab**.
2.  Navigate to the 'CI overview' bar graph at the bottom of the page.
3.  Select any bar in the 'CI summary' tile to open the CI list.

Observe that the CI Overview page has a bar graph and a list view.

4.  From the list view, select any record.
5.  Edit the conditional builder to include the class 'is a' filter.
6.  Run the filter.
7.  Select **12 \(or X\) conditions**.

 Observe the random characters.

</td></tr><tr><td>

Contracts Core

 PRB2101745

</td><td>

'Contract documents' and 'Amendment field changes' related lists are broken

</td><td>

Related lists are breaking and the report view ACLs need to be fixed. Add a contract user role to the contract document revision report view ACL for the 'Contract documents' tab to be working properly for fulfillers. For 'Amendment field changes' related list in, add the user role to the amendment history table report view ACL to work properly. The 'Contracts documents' tab and amendment history lists are grouped, which internally might call glideaggregate, so also add report view ACLs for these tables.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Data Access

 PRB2037003

</td><td>

TableUpgrade.update DictionaryReadOnlyOption throws NPE during source control install

</td><td>

The following error appears: 'java.lang. NullPointerException: Cannot invoke 'com.glide.update. ICollisionDetector .containsKey\(String\)' because 'collisionDetector' is null'.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Data Scale

 PRB1999432

</td><td>

The message 'Swarm64 CapabilityCheck capability is not supported on Glide' shouldn't be logged and should be removed/stopped

</td><td>

It shouldn't be logged as an error. It should be logged as info, which is normal and valid. It's not an error. It's a note recorded during startup and completely expected when connecting to a non-RaptorDB database. However, if this is Oracle DB, the message is unnecessary. This message should not be logged at all.

</td><td>

 

</td></tr><tr><td>

Database Persistence - WDF

 PRB2016712

</td><td>

There are performance issues when querying BigQuery tables

</td><td>

It can take over 20 seconds to load the history component \(interaction history\). In addition, the Activities table list view takes a long time to load.

</td><td>

 

</td></tr><tr><td>

Date Picker

 PRB2054724

</td><td>

A **Date** field \(glide\_date\) fails to save when the session language is French and the date format is dd-MMM-yyyy

</td><td>

The **Date** field \(glide\_date\) silently drops its value when the user's language is French and the date format is dd-MMM-yyyy. The **Date/Time** field \(glide\_date\_time\) on the same record saves correctly under identical conditions, indicating that this is a platform date-only picker/parser issue, not affecting the date-time parser.

</td><td>

1.  Create a table with one **Date** field \(glide\_date\) and one **Date/Time** field \(glide\_date\_time\).
2.  Set the instance and user date format to dd-MMM-yyyy.
3.  Open a Now Experience record page for the test table.
4.  In English, fill in both fields and save.

Observe that both values save correctly.

5.  Switch the user language to French.
6.  Open a new record.
7.  In French, fill in the **Date** and **Date\_time** fields.
8.  Save.
9.  Open an existing record.
10. Edit both fields.
11. Save.

 Expected behavior: Both the **Date** and **Date\_time** fields save/update correctly regardless of session language.

 Actual behavior: When filling in a new record, the **Date\_time** field saves correctly; the **Date** field isn't saved and stays empty. When editing an existing record, the **Date\_time** field also updates correctly; the **Date** field doesn't update and retains the old value.

</td></tr><tr><td>

Document Intelligence Unified Backend

 PRB2073063

</td><td>

Unbounded 300 DPI page render in MLServiceUtil. extractDataFromPDF exhausts node heap

</td><td>

 

</td><td>

1.  Create a single-page PDF with MediaBox and no extractable text layer, so detectPdfType classifies the page as scanned.
2.  Attach it to a record.
3.  Run a DocReader task definition with multimodal input enabled, so text\_only\_mode resolves to false.
4.  Inspect the heap.

 Observe that the render produces 7917x10250 pixels, which is 81.2 MP and about 325 MB as TYPE\_INT\_RGB, plus a second full-resolution copy from the PNG round trip.

</td></tr><tr><td>

Document Intelligence Unified Backend

 PRB2089285

</td><td>

The roles sn\_docintel.viewer and platform\_ml\_di.viewer should not contain the snc\_read\_only role

</td><td>

If any user inherits or contains the sn\_docintel.viewer and platform\_ml\_di.viewer roles, they would inherit the snc\_read\_only role. This would refuse the user to CREATE/WRITE ops on any table, which is likely restricting the user to complete READ/VIEW mode on the instance.

</td><td>

 

</td></tr><tr><td>

Edge Encryption

 PRB2037206

</td><td>

Form fails to load in Workspace when the encrypted string field contains line breaks

</td><td>

When a ServiceNow Workspace form contains an encrypted string field with line break characters \(such as carriage return / line feed\), the form fails to render and displays a blank page. Users are forced to manually refresh the page \(F5\) to load the form.

</td><td>

1.  Create an encrypted field \(string type\) on a custom table.
2.  Populate the field with content containing line breaks.
3.  Open the record in Workspace.

 Observe that the form displays as blank. It requires a page refresh \(F5\) to load.

</td></tr><tr><td>

Email Notifications

 PRB2054721

</td><td>

Notification bell behavior changed after an upgrade from Yokohama to Australia

</td><td>

Previously, when a new notification appeared, it would disappear after a while and no other notifications would be shown. After the upgrade, when a second notification appears and disappears, the first unread notification is displayed again.

</td><td>

 

</td></tr><tr><td>

Employee Taxonomy Framework

 PRB2107508

</td><td>

Add multi-Instance JWT minting API in the Content Taxonomy

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Flow Engine

 PRB2033276

 [KB3152048](https://hi.service-now.com/kb_view.do?sysparm_article=KB3152048)

</td><td>

Waiting flows that are cancelled don't cancel the queued up restart trigger/event

</td><td>

There was an architectural change in how future wait events are handled, introduced between Zurich and Australia. When a flow hits a 'Wait for Duration' action, the engine schedules a flow.fire event to resume the flow after the wait period expires. In both Zurich and Australia, this scheduled event is never cleaned up when a flow context is cancelled. The cancellation only marks the context as CANCELLED but doesn't remove the pending event. The difference between releases is where the future event is parked. In Zurich, the future event was stored in a sys\_trigger record. The actual flow.fire event in sysevent was only created at the time it was due to be processed. So for cancelled flows, the orphaned record was in sys\_trigger — not visible in sysevent. In Australia, the sys\_trigger intermediate step was removed. The flow.fire event is now created immediately in sysevent in a 'Ready' state, with a future 'Process On' date. It sits there until the scheduled time is reached. The underlying gap, cancelled flows leaving behind pending wait events, exists in both releases. The difference is that Australia's change made it visible: events now accumulate in sysevent in a 'Ready' state and are observable, whereas in Zurich they were parked in sys\_trigger and went unnoticed.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Flow Engine

 PRB2033890

</td><td>

Absolute transform doesn't work with comparators

</td><td>

When the Abs transform is applied, PillExpressionParser.java calls String.valueOf\(outputType\), where outputType is a Java Optional\[number\] instead of 'number'. The comparator then does a lexicographic \(text\) comparison. Abs\(499\) &gt; 50 compares '499' vs '50', but since four is greater than five, it returns false.

</td><td>

1.  Create a subflow.
2.  Create an input of type integer.
3.  Create an if block with the condition input greater than 50.
4.  Apply the math.absolute transform on the input \(Abs\(input\)&gt;50\).
5.  Add a log statement in the if block.
6.  Create another if block with the condition input greater than 50 and no transformations.
7.  Add a log statement in this block as well.
8.  Test the subflow by passing a number greater than 50.

 Observe that the first condition is evaluated to false \(and the second is evaluated to true, as expected\). The first condition should also evaluate to true.

</td></tr><tr><td>

Flow Engine

 PRB2077978

</td><td>

Adjust monitoring event frequency to trigger only once after 30 minutes

</td><td>

The monitoring event currently fires more frequently than necessary. Adjust the frequency so it triggers only once within a 30-minute window instead of the current cadence, to reduce unnecessary event/queue overhead.

</td><td>

 

</td></tr><tr><td>

Flow Engine

 PRB2081205

 [KB3228806](https://hi.service-now.com/kb_view.do?sysparm_article=KB3228806)

</td><td>

Restarting non-global flows fails with 'Flow object for 'scope\_sys\_id.flow\_name' does not exist'

</td><td>

A flow built directly in the Global scope restarts as expected; it is specifically flows in a real \(non-Global\) scoped app that fail.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Flow Engine

 PRB2082118

</td><td>

The uncached sys\_flow\_subflow\_plan query on every subflow invocation is inside a loop

</td><td>

When a parent flow calls the same subflow a certain amount of times in a ForEach/Do-Until loop, this produces the same number of uncached DB queries for the same plan record.

</td><td>

1.  Create a subflow with a single Log step.
2.  Publish it.
3.  Create a parent flow with a ForEach loop \(iterate over any list of 10 or more items\).
4.  Inside the loop, call the subflow.
5.  Wait for the completion to '= true'.
6.  Publish it.
7.  Run the parent flow with SQL tracing enabled.

 Expected behavior: sys\_flow\_subflow\_plan is queried once and subsequent iterations use cache.

 Actual behavior: sys\_flow\_subflow\_plan is queried once per iteration with a number of identical queries for the amount of iterations.

</td></tr><tr><td>

GlideAggregate API

 PRB1922184

</td><td>

Data isn't visible in the dashboard when using time series visualization and using keywords as a filter

</td><td>

The following error appears: 'Error: No Data Available. There is no data available for the selected criteria.' The issue doesn't occur with other visualizations.

</td><td>

 

</td></tr><tr><td>

Guided Tours

 PRB2096815

</td><td>

Unable to create tours on UI26 pages \(aiux/ui/&lt;table-name&gt;\_list.do\)

</td><td>

For https://&lt;instance-name&gt;.service-now.com/aiux/ui/incident\_list.do and https://&lt;instance-name&gt;.service-now.com/aiux/ui/list/incident, the underlying page for both of these URLs is the same, but the parsing logic fails to treat these URLs as the same context.

</td><td>

1.  Navigate to **Create new tour** page.
2.  Select **AI Experiences**.
3.  Paste this url: https://&lt;instance-name&gt;.service-now.com/aiux/ui/incident\_list.do \(with the instance name replaced\).

 Expected behavior: The **Create tour** button is enabled.

 Actual behavior: The **Create tour** button isn't enabled.

</td></tr><tr><td>

Horizon iFrame Component

 PRB2055428

</td><td>

Unable to render allow clipboard=write for the UIB iframe component

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Horizon iFrame Component

 PRB2094839

</td><td>

Unable to render 'allow clipboard-read' for the UI Builder \(UIB\) iFrame component

</td><td>

 

</td><td>

In the UIB iFrame component, manually add 'clipboard-read'.

 Observe that it isn't rendered in iFrame.

</td></tr><tr><td>

HR Integrations

 PRB2081919

</td><td>

hr-scoped-sp-ux-test .RCAPrivilegesIT is failing due to an RCA issue in the IntegrationPush TodoHelperSNC script include

</td><td>

This issue was observed in Brazil.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery Integrations Framework

 PRB2030952

</td><td>

Users with the admin role can view HR Case-related user information from the 'Email Log' table

</td><td>

Users with the admin role can view information such as the HR Case requester, assigned user, and watch list users.

</td><td>

1.  Create an HR Case.
2.  Send an HR Case-related notification.
3.  Log in as a user with the admin role.
4.  Check the 'Email Log' table.

 Observe that information such as the HR Case requester, assigned user, and watch list users can be viewed.

</td></tr><tr><td>

HR Service Delivery

 PRB2074969

</td><td>

HR Core ships record-read ACLs on 'sysapproval\_approver' but no field ACLs, blanking every field for approvers

</td><td>

RCAs should be generated to cover all possible tables for Query Generation and AI Data Explorer. The covered tables should come directly from what is configured for Query Generation entities. Also, all RCAs should be put into the if / &lt;target app scope&gt; / update folders as appropriate for each target scope in the application's metadata.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2081585

</td><td>

There are missing RCA's for the Now Assist AI Data Explorer

</td><td>

The HR Core record ACL evaluates and passes, but the 'Global' field wildcard 'sysapproval\_approver.\*' is not evaluated. The result is false because the granting scope \(HR Core\) has no field ACL for the engine to evaluate.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2086829

</td><td>

AI Search RAGRetrievalAPI can't access the HR Case **Description** field for non-admin users during retrieval, even when those users can read the field directly

</td><td>

AI Search's RAGRetrievalAPI can't access the HR Case **Description** field for any user who lacks the admin role. The affected users have legitimate read access to the underlying \[sn\_hr\_core\_case\] records and can read the **Description** field directly, yet RAGRetrievalAPI behaves as though the field is inaccessible for these users — and returns the wrong cases as a result. It appears the description is fully excluded from the retrieval. Because the wrong cases are returned, the description content is not considered during the semantic search that selects candidate records. This points to a field-level access-evaluation gap in the retrieval path: for non-admin callers, RAGRetrievalAPI fails to resolve the caller's actual read permission on the **Description** field and treats it as inaccessible, so the field is neither searched over nor returned. Admin callers, whose access resolves correctly, receive correct results — which is why the behavior is gated on the admin role rather than on real read permissions.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2089613

</td><td>

Add a reusable impersonation API in the global scope to be used by HR Service Delivery apps

</td><td>

 

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2091726

</td><td>

HR uptake of new scope main table 'sys\_email\_draft' and 'sys\_email\_draft\_attachment'

</td><td>

Admin users without access to the HR Case can read the related sys\_email\_draft and sys\_email\_draft\_attachment.

</td><td>

1.  Navigate to the 'admin' role.
2.  Remove all HR roles from its 'Contains Roles' related list.
3.  Impersonate as Fred Luddy \(who should only have the admin role and no HR roles\).
4.  Navigate to sn\_hr\_core\_case.list.
5.  Verify that Fred can't access any HR case.
6.  Impersonate as 'HR Admin' \(who has the HR admin role\).
7.  Navigate to HR Workspace /now/hr/agent/home.
8.  Open any HR Case record in the workspace.
9.  Open the email client by selecting **Compose Email** under **More Options** \(three dots\).

Observe that there's a 'sys\_email\_draft' record with the target set to the HR Case. The subject is set to the HR Case's 'number - short\_description'.

10. Validate that sys\_email\_draft can be accessed by 'HR Admin' by navigating to sys\_email\_draft.list.
11. Impersonate again as 'Fred Luddy'.
12. Navigate to sys\_email\_draft.list.

 Expected behavior: Admin users that don't have access to the HR Case should not be able to read any related sys\_email\_draft or sys\_email\_draft\_attachment.

 Actual behavior: Admin users without access to the HR Case can read the related sys\_email\_draft and sys\_email\_draft\_attachment.

</td></tr><tr><td>

HTML Field Type Editor

 PRB1768733

</td><td>

The HTML field shows as changed even though no changes occurred

</td><td>

The HTML field shows as changed without changes being made in 'History' &gt; 'Calendar'. There are no user updates to the **Rich\_description** field, but a sys\_history\_set update record appears.

</td><td>

1.  Navigate to any open incident form view.
2.  Select **Configure** &gt; **Form Layout**.
3.  Add a field \(for example, **Rich Description**\) with HTML type.
4.  Save.
5.  Create a sample record.
6.  Navigate to Scripts - Background.
7.  Run a test script.
8.  Navigate to the incident just created via the background script.
9.  Update some field \(for example, **Caller**, **Description**, etc.\).
10. Save.
11. Select **History** &gt; **Calendar**.

</td></tr><tr><td>

Identity

 PRB2081645

</td><td>

The job 'IAM Generate Federated ID for Table-sys\_user' causes a lock timeout

</td><td>

It's caused by the job ' 'IAM Generate Federated ID for Table-sys\_user', as it's running an update on the sys\_user table with a massive record. It also locks up another API call which has an update on the same table. It's better to cut this update into smaller batches to avoid the lock issue.

</td><td>

 

</td></tr><tr><td>

Instance Data Replication \(IDR\)

 PRB2082113

</td><td>

When the producer replication set is deactivated, the consumer replication 'active' flag is not set to false

</td><td>

 

</td><td>

1.  Have active producer and consumer replication set.
2.  Deactivate the producer.

Observe the consumer XML.


 Expected behavior: 'Active' is 'false'.

 Actual behavior: 'Active' is 'true'.

</td></tr><tr><td>

Knowledge Management

 PRB2083677

</td><td>

Embedded videos added through 'Insert/Edit Media' are removed from Knowledge Base \(KB\) articles and don't render in Service Operations Workspace \(SOW\)

</td><td>

Embedded videos don't appear in KB articles Service Operations Workspace even after pasting the embed code from the video in the Insert/Edit Media modal in the editor.

</td><td>

1.  Open Service Operations Workspace.
2.  Open the list menu.
3.  Navigate to **Knowledge** &gt; **All published articles** &gt; **New**.

Observe that the new kb\_knowledge Edit form opens in SOW.

4.  Fill in all the mandatory fields.
5.  In the article body, use the editor.
6.  Select **Insert/Edit Media**.

Observe that the Insert/Edit Media modal opens.

7.  Select the 'Embed' tab.
8.  Paste the embed code from the video.
9.  Select **Save**.
10. Save the knowledge record.
11. View the article by selecting **View Article**.

 Notice that the embedded view does not show in SOW.

</td></tr><tr><td>

Knowledge Management

 PRB2100264

</td><td>

sn\_genai\_platform true-up install failure due to sn\_generative\_ai dependency version mismatch in base instance apps

</td><td>

When attempting to install the trued-up version of the sn\_genai\_platform app, the installation fails. Going into the Application Manager's activity log shows: sn\_generative\_ai needs to be procured from store — 15.1.1. The version trued up \[sn\_generative\_ai\] in base instance apps differs from the app versions \[sn\_generative\_ai\] on other instances. The dependency links don't match between base instance apps and the trued-up app records. The dependency-version true-up was missed and only the app record itself got trued-up to a version that doesn't match its declared dependency.

</td><td>

 

</td></tr><tr><td>

Licensing Entitlement Engine

 PRB2093748

</td><td>

Review RVACLs on Stats API and GraphQL Aggregate API Calls LE

</td><td>

The Stats API and GraphQL API enforce Report View ACLs in scenarios where they previously didn't. For example, a user who previously received full results from these APIs may now see fewer results, because they lack a Report View ACL granting access to the data.

</td><td>

 

</td></tr><tr><td>

List Administration

 PRB2011679

</td><td>

List data broker transform throws an error when attempting to destructure a null object

</td><td>

 

</td><td>

1.  Navigate to **SOW** &gt; **List** &gt; **Incidents - All**.
2.  In the browser developer tools network tab, find the /now/uxf/databroker/exec call that retrieves the list.
3.  Select and hold \(or right-click\) the request.
4.  Select **Copy as fetch**.
5.  Paste the fetch in the console.
6.  Modify the 'Table' property to pass an empty string or null value.
7.  Press Enter to send the request.
8.  Return to the network tab.

 Observe the error in the new request.

</td></tr><tr><td>

List Administration

 PRB2020153

</td><td>

The tab view and list view aren't working correctly

</td><td>

 

</td><td>

1.  Open a form \(for example, the Incident Form\).
2.  Add a 'Problem' tab to the Related Lists.
3.  Select the 'Problem' tab.
4.  Select and hold \(or right-click\) to configure.
5.  Select **List Control**.
6.  Select the **Omit columns if empty** option.
7.  Submit and save.
8.  Navigate to the Incident Form.
9.  Open the avatar.
10. Select **Preferences**.
11. Disable **Organize form sections and related lists into tabs in classic forms**.
12. Enable it again.

 Observe that the Related Lists aren't tabbed anymore.

</td></tr><tr><td>

List Administration

 PRB2104857

</td><td>

**Global Delete** UI actions aren't uptaking the latest changes

</td><td>

'\[Glide\] Support base instance delete action' was fixed as part of the UI16 parity effort for UI26. These changes migrate the delete-confirm UI page into a core-ui widget, which required changes to the UI action files on Glide. After the Glide changes made it in, remote instances were not picking up the fix \(regardless of mod count increases\) and therefore causing the new delete widget to fail. Upon investigation, the UI actions that got updated on Glide had duplicate files with the same sys\_id and global scope on app-cmdb. The duplicate files from CMDB get installed after Glide as plugins, so mod counts were ignored and Glide changes overridden. For these changes to get picked up, two requirements must be met on the new fix: first, CMDB deletes the duplicate files that are overriding the changes on Glide and second, the files need to get a mod count increase so the instances can install the new version.

</td><td>

 

</td></tr><tr><td>

List Filters

 PRB2031646

</td><td>

Mixed language text is displayed in the filter

</td><td>

When the session is in a language other than English, the pop up invoked from the list filter controls displays text in English.

</td><td>

1.  Provision a Zurich instance with the I18N: Brazilian Portuguese Translations plugin installed.
2.  Open the System Preferences.
3.  Switch the language to Portuguese.
4.  Open Service Operations Workspace.
5.  Select the **List** icon.
6.  Open any interaction.
7.  Select the filter control **x filtros**.

 Observe that there is English text content, such as 'Generate filters', when it should be in Portuguese, such as 'gerar filtros'.

</td></tr><tr><td>

Machine Identity Access Control

 PRB1991942

</td><td>

When trying to set up Machine Identity Access control for write access on a Table API to the 'Incident' table, the API account can create incidents, but if it tries to write to the **Comments** or **Work\_notes** fields, an error is seen

</td><td>

The message: 'Error occurred while setting field 'comments' with value testing', 'detail': 'com.glide.security .mi.access\_control. MachineIdentityAccessException: Failed machine identity validation for table sys\_attachment'.

</td><td>

 

</td></tr><tr><td>

MID Server

 PRB1982535

</td><td>

An agent isn't going down when invalid characters are appended with the API key in the acc.yml file

</td><td>

 

</td><td>

1.  Install the Agent on the instances of Australia versions.
2.  Set up ACC and ACC-M.
3.  Navigate to the Virtual Machine where the Agent is installed.
4.  Append some random characters with the existing API key in the acc.yml file.
5.  Restart the Agent from services or from the instance.
6.  Verify whether the Agent goes down or not.

</td></tr><tr><td>

Mobile Platform

 PRB2090163

</td><td>

Unable to reach MobileAIUXUtils from scoped context

</td><td>

When calling SNC.MobileAIUXUtils. setExperienceSwitchEnabled from a scoped context, it is not accessible.

</td><td>

Call SNC.MobileAIUXUtils. setExperienceSwitchEnabled from a scoped context.

 Expected behavior: The sys\_properties record is created and set to true or false based on the values passed in.

 Actual behavior: The function isn't available and no property is created.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2092679

</td><td>

The KB MMS Job gets recreated without reading from stored results

</td><td>

Checking out a KB article sends its unchanged attachments to MMS again. Checking it out copies the attachments onto the new version as new sys\_attachment rows, and the MMS upload rule treats each copy as a new upload.

</td><td>

Move the KB to the states Publish &gt; Checkout &gt; Publish.

 Observe the duplicate job creation.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2104952

</td><td>

MMS Glide update

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Next Experience All Menu

 PRB2091536

 [KB3159690](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159690)

</td><td>

The Next Experience 'All' menu fails or takes longer to load

</td><td>

The issue occurs in Zurich, Australia, and Brazil.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB1997428

</td><td>

There's an incorrect CSS variable in .menu-item-header:hover .label

</td><td>

In the application menu, an incorrect CSS variable is used for the label for the :hover state. As a result, the application menu is unreadable. For the hover state, --now-unified-nav \_menu-item--color is used, even though the correct variable --now-unified- nav\_menu-item-- color--hover already exists for this purpose.

</td><td>

 

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2027423

</td><td>

When Next Experience is disabled, navigation from a UXF page fails and opens a new tab instead of the expected form due to missing route configuration in the experience context

</td><td>

When users turn off the Next Experience, selecting certain buttons \(such as **New**\) doesn't open the expected page. Instead, it opens a blank or incorrect page in a new browser tab, causing confusion and disrupting normal workflow.

</td><td>

1.  Log in to an Australia instance.
2.  Navigate to **User Menu** &gt; **Preference** &gt; **User Experience**.
3.  Turn off Next Experience.
4.  Navigate to change\_request.list.
5.  Select **New** to create a change.
6.  Select the **Normal** change.
7.  Select **Continue**.

 Expected behavior: The change form opens.

 Actual behavior: A new tab opens, but not the change form.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2039347

</td><td>

Pop-up modals for elements in the Next Experience banner are misaligned to the icons

</td><td>

This issue occurs in Australia.

</td><td>

1.  Log in to an Australia instance
2.  From the banner, select the **Notifications Bell** or the **PA** icon

 Observe that the pop-up modal expands down from the **Domain** icon or the search bar, not the icon that was just selected.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2057599

</td><td>

Navigation from the action button doesn't work

</td><td>

No navigation occurs or the expected page doesn't load.

</td><td>

1.  Open the application or webpage containing the action button.
2.  Select the action button intended to trigger navigation.

 Observe that no navigation occurs or the expected page doesn't load.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2077076

</td><td>

In NextWave, the voice input keyboard shortcut doesn't work when the Otto panel is open

</td><td>

 

</td><td>

1.  Log in to an instance.
2.  After loading, press Opt + Shift + V.

Observe that Otto opens with voice input enabled.

3.  After speaking the question, submit the query.
4.  When Otto is open, press the shortcut again.

 Observe that the voice input doesn't activate.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2090838

</td><td>

'Say hello to ServiceNow Otto' pop-up appears over the Clone Admin Console authentication flow, disrupting the auth flow each time

</td><td>

The pop-up has no persistent dismiss option and it reappears on reload/reflow of the page. The portal-only system property doesn't suppress it in this flow.

</td><td>

1.  Trigger the Instance Clone authentication flow \(Clone Admin Console\).

Observe that the 'Say hello to ServiceNow Otto' pop-up renders over the auth UI.

2.  Attempt to dismiss it.

 Observe that the pop-up has no persistent dismiss option and it reappears on reload/reflow of the page.

</td></tr><tr><td>

OAuth

 PRB2036247

</td><td>

The user is not able to perform a cookie exchange on an aiuxpod instance

</td><td>

An authentication error occurs when the user attempts to log in to the aiuxpod instance.

</td><td>

 

</td></tr><tr><td>

OAuth

 PRB2073238

 [KB3148183](https://hi.service-now.com/kb_view.do?sysparm_article=KB3148183)

</td><td>

Model Context Protocol \(MCP\) clients that do strict issuer validation can't connect to the ServiceNow MCP Server

</td><td>

Due to an issue in which the protected resource metadata for the MCP includes the resource path in the authorization server URL, there's an issuer mismatch in which Glide is the authorization server. Furthermore, Glide doesn't advertise any metadata at the base metadata path \(https://&lt;instance&gt;.service-now.com/well-known/oauth-authorization-server/\).

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

OAuth

 PRB2095958

</td><td>

Whenever someone experiences node switch and the first request their browser makes is $uxapp.do, they can't use employeeworks until they log out

</td><td>

 

</td><td>

 

</td></tr><tr><td>

On-Call Scheduling

 PRB2024542

</td><td>

The new 'Trigger Engine Handler' subflow can execute before the triggering record is committed

</td><td>

This causes a silent trigger rule processing failure.

</td><td>

Run the verifyRTREscDetailsForSMS test 5–10 times.

 Observe that the test fails intermittently with 'trigger\_rule\_wf\_context not found'.

</td></tr><tr><td>

OneExtend

 PRB2056072

</td><td>

When an agent runs a skill, there is no control on the skill chain time out

</td><td>

If it's changed in one\_api\_service \_plan\_feature, it might reset after the changes.

</td><td>

 

</td></tr><tr><td>

OneExtend

 PRB2082859

</td><td>

Script-include capabilities routed via FDIH engine throw FlowObjectAPIException, breaking Virtual Agent \(VA\) sensitive-data masking and blocking all outbound messages

</td><td>

There is a Virtual Agent outage whenever 'Requester to VA' sensitive-data masking is enabled in Data Privacy, because that feature synchronously invokes a script-include-backed capability on every single outbound VA message. When that capability call errors, the exception propagates uncaught up through the message-masking pipeline into MessageServerProxy .enqueueAMBMessage\(\), so the outbound message is never delivered to the client. Users see 'This message is unable to be sent' starting with the very first bot message, and the conversation never progresses—it remains stuck Open indefinitely.

</td><td>

1.  Provision an instance with an active http\_connection record that has an empty connection\_alias and use\_mid=true.
2.  Execute any OneExtend/GenAI capability backed by a script include \(api\_type= sys\_script\_include\) in sync mode.

 Observe that the notification 'This Message is unable to be sent' appears from the first bot message onward.

</td></tr><tr><td>

OneExtend

 PRB2087863

</td><td>

Sync raw value only for definition name and capability name

</td><td>

Capability definitions with translated names fail to execute against the LLM proxy whenever metadata sync runs under a non-default-language session. The translated name value \(sent as an HTTP header\) can contain non-ASCII/special characters that HTTP headers reject, causing the LLM proxy call to fail.

</td><td>

 

</td></tr><tr><td>

OneExtend

 PRB2121845

</td><td>

When an agents calls a skill, then calls another skill, the sub components don't get triggered

</td><td>

When the agent calls a skill, calls another skill, then calls a script, the script call \(or any other component\) doesn't happen. When triggering the parent skill from skill kit, it works.

</td><td>

 

</td></tr><tr><td>

Performance Analytics

 PRB1989421

</td><td>

Platform Analytics's historical data collection is overriding the indicator score even when 'Collect Indicator' is set to 'False'

</td><td>

When users attempted to perform a historical collection solely for the breakdown items, without collecting the indicator scores themselves by setting 'Collect Indicator' to 'false' and excluding all other breakdowns from the collection, they encountered several issues. The most critical problem was the creation of duplicate scores, which caused the indicator to either error out or reference an empty score record. Additionally, for some indicators, setting 'Collect Indicator' to 'false' did not behave as expected. Instead of collecting only the specified breakdown, the system collected the indicator score itself while completely ignoring the intended breakdown in the collection process.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Component API

 PRB2065499

</td><td>

PostgreSQL Column related error messages appear when accessing the dashboard

</td><td>

The following error appears whenever the dashboard library page is accessed: 'DASHBOARD\_ABSTRACT\_PROVIDER: Error loading dashboardsowner group: org.postgresql. util.PSQLException: The column name sys\_user\_group.name was not found in this ResultSet.: org.postgresql.jdbc .PgResultSet.findColumn \(PgResultSet.java:3121\)'.

</td><td>

1.  Provision an instance on raptor DB with the PA Premium plugin installed.
2.  Create any dashboard.
3.  Set the dashboard's owner to a group.
4.  Run the 'PA Indicator Recommendation Calculator Job' \(Execute Now\).
5.  Check the syslog filtered on message LIKE DASHBOARD\_ABSTRACT\_PROVIDER.

 Observe that the error appears.

</td></tr><tr><td>

Platform Analytics Dashboard

 PRB2054112

</td><td>

Filters with default values aren't applied when a dashboard is loaded for the first time

</td><td>

The default value filter isn't applied when the user opens the dashboard. If the user switches tabs, then the filter is applied.

</td><td>

1.  Create a dashboard.
2.  Add bar or pie charts to different tabs in the dashboard.
3.  Add a filter and select a default value. \(For example, if the widgets are on the incident table, then add a filter on the **State** field and select 'New' as the default value.\)
4.  Share this dashboard with an itil user.
5.  Impersonate the itil user.
6.  Open the dashboard.

 Observe that the default value filter isn't applied.

</td></tr><tr><td>

Platform Analytics Filters

 PRB2052359

</td><td>

Filter preferences are received after the filter components have connected

</td><td>

The filterConfigurations from user preferences are received after the filter components have connected, by which point some visualizations have already fetched and rendered unfiltered data.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2066117

</td><td>

AbstractMigrator holds the reference to the last migrated/processed dashboard layout

</td><td>

The evaluateScript calls leave variables of about 40 MB dashboards/dashboard JSON retained by the evaluator.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2081175

</td><td>

Setting glide.par.coreui .migration.new\_coreui \_artifacts\_created to 'true' causes PAR dashboard deletion during re-migration

</td><td>

Dashboards that were migrated successfully are deleted when re-running the migration.

</td><td>

1.  Create a Core UI dashboard \(pa\_dashboards\).
2.  Open the Migration Center and run the content migration.
3.  After the migration is complete, activate all migrated content.
4.  Open System Properties.
5.  Set glide.par.coreui. migration.new\_coreui \_artifacts\_created to 'true'.
6.  Return to the Migration Center.
7.  Re-run the content migration.

 Expected behavior: Re-running the migration should not delete dashboards that have already been successfully migrated.

 Actual behavior: The previously migrated Core UI dashboard is deleted during re-migration.

</td></tr><tr><td>

Platform Runtime

 PRB2080757

</td><td>

The 'Regions' attributes are missing on a form when users create a Dynamic Translation connection

</td><td>

An error displays.

</td><td>

 

</td></tr><tr><td>

Playbook Experience Core

 PRB1975947

</td><td>

The record generator activity title doesn't translate after language translation

</td><td>

 

</td><td>

1.  Download Dynamic Translation and a couple languages in the instance.
2.  Set up Guided Playbook layout in the instance.
3.  Open the URL to preview.
4.  Change the language preference to a language other than English.
5.  Trigger the playbook.
6.  Change the language preference to English.

 Expected behavior: The title of the first activity \(record generator\) is translated to English.

 Actual behavior: The title of the first activity \(record generator\) isn't translated.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2019873

</td><td>

For playbook activities, the auto-complete and drop-down options are missing for configurable fields under the 'Automation' tab

</td><td>

.

</td><td>

1.  Create a playbook in Workflow Studio.
2.  Add the following activities to the playbook:
    -   Create New Record Activity \(configuring for a 'Group Member' record\)
    -   Update Record Activity \(configuring for a 'Requested Item' record\)
    -   Ask for Approval Activity
3.  Navigate to the 'Automation' tab for each of these activities.

 Observe that there are discrepancies, such as missing auto-complete and drop-down options, and incorrect field types.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2072254

</td><td>

No Playbook activities are displaying in Playbook Launcher \(Record Generator\)

</td><td>

There is a single line in the stepper section of a Playbook when users land on the Playbook. Usually all the steps should be visible, but after filling the first step details and selecting 'continue', all steps in the stepper are visible.

</td><td>

1.  Impersonate a user.
2.  Navigate to partner portal \(/partner\).
3.  **Create** &gt; **Create Quote**.

 Expected behavior: All playbook activities are displayed before Playbook launches.

 Actual behavior: Only the launcher activity is displayed. All other activities are hidden.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2075258

</td><td>

ConcurrentModificationException comes when two concurrent playbook executions are created

</td><td>

When two records are created together for playbook execution, it tries to race for the creation of activity contexts, resulting in one of the playbook execution records erroring out.

</td><td>

1.  Create a playbook with a trigger on the record creation.
2.  Attempt to create two records simultaneously using JSON API or Scriptable API 3.

 Expected behavior: Both playbooks run normally.

 Actual behavior: One of the playbook execution records errors out.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2096921

</td><td>

The Playbook fails to load 'Error fetching playbook' for playbooks with 'After specific stages' once a Playbook Experience record generator has previewed them, and an NullPointerException \(NPE\) occurs in isOnIdealPath

</td><td>

The NullPointerException shows 'Cannot invoke 'Activity.isLaneStartActivity\(\)' because 'activity' is null.' The PlaybookContextQuery catches it as 'Error fetching playbook', and the whole playbook response is empty, including the intake. This issue is found in Brazil instances, but works as expected in Australia because isOnIdealPath is not in that build.

</td><td>

1.  Open a thunder devsnc instance.
2.  Select Opportunities.
3.  Navigate to **Grant Program 1** &gt; **Apply now**.
4.  Complete the 'Answer eligibility question' activity with the answer 'Yes' to all the questions.
5.  Navigate to **Next**&gt; **Start Proposal**.

Notice that in portal, after selecting **Start proposal**, the case \(GPR…\) is created but the playbook area stays blank. The message 'There are no playbooks available' occurs in the workspace.


 Expected behavior: The playbook renders with all stages and activities, as it does on Australia.

 Actual behavior: There is a blank playbook panel in portal. The message 'There are no playbooks available. Please contact your system administrator.' occurs in the workspace. An NPE occurs in the syslog: 'GraphQL API - GlideGraphQL: Exception encountered processing path: /GlidePlaybookContext\_Query /getPlaybookContexts ByParentRecord - Error fetching playbook \(no cause logged\).'

</td></tr><tr><td>

Process Mining Workspace

 PRB2091109

</td><td>

The **Finding Condition** field drop-down list allows journal-type fields, causing the save to fail with the generic message 'Finding Condition save failed'

</td><td>

When configuring a rule-based finding definition's start/end condition \(snProminRuleBased FindingsConnected &gt; saveFindingDefs\), the condition builder's field drop-down list lets the user select journal-type fields on the target table \(for example, comments on sn\_customerservice\_case\). However, promin\_finding \_def\_condition doesn't support journal fields as condition fields. ProminAllowedColumns .\_getInternalTypes\(\) only allows choice, string, boolean, integer, reference, workflow, and glide\_date\_time for promin\_finding \_def\_condition \(unlike promin\_activity\_def, which explicitly allow lists journal\_input\). The 'Business Rule Validate' allowed fields are selected on promin\_finding \_def\_condition. The insert for a journal field is correctly aborted, but the failure only surfaces to the user as a generic success: false / 'Finding Condition save failed' from saveFindingDefs. There's no indication of why or which field is invalid.

</td><td>

1.  Open guided setup / condition builder for a rule-based finding definition on sn\_customerservice\_case.
2.  Set an end condition of type PROPERTY, field = comments \(or any journal field\), and predicate = ANY.
3.  Navigate to **Save** &gt; **Mutation**.

 Expected behavior: The field drop-down list in the condition builder filters out journal-type fields upfront \(mirroring the server-side allow list in ProminAllowedColumns\) so an invalid field can't be selected in the first place. This is consistent with how the platform's own 'Grouping is automatically turned on for textual or journal fields' note treats journal fields differently in the Activity Definition step.

 Actual behavior: It returns success:false, with the following message: 'Finding Condition save failed'. There's no field-level guidance.

</td></tr><tr><td>

Process Mining Workspace

 PRB2095452

</td><td>

Sample mining is blocked for sub-prod instances

</td><td>

Process Mining lets sub-production instances to sample mine. The use case is that a user gets in touch with Process Mining using the evaluation projects, and when the user needs some unique analysis, it is nice to have the option of them cloning to sub-prod with audit log data included to accommodate those scenarios in the sales cycle. The last couple of months, ServiceNow has been closing sub-production instances that were labeled as 'open'. An open instance doesn't check for licenses, where a closed instance does. Many sub-production instances are now blocked.

</td><td>

1.  Navigate to a sub-prod instance that is closed.
2.  Try to sample mine.

 Observe that the mining fails.

</td></tr><tr><td>

Project Management

 PRB2033720

</td><td>

Duplicate cost plan breakdown records are created

</td><td>

When a cost plan is created or updated, the system needs to find or create a task-type breakdown record in the cost\_plan\_breakdown table for each fiscal period and expense type combination. The logic for this lives in PPMRollup RecordFinder. findOrCreate RollupRecord ForEntity\(\). The method works as follows: Query cost\_plan\_breakdown for a record matching task + fiscal\_period + expense\_type + breakdown\_type. If no record is found, insert a new one. These are two separate database operations with no locking between them. When two threads execute this logic concurrently for the same cost plan and fiscal period — which happens when a Flow Designer flow triggers cost plan creation actions in parallel, or when two events \(resource\_plan .update\_cost\_plan\) are fired simultaneously for the same resource plan — both threads perform the existence check at the same time, both find zero records, and both proceed to insert. Since there is no unique constraint on the cost\_plan\_breakdown table for the combination of task + fiscal\_period + expense\_type + breakdown\_type, both inserts succeed and two identical logical records are created. The DB logs from the instance show two INSERT statements into cost\_plan\_breakdown for the exact same task, fiscal\_period, and expense\_type, executed two milliseconds apart on two separate scheduler worker threads \(worker.4 and worker.6\) in different transactions.

</td><td>

 

</td></tr><tr><td>

Project Management

 PRB2074908

</td><td>

The Planned End Date and Duration don't revert after moving and reverting the planned start date

</td><td>

After changing and reverting the Planned Start Date on a project, the Planned End Date and Planned Duration don't recalculate to their original values. The issue stems from the project constraint date not updating, causing child tasks and rollup dates to remain pinned.

</td><td>

1.  Open a BPI Dev instance.
2.  Create a project.
3.  Import the MSP file.
4.  Verify the initial values:
    -   Planned Start Date: 06/02/2026 08:00:00
    -   Planned End Date: 10/05/2026 12:00:00
    -   Planned Duration: 86 Days 4 Hours
5.  Use the 'Move project' function to change the Planned Start Date to  06/08/2026  08:00.

Observe that the Planned End Date becomes  10/12/2026  13:00 and the Planned Duration becomes  90  Days  4  Hours.

6.  Use the 'Move project' function again to revert the Planned Start Date to  06/02/2026  08:00.

 Expected behavior: The Planned End Date returns to 10/05/2026  12:00 and Planned Duration returns to  86  Days  4  Hours.

 Actual behavior: The Planned End Date remains  10/12/2026  13:00 and Planned Duration shows  94  Days  4  Hours.

</td></tr><tr><td>

Reporting

 PRB2089532

</td><td>

Read-only report viewer link isn't visible

</td><td>

When sharing in report designer, the read-only report viewer link isn't visible.

</td><td>

 

</td></tr><tr><td>

Server-side scripts

 PRB2093303

</td><td>

KittyScript should check the function provenance on a call target

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2052356

 [KB3157750](https://hi.service-now.com/kb_view.do?sysparm_article=KB3157750)

</td><td>

When web embeddables are turned on, UXF dependency assets are unavailable for a dependent component

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Portal

 PRB2054374

</td><td>

Properties marked as 'display read only' are editable on Service Portal

</td><td>

When a property is marked as 'display read only', it properly displays as read-only in UI16, but remains editable when viewed in the Service Portal.

</td><td>

1.  Add or modify a property to a table \(for example, incident\).
2.  Configure the 'Read only option' to be 'Display Read Only'.
3.  Open the record in UI16.
4.  Confirm that the property properly displays as read-only.
5.  Open the same record in Service Portal \(id=form, etc.\).

 Expected behavior: The property is displayed as read-only, like it is in UI16.

 Actual behavior: The property is displayed as editable.

</td></tr><tr><td>

Service Portal

 PRB2063295

</td><td>

The user preference widget isn't working correctly when a user changes their language on the Employee Center

</td><td>

When selecting the language immediately above the currently selected language, the change isn't applied on the first attempt. The language is updated only after selecting it again or refreshing the page. However, selecting the language immediately below the current selection works as expected on the first attempt.

</td><td>

1.  Log in to an instance.
2.  Impersonate the System Administrator user.
3.  Navigate to the Employee Center \(ESC\) Portal.
4.  Select the **Profile** icon.
5.  Scroll down to the language preference.
6.  Open the language drop-down list.
7.  Select the language immediately above the currently selected language.

Observe that the language doesn't change on the first attempt.

8.  Select the same language again or refresh the page.

Observe that the language is updated.

9.  Select the language immediately below the currently selected language.

Observe that the language changes successfully on the first attempt.


 Expected behavior: The selected language is applied immediately on the first attempt, regardless of which language is selected.

 Actual behavior: When selecting the language immediately above the currently selected language, the change isn't applied on the first attempt. The language is updated only after selecting it again or refreshing the page. However, selecting the language immediately below the current selection works as expected on the first attempt.

</td></tr><tr><td>

Session Management

 PRB2051647

</td><td>

claimSessionSync\(\) crashes with ISE on invalidated-but-non-null HttpSession, silently canceling REST transactions with HTTP 200

</td><td>

In Transaction.claimSessionSync\(\), when getHttpSession\(\) returns an invalidated-but-non-null HttpSession—retrieved from Glide's SyncedSessions cache during a race with Tomcat's background session reaper — the null check at line 3421 is bypassed. SessionEscrow.forHttpSession\(\) correctly detects the invalid session and returns NULL\_SESSION\_ESCROW, but this signal is not acted upon. recordRequestInSession\(\) is called with the same invalidated session and throws 'IllegalStateException: Session \[...\] has already been invalidated'. The transaction is silently cancelled in the catch block \('cancel\(\)' + 'setClaimed\(\)'\), 'asyncContext.complete\(\)' is called with no response body written, and Tomcat sends HTTP 200 OK by default. The caller believes the request succeeded.

</td><td>

 

</td></tr><tr><td>

Session Management

 PRB2087070

</td><td>

'glide.gig.client.endpoints' in the deny list causes a 'skipped error' during upgrade and prevents base instance sys properties from being installed

</td><td>

During cloning, if the source instance has glide.gig.client.endpoints sys properties set, and the destination \(target\) does not, this sys property may be copied from source to target. This configuration is instance specified and should not be cloned.

</td><td>

Upgrade from Australia Patch 5 to Australia Patch 6.

 Observe the skipped error in the upgrade history.

</td></tr><tr><td>

Sidebar \(Family Release\)

 PRB2009353

</td><td>

The base instance repeat value for the sidebar notification events process is excessive

</td><td>

The job is set to run on all active nodes every two seconds. If there are 33 nodes, then it checks for new events 16.5 times every second. This is an excessive amount for base instance behavior.

</td><td>

 

</td></tr><tr><td>

Software Asset Management

 PRB2100419

</td><td>

App sn\_audit\_response fails to upgrade to true-up version 2.0.6 due to a scope ID mismatch

</td><td>

2.0.6 declares a dependency on a scope called sn\_audit\_workspace. That scope can't be resolved on this instance because the Audit Workspace app is registered under the scope sn\_audit\_ws. The whole app load aborted, and sn\_audit\_response stayed on 2.0.1.

</td><td>

 

</td></tr><tr><td>

Software Entitlements

 PRB1961409

</td><td>

Accept the PPN suggestion 'Accept message' issue for SAMP

</td><td>

The message is confusing since the PPN is accepted. It should be an info message, not an error.

</td><td>

1.  Create a custom publisher/product/ppn /dmap/software models/ entitlements.
2.  Create a PPN suggestion.
3.  Accept the suggestion.

 Observe that the message displays.

</td></tr><tr><td>

Software Models

 PRB2002367

 [KB2837313](https://hi.service-now.com/kb_view.do?sysparm_article=KB2837313)

</td><td>

A discovery model to a software model matching job doesn't update the latest log properly

</td><td>

Currently, the 'SAM - Discovery Model to Software Model matching' job picks the latest record in samp\_job\_log by the highest number. If the log numbers are corrupted and the one with the latest created date doesn't have the highest number, the job updates an older log.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Stream Connect Core

 PRB2081573

</td><td>

MessageRetryJob never retries undelivered messages whose sc\_topic\_alias resolves to a Hermes topic \(V3 Hermes-via-alias\)

</td><td>

MessageRetryJob.execute\(\) is supposed to retry both Direct Kafka messages and Hermes \(V3, via topic alias\) messages per its own inline comment, 'Try all direct kafka messages and V3 Hermes messages'. It only builds two queries against sys\_undelivered\_messages: sc\_topic\_alias IN \(the set of Direct-Kafka-backed alias sys\_ids returned by SCTopicRepository. getDirectKafkaClusterMap\(\)\) and sc\_topic\_alias ISEMPTY \(older V2 Hermes messages with no alias at all\).

</td><td>

1.  Create a Stream Connect producer/flow that sends via a sc\_topic\_alias, whose underlying topic is Hermes-backed \(such as SCHermesTopic, not in sys\_kafka\_direct\_topic\).
2.  Force a delivery failure so a row lands in sys\_undelivered\_messages with sc\_topic\_alias populated pointing at that Hermes-backed alias.
3.  Let MessageRetryJob run \(scheduled job in glide-ih-kafka\).

Observe that for execute\(\) \(MessageRetryJob.java:70-82\), the row value sc\_topic\_alias is not in the Direct-Kafka-only set returned by SCTopicRepository .getDirectKafkaClusterMap\(\) \(SCTopicRepository .java:135-148\), and sc\_topic\_alias is not empty either, so the row matches neither of the two queries built in execute\(\).


 Observe that the row is never passed into retryMessagesForACluster\(\) and is never resent or removed. It remains in sys\_undelivered\_messages indefinitely across every job run.

</td></tr><tr><td>

System Events

 PRB2096831

</td><td>

Add a lower bound to the runtime of events for Threadpool admission

</td><td>

For now, there's only an upper bound threshold beyond which the events are rejected from the Threadpool admission for in memory processing. There's a need to add a lower bound also for the runtime below. The events shouldn't be admitted into the threadpool queue and should process as usual, flow events through jobs.

</td><td>

 

</td></tr><tr><td>

System Import Sets

 PRB2052677

</td><td>

Com.glide.db.StatementBatcher functionality doesn't work as expected

</td><td>

Statements should be added to DMLActionBatcher via GlideRecord, similar to the existing StatementBatcher convenience method, glideRecord.insert Batched\(statementBatcher\).

</td><td>

1.  Enable the localhost logging to check log statements.
2.  Set glide.db.trace to true.
3.  Navigate to **System Import** &gt; **Data sources**.
4.  Create a data source of type 'Custom Load' by script.
5.  Set 'Use batch import' to true.
6.  Insert 100 records.
7.  Select the load records.

 Observe that the functionality doesn't work as expected.

</td></tr><tr><td>

System Import Sets

 PRB2054220

</td><td>

Use DMLActionBatcher instead of StatementBatcher to process batched records on import sets

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

System Update Sets

 PRB2031247

</td><td>

The update set install tracking captures a store app as 'plugin' instead of 'application' for admins without elevated privileges

</td><td>

 

</td><td>

1.  Log in as an admin without elevated privileges.
2.  Find a store app with a v\_plugin row where the 'state' is blank and 'entitled = not\_applicable' \(for example, sn-app-analytics-center or scope sn\_analytics\_cen\).
3.  Check the type produced by the capture logic.

Observe that the result is plugin.

4.  Log in as a user with elevated privileges.
5.  Check the type produced by the capture logic again.

Observe that the result is 'application'.

6.  Log in as an admin without elevated privileges again.
7.  Add the app to a global, in-progress update set.
8.  Enable application installation tracking through the update set.

Observe that the created sys\_upgrade\_plan\_item has type=plugin with a version.

9.  Retrieve or preview the update set on a target instance.

 Observe that the preview says: 'Plugin &lt;id&gt; already active on the instance'. The only option is to skip, so the app is never upgraded to the captured version.

</td></tr><tr><td>

Trace Collector \(Glide Family Channel\)

 PRB2107971

</td><td>

Trace collector MID code for Azure Hosted Agents, OAuth for New Foundry, and GCP Quota Exceed Fallback

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2090954

</td><td>

Glide.gateway\_fixed\_thread \_pool.queue\_depth has no change listener and edits require a restart to take effect

</td><td>

ThreadPoolProvider defines three tuning properties for the gateway fixed thread pool: glide.gateway\_fixed \_thread\_pool.core\_size, .max\_size, and .queue\_depth. The first two \(fixedCorePoolSize and fixedMaxPoolSize\) override GlideProperty.notify\(\) and call reconcileGatewayFixedPool\(\) on every change, so editing them resizes the live GATEWAY\_FIXED \_THREAD\_POOL immediately. FixedQueueDepthLimit \(backing .queue\_depth\) has no notify\(\) override at all, so a change to this property is never propagated anywhere.

 The value is read exactly once, at static init, to build the pool's queue. GatewayFixedThreadPool stores it in a private final int fQueueDepthLimit and passes it directly into new LinkedBlockingQueue &lt;&gt;\(queueDepthLimit\). Neither the field nor the queue's own capacity can change after construction; GatewayFixedThreadPool exposes no setter for it, and LinkedBlockingQueue has no capacity-change API. GATEWAY\_FIXED \_THREAD\_POOL is public static final and is never recreated, so no live code path re-reads this property short of a full node restart.

</td><td>

 

</td></tr><tr><td>

Transaction Management

 PRB2093345

</td><td>

GIG doesn't release an already-decided error response to the client until the entire rejected request body has been relayed and drained

</td><td>

ResponseImpl.complete\(\) waits for drain to complete before sending the response. Drain operation doesn't have a maximum size or timeout, so the client waits until all the content is read.

</td><td>

1.  With GIG enabled, POST a file larger than 25MB to /api/now/table/ecc\_queue \(or any REST Table API endpoint\).

Observe that Glide rejects it in about a second \(400, payload too large\), but gig-client doesn't get that response back for a long time, if ever.

2.  Send the same request to a GIG disabled instance hostname \(for example, the worker-node pool\).

 Observe that the 400 comes back in seconds, regardless of file size.

</td></tr><tr><td>

UI Form Administration

 PRB2097502

</td><td>

The 'for Sync' resolved view to a URL doesn't handle new records correctly

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Usage Analytics

 PRB2090986

</td><td>

The db.client. operation.duration metric emit can call into scripting layer from DBI

</td><td>

The issue can occasionally cause increased memory usage or processing thread hangs.

</td><td>

Flush the cache \(preferably the scope provider cache and System Include Scripts cache\).

 Observe that any methods going through DBI close and call into scripting layer.

</td></tr><tr><td>

UX Framework

 PRB1996624

</td><td>

Add-on events aren't caught when a page is used as a subpage

</td><td>

For subpage 'announcements', when users select the card in 'Grid' mode, it works. But when the same subpage is embedded in another page, it doesn't work. On investigation, it was found that in the chain of events, the add-on event mapping on the target event 'Announcement ECAM action' doesn't get triggered.

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB2058707

</td><td>

When a user selects **New** from a Knowledge article list in a workspace, the article interceptor/page intermittently renders blank on the second or subsequent attempt

</td><td>

Selecting the **New** button on the list side of KB articles in Service Operations Workspace \(SOW\) gives an empty interceptor when attempting to create an article for the second or third time. This issue is intermittent, and sometimes the blank interceptor page appears after multiple tries.

</td><td>

1.  Navigate to an instance.
2.  Open the SOW.
3.  Open the list.
4.  Navigate to **Knowledge Management** &gt; **All articles**.
5.  Select the **New** action.
6.  Select the interceptor and try creating the new article.
7.  Return to the list view and select the **New** action again.

 Observe that the second time interceptor page is not loading and is blank.

</td></tr><tr><td>

UX Framework

 PRB2069094

 [KB3225373](https://hi.service-now.com/kb_view.do?sysparm_article=KB3225373)

</td><td>

Users are unable to select menu API calls on a SURF clone instance

</td><td>

The landing page is missing from the menu list. The request isn't being called on any page navigations to this: /api/now/ui/polaris/menu.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

UX Framework

 PRB2105014

</td><td>

Survey Center updates for a new release

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Versatile Node and Cluster Configuration

 PRB2021392

</td><td>

Sys\_cluster\_state entries created post instance zboot are missing the role column value

</td><td>

After zboot, all app nodes are restarted and the nodes register themselves by invoking ClusterSynchronizer.startup\(\). This calls getClusterState\(\) to get the current sys\_cluster\_state record. When it can't find one, it calls getNewLocal\(\), and ClusterStateVncc Factory.getNewLocal\(\) always passes role = null.

</td><td>

1.  Run zboot on an AHA 3.0 disabled instance.
2.  Check the sys\_cluster\_state.role value.

 Expected behavior: The sys\_cluster\_state.role value matches with the com.snc.cluster .vncc.initial\_role file-based property value.

 Actual behavior: The sys\_cluster\_state.role value is empty.

</td></tr><tr><td>

Virtual Agent

 PRB2057885

</td><td>

Feedback icons don't show in AI Agent chat messages

</td><td>

When the user hovers over the message bubble, the **Thumbs Up** and **Thumbs Down** buttons aren't present.

</td><td>

1.  Configure an AI Agent which uses show\_output\_to\_user tool as the first tool.
2.  Run the agent in playground or NAP.
3.  Hover over the message bubble.

 Observe that the **Thumbs Up** and **Thumbs Down** buttons aren't present.

</td></tr><tr><td>

Virtual Agent

 PRB2073250

</td><td>

A conversation from another domain doesn't work if the user default domain doesn't have access to the current session domain

</td><td>

Whenever there is a hybrid queue into play, the worker impersonates the user and updates the session, but doesn't touch the domain. When impersonated normally, the domain is the default domain for the user. This might not have access to the conversation because it started in a different domain. So whenever some data is read that is not accessible, like conversation, the flow fails.

</td><td>

1.  Enable domain separation.
2.  Update any field on a user record.

Observe that after it's updated, the default domain to the user moves to TOP/Default unless specified.

3.  Switch the domain to a different domain \(some sibling domain or a parent domain\).
4.  Start the conversation.

 Observe the responses aren't received for any query.

</td></tr><tr><td>

Virtual Agent

 PRB2087473

</td><td>

Bring the tone/persona sys-prop at the assistant level and append the agent\_persona instruction to it

</td><td>

If the config attribute isn't 'agent persona', the system appends the agent persona to the prompt if it exists. If the attribute is 'agent persona', it uses the persona or a static fallback if empty.

</td><td>

1.  Bring the sys-prop 'sn\_nowassist\_va .assistant\_personalization' to the Now Assist deployment config table.
2.  Make the setting available at the assistant level.
3.  Append the **Agent\_persona** field in the Now Assist deployment config table to tone/persona prompt.

 Observe that, when the config attribute isn't 'agent persona', the system appends the agent persona to the prompt if it exists. If the attribute is 'agent persona', it uses the persona or a static fallback if empty.

</td></tr><tr><td>

Virtual Agent

 PRB2091209

</td><td>

The nextwave feature flag is not invalidated on insert/update

</td><td>

The value should be invalidated, but instead the old value still shows.

</td><td>

1.  Start an offglide conversation.
2.  Check any key using a script.
3.  If a value exists, update the value.
4.  Run the script again.

 Expected behavior: The value is invalidated.

 Actual behavior: The old value still shows.

</td></tr><tr><td>

Virtual Agent

 PRB2091219

</td><td>

There's a usage log creation issue when running a tool

</td><td>

On a domain-separated instance, tool executions for AI agents running off-glide \(for example, a Zero Touch Service Desk worker triggered by an incident\) run in the run-as user's home domain instead of the conversation's domain. On-glide, the same tool executions run in the correct domain. As a result, tool execution records \(sn\_aia\_tools\_execution\) are created in the user's domain \(often global\), so they don't show up on the execution plan, which is in the correct domain. Skill usage logging fails with '\[OG\] Error while logging the usage of skill ...'. This also happens when the user's home domain can't see the conversation's domain \(for example, a sibling or child domain\).

</td><td>

1.  Enable domain separation.
2.  Log in as some user.
3.  Switch the domain to a different one.
4.  Start an offglide conversation.
5.  Select a topic.

 Observe that there's a usage log failure.

</td></tr><tr><td>

Virtual Agent

 PRB2095603

</td><td>

getChannelById method mapping is missing in glide-plugin-members.xml

</td><td>

getChannelById calls from NW channels are failing.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2100516

</td><td>

After uploading, a text file can't be viewed

</td><td>

A 403 error is returned.

</td><td>

1.  Navigate to an instance as a guest user.
2.  Upload a plain text file.
3.  Select the text file.

 Expected behavior: The text file opens.

 Actual behavior: A blank view is opened.

</td></tr><tr><td>

Virtual Agent

 PRB2104912

</td><td>

The **Cancel** button is replaced with the **End Chat** button before the agent accepts the work item

</td><td>

 

</td><td>

1.  Start a chat from /sp.
2.  Try connecting to a live agent by having Fred Luddy online on a different browser.

 Observe that the **Cancel** button disappears and is replaced with the **End Chat** button before the work item is accepted.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2033799

</td><td>

Ci-chat-components doesn't post a message to the parent window on session-call failure, breaking the documented single sign-on \(SSO\) redirect

</td><td>

Users can embed the Portable VA web-client iframe in the external OpenText interface with SSO. The documented integration has the parent page listen for a message event and redirect to SSO when it receives type SESSION\_CREATED with authenticated false. However, when the session call fails \(401\), the client doesn't post that message \(or any message\) to the parent, so the redirect never fires and the embed loops.

</td><td>

1.  Embed the Portable VA web client iframe in an external page \(OpenText\), using the documented SSO integration that listens for a postMessage and redirects to SSO on type SESSION\_CREATED with authenticated false.
2.  Load it in a context where the session / Consumer Account call returns 401 \(no established session\).

 Observe that the client shows the middle-panel error inside the iframe but posts nothing to the parent window. SESSION\_CREATED \(authenticated false\) never fires, the parent's SSO redirect never runs, and the embed loops.

</td></tr><tr><td>

Vulnerability Response \(Family\)

 PRB2132769

 [KB3230921](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3230921)

</td><td>

Revert USEM versions from Australia Patch 7m

</td><td>

 

</td><td>

Refer to the listed KB article for details.

</td></tr></tbody>
</table>## Fixes included in Australia Patch 8

These prior versions contain PRB fixes that are also included with \[patch name\]. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Australia Patch 7m W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228441)
-   [Australia Patch 7 Hotfix 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7-hf-2-PO.md)
-   [Australia Patch 7 Hotfix 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7-hf-1-PO.md)
-   [Australia Patch 7 W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228440)
-   [Australia Patch 7 W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225387)
-   [Australia Patch 7](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-7.md)
-   [Australia Patch 6m W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228439)
-   [Australia Patch 6m W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225386)
-   [Australia Patch 6 W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228438)
-   [Australia Patch 6 W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225385)
-   [Australia Patch 6 W40 Hotfix 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-6-W40-hf-1-PO.md)
-   [Australia Patch 6](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-6.md)
-   [Australia Patch 5m W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228437)
-   [Australia Patch 5m W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225384)
-   [Australia Patch 5b Hotfix 1](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228732)
-   [Australia Patch 5b W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228436)
-   [Australia Patch 5b](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3226079)
-   [Australia Patch 5a W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228435)
-   [Australia Patch 5a W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225383)
-   [Australia Patch 5a](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3156989)
-   [Australia Patch 5 W43](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3227387)
-   [Australia Patch 5 W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225380)
-   [Australia Patch 5](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-5.md)
-   [Australia Patch 4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-4.md)
-   [Australia Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-3.md)
-   [Australia Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-2.md)
-   [Australia Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/australia-patch-1.md)
-   [Australia security and notable fixes](https://www.servicenow.com/docs/r/release-notes/australia-security-notables.html)
-   [All other Australia fixes](https://www.servicenow.com/docs/r/release-notes/australia-all-other-fixes.html)

## Store app versions included in Australia Patch 8m

<table><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

Strategic Portfolio Management - Prime

</td><td>

1.2.3

</td><td>

New: Added AI Native SKU support for SPM Prime, enabling access to AI-powered features, workflows, and automation.

</td></tr><tr><td>

FSM - Foundation

</td><td>

2.2.1

</td><td>

New:

 -   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.

 Changed:

 -   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.

 Removed:

 -   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

Generative AI Controller

</td><td>

15.2.1

</td><td>

New: Model lifecycle management - Models added in restricted usage mode.

 -   GPT 6.1 Sol.
-   GPT 5.6 Terra.
-   Claude Opus 5.5.
-   Gemini 3.8 Flash.
-   Gemini 3.7 Flash.
-   Claude Fable 5.

</td></tr><tr><td>

sn-app-par-components-dashboard-categories

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Model Context Protocol Server

</td><td>

1.9.5

</td><td>

Improved.

 Breadcrumb navigation, page headings, and field labels on the Create an App and Create Tool pages are now clearly visible in Coral Dark mode.

 Interface strings are more fully localizable: the 'On' label is now disambiguated for translation, and list titles such as 'Servers' are no longer hardcoded.

 Required fields are now indicated in the Add a reference dialog when creating an app.

 Fixed: Users who hold only the broad MCP user role can no longer create or edit tool definitions. This remains restricted to the tools administrator role.

 The Now Assist admin user role is no longer included in the MCP viewer role.

 Duplicate servers are no longer added to a tool, and duplicate tools to a server, when the records belong to different scopes.

 The Add Roles and Add tool to server dropdowns are no longer active when the current scope differs from the scope of the tool record.

 The Enable/Disable toggle in the list view is no longer intermittently unclickable.

</td></tr><tr><td>

Knowledge Graph

</td><td>

8.4.2

</td><td>

No code changes.

</td></tr><tr><td>

ServiceNow Otto for CSM Major Issue Management

</td><td>

1.3.1

</td><td>

New: The skill-based Detect Major Case feature has been replaced by the Detect Major Case AI Agent, available in the AI Agents for CSM - Major Issue Management app.

</td></tr><tr><td>

sn-app-par-components-insights-panel

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Setup Hub

</td><td>

4.1.1

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

AIOps AI Specialist

</td><td>

3.0.0

</td><td>

This is the first generally available release of AIOps AI Specialist.

 New:

 -   Autonomous alert triage and prioritization for Event Management alerts and alert groups.
-   AI-driven investigation with probable-cause summaries and recommended actions.
-   Automatic alert closure, with separate admin controls for noise-based and investigation-driven closure.
-   Decision rationale and supporting evidence recorded for each action.
-   Integration with Service Operations Workspace.
-   Admin configuration for autonomy levels, scope, and guardrails.

 Known limitations:

 Only one AIOps AI Specialist is supported per instance.

</td></tr><tr><td>

sn-app-par-components-export-email-composer

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-app-par-components-chart-drilldown-configuration

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-app-analytics-workflow-source

</td><td>

8.0.3

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Help Framework

</td><td>

2.0.7

</td><td>

-   Changed: Added fixedVariantInitialLineCount recommended property in AI Native Help backend.
-   Fixed: Field visibility and mandatory validation issues.

</td></tr><tr><td>

Portfolio Planning Core

</td><td>

5.14.0

</td><td>

New:

 -   Added common data models for substates and work-in-progress \(WIP\) limits that Enterprise Agile Planning \(EAP\) and Collaborative Work Management \(CWM\) can share. The following tables were added:
-   Sn\_align\_core\_story\_substate.
-   Sn\_align\_core\_story\_kanban\_wip\_limit.
-   Note: CWM does not currently use these data models.

</td></tr><tr><td>

AI Agent Advisor

</td><td>

1.5.1

</td><td>

Fixed: Security fixes.

</td></tr><tr><td>

observ-ai-agents-app

</td><td>

6.4.2

</td><td>

Fixed:

 -   Prevented cross-service data from appearing in Datadog agent results.
-   Improved reliability of the Dynatrace MCP tools for Kubernetes events and vulnerabilities.

</td></tr><tr><td>

AI Discovery

</td><td>

2.11.2

</td><td>

-   Trace Collector can now discover Tools from incoming traces.
-   Bugs fixed in this release:
-   Agentic Client is now supported by AiDiscoveryAssetManager.
-   Staging domain resolution now correctly falls back to the session domain when no source group is set, instead of failing when the session domain is global or null.

</td></tr><tr><td>

Setup Hub Config

</td><td>

6.1.1

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

app-ai-metric-ui

</td><td>

2.3.1

</td><td>

Changed: Build related changes that does not affect features.

</td></tr><tr><td>

sn-app-par-components-divider

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

ServiceNow Otto for Knowledge Management

</td><td>

32.8.5

</td><td>

-- AI Generated Release Notes ---.

 Fixed: The 'Mark as Resolved' action in the 'All Knowledge Gaps' section of the Knowledge Center now functions as expected. Users can reliably resolve knowledge gaps, and descriptive labels for selected groups have been corrected.

</td></tr><tr><td>

AI Trace Collector

</td><td>

3.2.2

</td><td>

New:

 -   Support for hosted agent for New Foundry: We now support Prompt agent \(default\), Hosted agent and External agent \(limited OTEL based only\).
-   Support OAuth integration for New Foundry: We switched New Foundry connector from using AppId and API Key to OAuth credentials to simplify credential management and also because API keys have been deprecated by Microsoft from March 2026. New foundry connector page will now have App Insights OAuth credential, ML Services credential, and an optional resource Id.
-   Resolve Read Quota Exceed issue for GCP Cloud Trace: AI Control Tower now provides improved handling of GCP Cloud Trace read-quota limits. When GCP temporarily throttles trace retrieval because a read quota is exceeded, the Trace Collector uses bounded retry and backoff behavior to improve collection resiliency rather than immediately failing the collection.

 Fixed: Bugs and defects.

</td></tr><tr><td>

AI Agents for Enterprise

</td><td>

1.1.1

</td><td>

Generic LLM model prefixes have been replaced with specific model names for improved clarity and performance: Gemini Flash 3.5 \(formerly gemini\_small\), Claude Haiku 4.5 \(formerly claude\_small\), and GPT 5.4 mini \(formerly gpt\_small\).

</td></tr><tr><td>

Google Gemini Spoke

</td><td>

1.6.3

</td><td>

Fixed: Additional headers in Google Gemini Spoke OEM actions are now sent correctly. This resolves issues where requests failed due to missing headers.

</td></tr><tr><td>

Field Service Management AI agent collection

</td><td>

4.2.1

</td><td>

New:

 -   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.

 Changed:

 -   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.

 Removed:

 -   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

Content Understanding

</td><td>

7.3.1

</td><td>

Fixed:

 -   Document QnA tasks no longer fail when an answer is empty or null. The system now completes the task and records the explanation, ensuring extracted values are written even when answers are missing.
-   Caching for large multipage documents that are partially processed.
-   OCR results retrieval for large documents \(&gt;5MB\).

</td></tr><tr><td>

SPO - Prime

</td><td>

2.0.2

</td><td>

Changed: SPO MCP Server tools now carry standard MCP tool annotations \(read-only and destructive hints\), and the execute-task-action tool supports idempotency.

</td></tr><tr><td>

AI Insight Engine

</td><td>

4.2.1

</td><td>

AI Insights Framework Outcomes is now translatable column.

</td></tr><tr><td>

AI Admin Hub

</td><td>

11.1.3

</td><td>

 

</td></tr><tr><td>

Employee Profile

</td><td>

14.3.3

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

sn-nlq-query-input

</td><td>

30.1.2

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Goal Framework

</td><td>

4.17.0

</td><td>

New:

 -   Align goals and targets to fiscal periods to match your organization's goal and OKR processes.
-   Select a fiscal or Gregorian calendar for goals using a global system property.
-   Check-in frequencies follow the selected fiscal or Gregorian calendar.

</td></tr><tr><td>

sn-app-par-components-dynamic-renderer

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

ServiceNow Arc

</td><td>

1.1.2

</td><td>

New:

 -   Windows support.
-   Allow admins to set pre-configured MCP.
-   Granular user controls of M365 scopes.

</td></tr><tr><td>

ServiceNow Otto for Platform Foundation

</td><td>

3.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

ServiceNow Otto context menu

</td><td>

3.11.3

</td><td>

Fixed Defects.

 -   The new AI summary card now displays correctly when a skill is deactivated, and the legacy summary card remains visible as expected.
-   Keyboard focus in the 'Now Assist' dialog no longer lands on non-interactive text elements during Tab navigation, improving accessibility.
-   Assist dialogs in the Compose section no longer truncate content when the browser orientation is set to Portrait.
-   The Expand/Collapse button on the AI-generated recommendation summary card now includes an accessible name.

</td></tr><tr><td>

Intelligent Approvals

</td><td>

3.2.2

</td><td>

New: Added support for the latest model \(3.5\) of Google Gemini.

</td></tr><tr><td>

ServiceNow Otto for Service Exchange

</td><td>

1.1.13

</td><td>

Fixed:

 -   Fixed the Service Exchange Knowledge Assistant replying 'Service Exchange is not installed on this instance' on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
-   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
-   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.

</td></tr><tr><td>

Value dashboard for AI Control Tower

</td><td>

8.0.1

</td><td>

-   Fixes functional and non functional IT defects in this release.
-   Support creator metrics data for both managed and unmanaged ai system with the support of include in dashboard flag.

</td></tr><tr><td>

ServiceNow EmployeeWorks Web App Base

</td><td>

2.5.3

</td><td>

View tasks, requests, and topics from all connected ServiceNow instance in EmployeeWorks.

 See tasks and requests from connected instances in one place.

 Browse topics from connected instances with admin settings for handling topic collisions.

</td></tr><tr><td>

sn-app-par-components-saved-data-visualization

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Policy Framework

</td><td>

2.0.12

</td><td>

New MVP release of AI Control Tower's Policy Framework and kill switch.

</td></tr><tr><td>

IT Service Management AI agent collection

</td><td>

12.1.0

</td><td>

Changed:

 -   Gemini 3.5 Flash and Claude Sonnet 4.6 for Engagement skills.
-   The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default.
-   The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default.
-   The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.

 Fixed:

 -   Create incident AI agent in Virtual Agent.
-   The agent now shows a closing message after the user confirms that the issue is resolved.
-   Investigate and resolve incidents.
-   The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.'.
-   Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.
-   Find catalog item AI agent.
-   The agent now generates a response in AI Agent Studio.
-   Incident classification and triage.
-   The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only.
-   The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.
-   Post incident report.
-   Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.
-   Change outage assistant AI agent.
-   The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy.
-   When a date is ambiguous, the agent now asks the user to confirm the day and month.
-   Suggest configuration items for a change request workflow.
-   The Configuration Item Suggestion no longer shows tags.
-   Flow Designer.
-   The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.

</td></tr><tr><td>

sn-app-par-components-share-info

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-dashboards-view

</td><td>

29.0.3

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

ITSM Autonomous Workforce

</td><td>

1.3.1

</td><td>

New:

 -   Service Desk Managers get a Rate trend chart on the AI Specialist Performance dashboard plotting the durable auto-resolve and coverage rates over time, with each day's incidents a click away.
-   Service Desk Managers get a four-step funnel on the Overview tab, from incidents assigned to eligible groups to incidents durably resolved, with drill-down and cards explaining each rate.
-   Service Desk Managers get a chart of what the service desk did with cross-group reassignment recommendations: adopted, overridden, or awaiting a decision.
-   AI Admins can set the portal that knowledge and catalog links open for requesters, while Service Desk Agents keep platform links in work notes.
-   Requesters see the catalog item variables the AI Specialist submitted in the Solution Proposed comment.

 Changed:

 -   Requesters are asked fewer catalog questions, because the AI Specialist fills variables from the incident and the caller's details and shows what it already captured.
-   Requesters receive catalog follow-up questions composed from instruction-mode templates, with the fixed template as a fallback.
-   Service Desk Agents see a knowledge article in Attached Knowledge only once the incident it resolved is closed.
-   Service Desk Managers can apply the Assignment Group and AI Specialist filters together on the All incident outcomes chart.
-   Service Desk Managers on non-English instances see the Catalog tab, funnel, cross-group outcomes, and catalog indicators in their own language, in up to 24 locales.

 Fixed:

 -   Access control gaps let users or prompt-injected tool calls read records beyond their permissions through the Catalog Agent and the AI Specialist's tools. They also let generative AI steps run without checking the triggering user's access.
-   Cited knowledge articles were dropped from requester comments by a faulty access check, and were missing from work notes after a low-confidence fallback or reassignment.
-   Saving activity notes failed when research included an uncited result from a table the AI Specialist cannot read.
-   Knowledge and catalog links in Helpful References opened the platform view instead of the portal.
-   Resolution notes were cut off at the Helpful References section when none of its links remained.
-   A knowledge feedback task was created for incidents resolved with a catalog item.
-   Incidents stayed In Progress when the Solution proposed state was mapped to Resolved or Closed.
-   A requester comment arriving just after work started could start a duplicate run on the same incident.
-   The closing note after a requester confirmed the fix was always written in English.
-   Canadian French was treated as French.
-   Notes could post with template slots unfilled. The AI Specialist now retries and hands off to a person after three failures.
-   The AI Specialist could ignore the operating system of the computer linked to the incident.
-   Reloading a dashboard drilldown page failed, and unused article links opened a not found page.
-   After an upgrade to version 1.2.2, the dashboard could be missing earlier improvements and show identical first two routing journey metrics.
-   Attachment summarization did not work out of the box, because its service URL property shipped empty.
-   A deprecated AI agent could run instead of the AI Specialist agent after an upgrade.

 Removed:

 -   The Routing journey count cards are gone from the Detailed view, replaced by the Overview funnel.
-   The unused Research depth setting is gone.
-   The Pre resolution condition setting is gone, and incidents are no longer checked against it.

</td></tr><tr><td>

Core Business Suite Advanced for Workplace Services

</td><td>

3.3.5

</td><td>

Resolved defects related to upgrading the WSD application version in Core Business Suite \(CBS\).

</td></tr><tr><td>

AI Skill Kit

</td><td>

10.2.1

</td><td>

Fixes and Enhancements.

</td></tr><tr><td>

Playbook Experience Components

</td><td>

29.7.3

</td><td>

Fixed:

 -   Fixed an issue where the playbook context loaded incorrectly.
-   Fixed an issue where an activity that was In Progress remained in the Canceled state after a restart.

</td></tr><tr><td>

Platform Analytics

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Experience Framework Components

</td><td>

1.6.0

</td><td>

Key features.

 -   Knowledge.
-   Show KB number before author name.
-   Move copy button to the same line as top actions.
-   Anchor links to sections within a Knowledge article are not redirecting to the specific section.
-   'Article Not Found' error when opening classic UI KB article link in side panel.
-   KB article page: KB article doesn't open in EmployeeWorks app.
-   Catalog and Order Guide.
-   Catalog item enhancements: show copy button on the same line as top actions.
-   Design updates on Order Guide page for mobile.
-   Order Guide page scrolls horizontally.
-   Source code support for OOB pages and widgets.
-   Language preferences from tabs to a stacked view.

</td></tr><tr><td>

ITSM - Foundation

</td><td>

2.4.3

</td><td>

Changed:

 -   Gemini 3.5 Flash and Claude Sonnet 4.6 model updates.
-   Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite.
-   Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default.
-   The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default.
-   The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.

 Fixed:

 -   Create incident AI agent in Virtual Agent.
-   The agent now shows a closing message after the user confirms that the issue is resolved.
-   Investigate and resolve incidents.
-   The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.'.
-   Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.
-   Find catalog item AI agent.
-   The agent now generates a response in AI Agent Studio.
-   Incident classification and triage.
-   The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only.
-   The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.
-   Post incident report.
-   Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.
-   Change outage assistant AI agent.
-   The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy.
-   When a date is ambiguous, the agent now asks the user to confirm the day and month.
-   Suggest configuration items for a change request workflow.
-   The Configuration Item Suggestion no longer shows tags.
-   Flow Designer.
-   The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.
-   Resolve modal in Service Operations Workspace.
-   Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.
-   AI Search Assist for incident record producers.
-   AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used.
-   It now uses the search profile configured for the record producer when one is set.
-   Translation fixes added.

</td></tr><tr><td>

ServiceNow Otto for Software Asset Management \(SAM\)

</td><td>

13.0.0

</td><td>

Publisher and product normalization during entitlement import is now more accurate. AI automatically searches and reviews potential matches from the SAM Content Library to resolve normalization errors quickly, reducing manual reconciliation work.

</td></tr><tr><td>

Knowledge Center

</td><td>

32.8.4

</td><td>

-- AI Generated Release Notes ---.

 Fixed:

 -   Excessive audit records generated by Knowledge Center scan results have been resolved. The system now prevents unnecessary creation of millions of audit and audit delete records.
-   Duplicate Knowledge base entries in the Knowledge Center health list screen have been eliminated. The Knowledge Bases table now displays only unique records and accurately reflects health scores.
-   List editing for Knowledge articles in Knowledge Center is now disabled. Users can no longer modify article lists directly, ensuring data integrity.
-   Health scores on the homepage now display correctly for instances where the advanced plugin is not installed. The aggregation logic is guarded to prevent missing results.

</td></tr><tr><td>

ServiceNow Otto for AI Control Tower

</td><td>

26.0.2

</td><td>

1. Manufacturer/provider details should be resolved from Model Reference; vendor details should be resolved separately, with no synonym overlap between 'vendor' and 'provider'.

 2. Owned\_by details should be resolved from the correct owned\_by field on the asset, with no synonym overlap between 'managed\_by' and 'owned\_by'.

</td></tr><tr><td>

sn-dashboard

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-app-par-components-create-dashboard-modal

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is grayed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

ITSM L1 AI Specialist

</td><td>

1.3.1

</td><td>

New:

 -   Service Desk Managers get a Rate trend chart on the AI Specialist Performance dashboard plotting the durable auto-resolve and coverage rates over time, with each day's incidents a click away.
-   Service Desk Managers get a four-step funnel on the Overview tab, from incidents assigned to eligible groups to incidents durably resolved, with drill-down and cards explaining each rate.
-   Service Desk Managers get a chart of what the service desk did with cross-group reassignment recommendations: adopted, overridden, or awaiting a decision.
-   AI Admins can set the portal that knowledge and catalog links open for requesters, while Service Desk Agents keep platform links in work notes.
-   Requesters see the catalog item variables the AI Specialist submitted in the Solution Proposed comment.

 Changed:

 -   Requesters are asked fewer catalog questions, because the AI Specialist fills variables from the incident and the caller's details and shows what it already captured.
-   Requesters receive catalog follow-up questions composed from instruction-mode templates, with the fixed template as a fallback.
-   Service Desk Agents see a knowledge article in Attached Knowledge only once the incident it resolved is closed.
-   Service Desk Managers can apply the Assignment Group and AI Specialist filters together on the All incident outcomes chart.
-   Service Desk Managers on non-English instances see the Catalog tab, funnel, cross-group outcomes, and catalog indicators in their own language, in up to 24 locales.

 Fixed:

 -   Access control gaps let users or prompt-injected tool calls read records beyond their permissions through the Catalog Agent and the AI Specialist's tools. They also let generative AI steps run without checking the triggering user's access.
-   Cited knowledge articles were dropped from requester comments by a faulty access check, and were missing from work notes after a low-confidence fallback or reassignment.
-   Saving activity notes failed when research included an uncited result from a table the AI Specialist cannot read.
-   Knowledge and catalog links in Helpful References opened the platform view instead of the portal.
-   Resolution notes were cut off at the Helpful References section when none of its links remained.
-   A knowledge feedback task was created for incidents resolved with a catalog item.
-   Incidents stayed In Progress when the Solution proposed state was mapped to Resolved or Closed.
-   A requester comment arriving just after work started could start a duplicate run on the same incident.
-   The closing note after a requester confirmed the fix was always written in English.
-   Canadian French was treated as French.
-   Notes could post with template slots unfilled. The AI Specialist now retries and hands off to a person after three failures.
-   The AI Specialist could ignore the operating system of the computer linked to the incident.
-   Reloading a dashboard drilldown page failed, and unused article links opened a not found page.
-   After an upgrade to version 1.2.2, the dashboard could be missing earlier improvements and show identical first two routing journey metrics.
-   Attachment summarization did not work out of the box, because its service URL property shipped empty.
-   A deprecated AI agent could run instead of the AI Specialist agent after an upgrade.

 Removed:

 -   The Routing journey count cards are gone from the Detailed view, replaced by the Overview funnel.
-   The unused Research depth setting is gone.
-   The Pre resolution condition setting is gone, and incidents are no longer checked against it.

</td></tr><tr><td>

sn-app-par-components-config-panel

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

ITSM - Prime

</td><td>

2.4.3

</td><td>

Changed:

 -   Gemini 3.5 Flash and Claude Sonnet 4.6 model updates.
-   Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite.
-   Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default.
-   The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default.
-   The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.

 Fixed:

 -   Create incident AI agent in Virtual Agent.
-   The agent now shows a closing message after the user confirms that the issue is resolved.
-   Investigate and resolve incidents.
-   The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.'.
-   Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.
-   Find catalog item AI agent.
-   The agent now generates a response in AI Agent Studio.
-   Incident classification and triage.
-   The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only.
-   The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.
-   Post incident report.
-   Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.
-   Change outage assistant AI agent.
-   The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy.
-   When a date is ambiguous, the agent now asks the user to confirm the day and month.
-   Suggest configuration items for a change request workflow.
-   The Configuration Item Suggestion no longer shows tags.
-   Flow Designer.
-   The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.
-   Resolve modal in Service Operations Workspace.
-   Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.
-   AI Search Assist for incident record producers.
-   AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used.
-   It now uses the search profile configured for the record producer when one is set.
-   Translation fixes added.

</td></tr><tr><td>

ServiceNow AI Lens

</td><td>

8.2.1

</td><td>

Changed:

 -   Performance related to form load and authentication improved.
-   The Lens installer download link changed and it now includes the ServiceNow-AI-Lens subfolder.

</td></tr><tr><td>

CSM - Foundation

</td><td>

2.2.3

</td><td>

CLAUDE.md file changes \(INTERNAL\).

</td></tr><tr><td>

Insights Clustering Utils

</td><td>

3.5.1

</td><td>

Fixed: Security fixes.

</td></tr><tr><td>

ServiceNow Otto for CSM Complaint Case

</td><td>

2.3.3

</td><td>

No net new features delivered.

</td></tr><tr><td>

Telecommunications Prime

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

ServiceNow Otto for Customer Service Management \(CSM\)

</td><td>

17.0.1

</td><td>

No new story or defect development. This release only applies dependency version bumps \(INTERNAL\).

</td></tr><tr><td>

AI Analytics

</td><td>

5.5.2

</td><td>

Fixed: Defects.

</td></tr><tr><td>

AI Risk and Compliance Management

</td><td>

23.2.1

</td><td>

Fixed: Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists were not working as expected.

</td></tr><tr><td>

sn-app-par-components-scheduled-export

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-app-par-components-library-recommendation-widgets

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Service Exchange - Advanced

</td><td>

1.1.14

</td><td>

Fixed:

 -   Fixed the Service Exchange Knowledge Assistant replying 'Service Exchange is not installed on this instance' on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
-   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
-   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.

</td></tr><tr><td>

ITOM - Prime

</td><td>

1.2.6

</td><td>

New: AIOps AI Specialist - AIOps Specialist is an AI Worker that takes over the first line of alert operations in ServiceNow Event Management. It triages incoming alerts, investigates probable cause using your CMDB, topology, and operational context, and closes noise so your operators can focus on the incidents that need a human.

</td></tr><tr><td>

ServiceNow Otto for Document Voice

</td><td>

2.0.13

</td><td>

Improved the voice interaction flow.

</td></tr><tr><td>

CSM - Advanced

</td><td>

2.2.3

</td><td>

CLAUDE.md file changes \(INTERNAL\).

</td></tr><tr><td>

SPO - Foundation

</td><td>

2.0.2

</td><td>

Changed: SPO MCP Server tools now carry standard MCP tool annotations \(read-only and destructive hints\), and the execute-task-action tool supports idempotency.

</td></tr><tr><td>

sn-app-par-components-export-modal

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Strategic Planning

</td><td>

4.20.0

</td><td>

New:

 -   Enterprise Agile Planning:
-   Set work-in-progress \(WIP\) limits for each story state to control team workload.
-   View the story count for each state on boards, with a warning when a state reaches its WIP limit.
-   Optionally block stories from moving into a state that has reached its WIP limit.
-   Define custom substates for teams. Agile release train \(ART\) rollups continue to work with custom substates.
-   Combine Scrum and Kanban teams within a single ART.
-   Goals:
-   Select only valid check-in frequencies for the fiscal calendar when adding or editing a target. The frequency defaults to the most granular option other than Weekly, and a message explains why a save is blocked.
-   View goal and target grid columns based on fiscal periods. Stale targets are locked, display no values, and cannot be edited.
-   Receive check-in reminders 5 days in advance for targets with a Period check-in frequency. This lead time is set in both the default configuration and the out-of-the-box system property. On instances with a customized property, add period to the property value to enable these reminders.
-   The applicable date range and time scales for fiscal planning are calculated each time a target is submitted. The Quarterly time scale is not available for 13-period fiscal calendars.

</td></tr><tr><td>

sn-app-analytics-workflow-kpi

</td><td>

8.0.3

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-app-par-components-config-panel-section-message

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Control Tower for Enterprise AI Foundation

</td><td>

1.9.7

</td><td>

Inventory and Discovery.

 New:

 -   Shadow AI: Details on detected AI services, guidance for unknown users and devices, end-user input, an option to hide the UI, and a department block.
-   Connectors: Trace Collector discovers Tools. Hyperscaler connectors install automatically. Anthropic discovers Agents via Beta APIs and supports MID servers. GCP imports Gemini Enterprise App Agents with clearer errors. Microsoft adds attributes and tag-based discovery. Databricks adds Domain Separation. GitHub discovers organizations, repositories, and Copilot agents, with scheduled imports and Cloud and Enterprise support.

 Changed:

 -   Shadow AI lifetime aggregations limited to 3 years.
-   GCP Beta API usage UX updated.

 Fixed:

 -   Shadow AI UI performance and registry filtering.
-   AI Discovery Agentic Client support and staging domain fallback.
-   Anthropic false success on Test Connection; LangGraph duplicates and standalone run usage; several GCP issues.

 Govern.

 New:

 -   AI and amp; Data Marketplace: Business users choose from approved use cases and models.
-   AI Policy Framework v1.2: MVP release with kill switch.

 Fixed:

 -   Playbook and lifecycle fixes in AI Risk and Compliance, and AI Risk and Asset Management.
-   Rejection comments display; rejected requests set to 'Cancelled.'.

 Secure.

 New:

 -   AI Security Operator role: Deactivate and reinstate agents without full AI Steward access.
-   AWH for AI Control Tower: Client-Based Access Control \(CBAC\).

 Changed:

 -   Top recommendations ranks agents by critical security events.
-   Action required on upgrade: Base Traceloop Warehouse connection removed. Recreate it and its credential if you use Traceloop-based metrics. Sampling and max-skill-call defaults reset.
-   Security tab split into Overview, Runtime, Post-runtime, and Security insights.
-   Renames: 'Correctness detection' and 'Agent containment list.'.
-   Consent required for Post-runtime and Security insights settings.

 Fixed:

 -   Four customer-reported bugs, including silent AWS Bedrock block/unblock failures.
-   Multiple fixes across anonymization, heatmaps, agent maps, Overview load time, and CBAC policy names.

 Monitor.

 New:

 -   Direct trace access for usage mismatches.
-   Severity-based grouping of score drops.
-   Agent activity chart filters by top or bottom five metrics.
-   Metric scores and LLM judge reasoning on session details.
-   Input and output toggle in trace details.

 Changed:

 -   Arc traces evaluated at asset level for Agentic Client assets; Tools discovery and evaluation added.
-   Reduced insight noise; widget customization across AICT pages.

 Fixed:

 -   Redundant session scores removed; Privileged Access Detector shows 0% in red.
-   Custom date selection and duplicate insights.

 Measure.

 Fixed:

 -   Functional and non-functional IT defects.
-   Creator metrics for managed and unmanaged AI systems.

 Foundations.

 Changed: AINPX UI: AI Gateway access management, runtime security configuration, a Security Insights tab, connector upgrades, and LLM-based deduplication.

 Fixed:

 -   EA for AICT domain separation on AI Portfolio widgets.
-   AWH: correct Tool Groups count, MCP sync job errors, and catalog population on new instances.
-   Otto: manufacturer, vendor, and owned\_by details resolve correctly.

 Full details: https://www.servicenow.com/docs/r/release-notes/ai-control-tower-rn.html.

</td></tr><tr><td>

Analytics toolkit

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Process Automation Designer

</td><td>

29.7.11

</td><td>

Fixed:

 -   Defect fixes to Decision activities in Playbooks now deliver clearer branch labels, consistent golden-path highlighting, and smoother condition editing, so designers can build and review branching logic with confidence.
-   Copying a playbook also copies its AI skill, configurable fields under an activity's Automation tab now show proper auto-complete and drop-down options. A security gap that let a lower-privileged role enable autonomous AI agent execution without review has been closed.

</td></tr><tr><td>

ReleaseOps

</td><td>

2.5.1

</td><td>

Fixed:

 -   Commit failures during the Assessment phase are now handled correctly. Previously, the Deployment Request was left deferred at release time. \(PRB2000711\).
-   Communication between ReleaseOps instances no longer fails when mTLS is not enabled on the customer instance. \(PRB2098782\).
-   Instances upgraded to ReleaseOps 2.2.1 \(AS3.Jul\) before the platform reached Australia Patch 4, or to 1.4.0 \(ZS4.Aug\) before Zurich Patch 11, can now use sync messaging. Previously, they could not. \(PRB2095457\).
-   Added missing access control checks on the Stats API and GraphQL Aggregate API calls. \(PRB2095371\).

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent Configurations

</td><td>

19.0.4

</td><td>

Fixed: Defect fixes.

</td></tr><tr><td>

Employee Center

</td><td>

44.4.3

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

sn-app-par-components-data-visualization-wrapper

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Data Explorer

</td><td>

5.2.14

</td><td>

Fixed:

 -   Edit Sources modal improvements:
-   Fixed an issue where the formula indicators breakdown selector did not show the 'is one of' operator.
-   Fixed an issue where View source showed the metric as Count when the chart was calculating an Average.
-   Fixed an issue where the Edit Sources filter showed a relative date window that was recalculated each time it was opened. The filter now matches the window used to generate the answer.
-   Add to exploration flow:
-   Fixed an issue where Add to exploration did not add items when started from a classic list.
-   Fixed an issue where Add to exploration did not add items to an exploration that was open in a different browser tab.
-   Fixed an issue where AI Data Explorer skills appeared disabled in a child domain after the skill was edited there.
-   Fixed an issue where the chart resize handle was unresponsive on a newly rendered chart until the page was refreshed.
-   Fixed an issue where the Additional insights section displayed 'undefined' when insights could not be generated. The section is now hidden in that case.

</td></tr><tr><td>

AI Data Kit

</td><td>

9.1.6

</td><td>

Fixed:

 -   Analyst users no longer see the Save changes button on Active dataset records. Previously, selecting it refreshed the page and showed an error.
-   Text fields in the Edit Records window for datasets are now editable. Previously, all text fields were read-only.

</td></tr><tr><td>

ServiceNow Otto for Lux Builder

</td><td>

1.0.14

</td><td>

Initial release.

 Create and update widgets through ServiceNow Otto, powered by a new agent orchestrator that makes the experience truly conversational.

</td></tr><tr><td>

Process Mining

</td><td>

29.7.17

</td><td>

Fixed: Access control enforcement in APIs: We now enforce access control lists \(ACLs\) in the Stats API and the GraphQL API. Users can only retrieve data they are permitted to see, which aligns API access with the permissions you have already configured. If any of your integrations rely on these APIs, check that the accounts they use have the required access.

</td></tr><tr><td>

Process Mining Workspace Components

</td><td>

29.7.17

</td><td>

Fixed:

 -   Project findings have been migrated to Australia, including criteria between steps. The migration ensures findings and step criteria are correctly transferred for Australian projects.
-   RCA now works on child entities for MDM projects. Root cause analysis functionality has been corrected to support child entities within multi dimensional projects.
-   Mining issue with an error when a filter condition is applied on a reference-field breakdown has been resolved.

</td></tr><tr><td>

sn-app-par-nacm-component

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

sn-nlq-analytics

</td><td>

29.0.3

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Service Graph Connector for Google

</td><td>

1.5.2

</td><td>

New:

 -   Implement user-friendly functional error messaging across GCP SGC data source APIs.
-   Import Gemini Enterprise App Agents.
-   Import Gemini Enterprise App Agents Usage.
-   Import the following additional attributes.
-   Platform Name information.
-   Owner / Created by - critical for classification and accountability.
-   Project / Resource ID.
-   Identity / Access information.
-   Original Creation Date.
-   Import the tags of the AI agent to 'cmdb\_key\_value' table.

 Changed: Add UX changes for Beta API usage for Gemini Enterprise App.

 Fixed:

 -   The connector creates a Consumes::Consumed by relationship between AI Function CIs instead of Depends on::Used by. PRB2086636.
-   Staging table inserts are processed sequentially, causing slow performance when discovering large numbers of Vertex AI assets. PRB2075641.
-   The Gemini Enterprise discovery pipeline creates AI Function-to-Model relationships using the Consumes::Consumed by relationship type instead of Depends on::Used by. PRB2089225.
-   If a single AI asset fails to insert during discovery, the remaining assets in the same discovery run aren't processed. PRB2089224.
-   The Test IAM Permission action doesn't work correctly for connections configured with the JSON key file upload method. PRB2090569.
-   Test Connection fails with an unhandled error, instead of returning a clear error message, when run against an invalid or missing connection. PRB2089222.
-   If a data source template has a missing or deleted data source reference, provisioning stops and the remaining templates aren't provisioned. PRB2089221.

</td></tr><tr><td>

ServiceNow Otto for Voice Agents

</td><td>

6.2.4

</td><td>

New functionality.

 -   Conversation safeguards: You can now turn on threat detection on the Safeguards step. A live transfer safeguard, on by default, provides a fallback when a live agent transfer fails.
-   Interruption handling and utterance labeling: Admins can enable context retention when callers interrupt the assistant. Utterance labeling is on by default to reduce false positives. Both features use default prompts that you can edit.
-   Transfer deflection: Admins can set a deflection count for live agent transfers. They can also define instructions for when the count is reached and when it isn't.
-   Custom live agent transfer message: Admins can set the transfer message at the assistant deployment level. If no message is set, the default message is used.
-   Voice pacing: Pacing settings are now stored in the Platform AI Agents app and exposed through the agents API. The new speechRate setting replaces speed\_ratio and gives finer control. Its range is -1.0 to 1.0, and the default is 0.
-   Configurable step-up retry count: Admins can set how many attempts a caller gets at a step-up challenge before the call escalates to a live agent.
-   Omni agent enablement: Agent instructions now pull modality and base instructions from the AI Agent versioning tables.
-   Agent matching performance: The /agents and /agents\_authorized APIs now batch lookups and remove redundant queries, which reduces latency.
-   Testing UI flag: A new analytics flag identifies calls that originated from the Testing UI.

 Fixed issues.

 -   Voice interactions now close explicitly after conversation storage. Previously, they stayed in Work in Progress for about two hours, until the platform idle timeout.
-   Conversations now close correctly after a live agent transfer. Interactions are no longer recorded as closed\_abandoned.
-   The Agents for User Authentication API now returns a structured error instead of an unhandled 500 error when the identification configuration is missing.

</td></tr><tr><td>

@servicenow/sn-ai-engagement-experience

</td><td>

3.8.0

</td><td>

New: New LUX in-product experience components to support inline variant with improved visual designs.

 Fixed:

 -   Resolved auto-refresh issues for sn-agentic-status-card.
-   Resolved issue with AI specialist test component showing an endlessly loading spinner.
-   Rendering issues with LUX components.

</td></tr><tr><td>

sn-app-par-components-info-content

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Virtual Agent API

</td><td>

4.4.4

</td><td>

Fixed: Added isClickable and linkHref to carousel options for non-conversational catalog items in the synthesized response to make them clickable.

</td></tr><tr><td>

ServiceNow Otto for Field Service Management

</td><td>

11.2.1

</td><td>

New:

 -   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.

 Changed:

 -   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.

 Removed:

 -   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

AI agents for SLO

</td><td>

2.4.0

</td><td>

Fixed:

 -   Fixed 400 errors in the ITOM MCP Server CMDB tools.
-   Fixed an issue where the Reliability domain AI agent didn't always return results from the SLO gap AI agent.

</td></tr><tr><td>

ITSM - Advanced

</td><td>

2.4.3

</td><td>

Changed:

 -   Gemini 3.5 Flash and Claude Sonnet 4.6 model updates.
-   Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite.
-   Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default.
-   The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default.
-   The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.

 Fixed:

 -   Create incident AI agent in Virtual Agent.
-   The agent now shows a closing message after the user confirms that the issue is resolved.
-   Investigate and resolve incidents.
-   The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.'.
-   Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.
-   Find catalog item AI agent.
-   The agent now generates a response in AI Agent Studio.
-   Incident classification and triage.
-   The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only.
-   The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.
-   Post incident report.
-   Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.
-   Change outage assistant AI agent.
-   The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy.
-   When a date is ambiguous, the agent now asks the user to confirm the day and month.
-   Suggest configuration items for a change request workflow.
-   The Configuration Item Suggestion no longer shows tags.
-   Flow Designer.
-   The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.
-   Resolve modal in Service Operations Workspace.
-   Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.
-   AI Search Assist for incident record producers.
-   AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used.
-   It now uses the search profile configured for the record producer when one is set.
-   Translation fixes added.

</td></tr><tr><td>

AI Security and Privacy

</td><td>

6.3.3

</td><td>

See AI Control Tower main store listing for the complete release notes. This app is a dependency of the overall AI Control Tower product.

 Changed:

 -   In Settings, the Security tab has been restructured into these sub-tabs: Overview, Runtime, Post-runtime, and Security insights. These sub-tabs correspond to metrics they configure, except Security insights. Security insights shows the status of the AICT Security Analyzer agent.
-   In Settings, in the Runtime sub-tab, the link to configure data patterns changed to go to Anonymization policies in Data Privacy.
-   In Settings, in the Post-runtime and Security insights sub-tabs, the user is asked to consent to consumption of assists when enabling settings.
-   In the Post-runtime tab, when you select Configure, you are now redirected to Settings to update your configuration instead of to a side panel.
-   AICT correctness detection is renamed to Correctness detection.
-   The Contained agents list is renamed Agent containment list and you can now filter the list by agent.

 Fixed:

 -   In Settings, the Data privacy tab shows anonymization disabled for a data pattern. \( PRB2104868 \).
-   In the Post-runtime tab, the heatmap is missing hover details and the event list has an empty Provider column. \( PRB2097211 \).
-   In the Post-runtime tab, correctness detection events show JSON in the Description column instead of readable justification text. \( PRB2098772 \).
-   Agent map shows risk and owner data from the wrong instance's agent. \( PRB2094174 \).
-   Overview page load time regressed. \( PRB2093094 \).
-   Managed-asset filtering disabled when an instance doesn't have governed assets, causing all assets to be analyzed. \( PRB2100466 \).

</td></tr><tr><td>

Employee Slate \(built for Now Assist\)

</td><td>

1.6.2

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

Licensing Engine

</td><td>

6.6.1

</td><td>

Security fix.

</td></tr><tr><td>

AI Control Tower - Evaluations

</td><td>

4.2.3

</td><td>

New:

 -   Direct trace access for AI agent usage mismatches. Users can now go directly to traces where a mismatch was detected between AI agent usage and declared purpose, instead of opening the parent asset record.
-   Severity-based grouping of AI agent quality and safety score drops. A new recommendation groups related score drops across multiple assets by severity level, displaying them on a single card.
-   Expanded agentic AI performance monitoring options. The Monitor agent activity chart now supports filtering by top five lowest or highest performing metrics, or viewing performance for a specific metric.
-   Detailed metric scores and LLM judge reasoning in session details. Users can view a list of lowest scoring metrics and the LLM judge's reasoning in Quality and Safety score cards on the Session details page.
-   Toggle between input and output in trace details. Users can now switch between input and output views when examining trace details.

 Fixed:

 -   Redundant session scores and aggregate scores have been removed; details are now available inside the scores boxes.
-   The Privileged Access Detector score now displays as 0% in red, reflecting the correct status.
-   Custom date selection issues in the inventory monitor page have been addressed.
-   Discovery issues affecting Agentic Client type assets have been resolved.
-   Duplicate insights have been eliminated.

</td></tr><tr><td>

sn-app-par-components-share-dialog

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Control Tower

</td><td>

7.1.9

</td><td>

Inventory and Discovery.

 New:

 -   Connectors: Trace Collector discovers Tools. Hyperscaler connectors install automatically. Anthropic discovers Agents via Beta APIs and supports MID servers. GCP imports Gemini Enterprise App Agents with clearer errors. Microsoft adds attributes and tag-based discovery. Databricks adds Domain Separation. GitHub discovers organizations, repositories, and Copilot agents, with scheduled imports and Cloud and Enterprise support.
-   AI Gateway: Client based access policies in AI Gateway to limit each MCP client to specific tools on an MCP server.

 Changed: GCP Beta API usage UX updated.

 Fixed:

 -   AI Discovery Agentic Client support and staging domain fallback.
-   Anthropic false success on Test Connection; LangGraph duplicates and standalone run usage; several GCP issues.

 Govern.

 New: AI Policy Framework v1.2: AI agent containment \(kill switch\) using policy-based automation.

 Fixed:

 -   Playbook and lifecycle fixes in AI Risk and Compliance, and AI Risk and Asset Management.
-   Rejection comments display; rejected requests set to 'Cancelled.'.

 Secure.

 Changed:

 -   In Settings, the Security tab has been restructured into these sub-tabs: Overview, Runtime, Post-runtime, and Security insights. These sub-tabs correspond to metrics they configure, except Security insights. Security insights shows the status of the AICT Security Analyzer agent.
-   In Settings, in the Runtime sub-tab, the link to configure data patterns changed to go to Anonymization policies in Data Privacy.
-   In Settings, in the Post-runtime and Security insights sub-tabs, the user is asked to consent to consumption of assists when enabling settings.
-   In the Post-runtime tab, when you select Configure, you are now redirected to Settings to update your configuration instead of to a side panel.
-   AICT correctness detection is renamed to Correctness detection.
-   The Contained agents list is renamed Agent containment list and you can now filter the list by agent.

 Fixed:

 -   In Settings, the Data privacy tab shows anonymization disabled for a data pattern. \( PRB2104868 \).
-   Post-runtime tab heatmap is missing hover details and has an empty Provider column. \( PRB2097211 \).
-   In the Post-runtime tab, correctness detection events show JSON in the Description column instead of readable justification text. \( PRB2098772 \).
-   Agent map shows risk and owner data from the wrong instance's agent. \( PRB2094174 \).
-   Overview page load time regressed. \( PRB2093094 \).
-   Managed-asset filtering disabled when an instance doesn't have governed assets, causing all assets to be analyzed. \( PRB2100466 \).

 Monitor.

 New:

 -   Direct trace access for usage mismatches.
-   Severity-based grouping of score drops.
-   Agent activity chart filters by top or bottom five metrics.
-   Metric scores and LLM judge reasoning on Session details.
-   Input and output toggle in trace details.

 Changed:

 -   Arc traces evaluated at asset level for Agentic Client assets; Tools discovery and evaluation added.
-   Reduced insight noise; widget customization across AICT pages.

 Fixed:

 -   Redundant session scores removed; Privileged Access Detector shows 0% in red.
-   Custom date selection and duplicate insights.

 Measure.

 Fixed:

 -   Functional and non-functional IT defects.
-   Creator metrics for managed and unmanaged AI systems.

 Foundations.

 Changed: AINPX UI: AI Gateway access management, runtime security configuration, a Security Insights tab, connector upgrades, and LLM-based deduplication.

 Fixed:

 -   EA for AICT domain separation on AI Portfolio widgets.
-   AWH: correct Tool Groups count, MCP sync job errors, and catalog population on new instances.
-   Otto: manufacturer, vendor, and owned\_by details resolve correctly.

 Full details: https://www.servicenow.com/docs/r/release-notes/ai-control-tower-rn.html.

</td></tr><tr><td>

AI Admin Center

</td><td>

6.2.5

</td><td>

New features.

 -   First release of AI Admin Center using the next generation Lux application experience and design system.
-   Instance health creates a consolidated view of AI plug-in installation and health tracking with integration back into Application Manager.
-   Upgrade planning analyzes your current instance against a targeted upgrade version allowing you to see what may be changed or impacted during the updgrade process. It covers areas such as new and deprecated features, impacts to customizations, and application compatibility changes all from one place.
-   Intent management enables creation and association of your AI agents to intents for better traceability, reporting, and case management.
-   System property registry provides an admin-facing view into AI related system properties, their descriptions, and current value. It enables transparency and better self-discovery of current config settings impacting AI on the instance.
-   Assist consumption analytics allows you to track and manage your AI usage. It supports views by asset type, usage bands, and user-attributed department.
-   Self-service troubleshooting conversational experience, including issue classification, diagnosis, and recommended remediation for core AI admin use cases.

 Other.

 -   Minor enhancements to existing capabilities related to AI Agent Advisor and settings.
-   Minor defect fixes.

</td></tr><tr><td>

sn-app-par-components-info-panel

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Native Experience for AI Control Tower - ServicenowAI

</td><td>

4.0.6

</td><td>

AI Control Tower adds new capabilities across discovery, governance, security, monitoring, and measurement of AI usage.

 Inventory and Discovery.

 Shadow AI Discovery:

 New:

 -   Details about the AI service detected, including models used, users, departments, devices, and event data.
-   Guidance on unknown users/devices.
-   End-user input surfaced for AI services detected via ACC.
-   Ability to turn off this UI for data protection.
-   Block capability for departments using an AI service detected via ACC.

 Changed: Lifetime aggregations are limited to 3 years.

 Govern.

 New: AI and amp; Data Marketplace : Streamline the request process for business users by allowing them to select from already approved use cases and models, reducing friction and complexity in submitting requests.

 Secure.

 New: AI Security Operator role - lets teams delegate agent containment \(deactivate/reinstate\) without granting full AI Steward access.

 Changed:

 -   Smarter Overview recommendations - 'Top Recommendations' now ranks agents by critical security events \(with agent name, event count, threat categories\) instead of mixing in the raw events list. Overview and Post-runtime event lists are now consistent with each other.
-   Four customer-reported bugs Fixed: stale tabs after navigation, 'View source record' misrouting to raw trace data, a hidden Security and Privacy tab in the legacy UI, and silent AWS Bedrock block/unblock failures.
-   Action required on upgrade: the base Traceloop Warehouse connection is Removed: customers using Traceloop-based external AI metrics must recreate the connection and credential; sampling-rate/max-skill-call defaults also reset \(existing Detection-enabled settings are untouched\).

 Monitor.

 Changed:

 -   Arc dependency - Discover and Evaluate Arc traces at Asset Level for assets categorized as 'Agentic Client'.
-   Tools discovery and evaluation.
-   UI design enhancements for metric line graph and amp; session details page.
-   Arc-Mosaic dependency to support InstanceInfoAPI.
-   TL insights enhancements \(Group insights to reduce the noise\).
-   Update EvalPurposeUsage\(Mismatch\) insight to redirect to trace-level view.
-   Add aggregated metric insight \(with categorize data\) with severity-level grouping.
-   Widget customization capability support across ALL AICT pages.

 Measure.

 New:

 -   Sub-vendor AI costs: Set a rate for a specific service from an integrated vendor, such as an agent platform. The sub-vendor rate takes precedence over the vendor rate. The vendor rate applies to any usage that doesn't have a sub-vendor rate.
-   Subscription AI costs: Record per-seat subscription costs for integrated and non-integrated vendors. Specify the number of licensed seats, the cost per seat, and the contract dates. Optionally, add a one-time setup fee and distribute it over a set number of months so that it's included in the estimated monthly cost.

 Changed:

 -   Assign costs to specific services from integrated vendors.
-   Include per-seat subscription costs in AI cost tracking.

 For full details, see AI Control Tower release notes.

</td></tr><tr><td>

Alert Assist

</td><td>

3.16.3

</td><td>

Fixed:

 -   Response token limit for skills should be increased from 1000 to 2000.
-   Disable Autonomous Correlation skill running by default.
-   Alert resolution table \(sn\_em\_ai\_alert\_resolution\) - not all alerts correctly flagged as processed by AI.
-   Run Service Analysis subflow is on a wrong priority.
-   A security fix was implemented.

</td></tr><tr><td>

AI SGC Discovery

</td><td>

2.2.0

</td><td>

AI Discovery plugin installs Hyperscalar connectors automatically. When the AI Discovery plugin is enabled, Hyperscalar connectors are provisioned without manual setup, streamlining integration for customers.

</td></tr><tr><td>

Service Exchange - Prime

</td><td>

1.1.14

</td><td>

Fixed:

 -   Fixed the Service Exchange Knowledge Assistant replying 'Service Exchange is not installed on this instance' on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
-   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
-   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.

</td></tr><tr><td>

ServiceNow AI Lens Core

</td><td>

8.2.1

</td><td>

Changed:

 -   Performance related to form load and authentication improved.
-   The Lens installer download link changed and it now includes the ServiceNow-AI-Lens subfolder.

</td></tr><tr><td>

sn-app-par-components-create-indicator-modal

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Cloud Cost Management Advanced

</td><td>

1.1.1

</td><td>

This patch release contains fixes to replace generic model aliases with concrete model identifiers, Genai platform plugin version refresh to 13.2.0, SN AI platform advanced version to 3.2.0 and Otto for CCM version to 1.1.1.

</td></tr><tr><td>

sn-app-par-components-component-builder

</td><td>

8.4.12

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes OOM errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Subscription Management v2

</td><td>

6.6.1

</td><td>

Security fix.

</td></tr><tr><td>

Platform AI Agents and Skills

</td><td>

14.2.5

</td><td>

This release includes internal updates. No customer facing release notes included.

</td></tr><tr><td>

Setup Hub Content

</td><td>

6.1.1

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

AI Control Tower for ServiceNow Otto

</td><td>

7.1.2

</td><td>

See AI Control Tower main store listing for the complete release notes. This app is a dependency of the overall AI Control Tower product.

</td></tr><tr><td>

Core Business Suite Prime for Workplace Services

</td><td>

3.3.5

</td><td>

Resolved defects related to upgrading the WSD application version in Core Business Suite \(CBS\).

</td></tr><tr><td>

Telecommunications Advanced

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

ServiceNow Otto for Telecommunications Service Management

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

AI Service Graph Connector for Microsoft

</td><td>

3.3.1

</td><td>

-   Discovery of additional Attributes.
-   Tag based discovery.

</td></tr><tr><td>

Service Exchange - Foundation

</td><td>

1.1.14

</td><td>

Fixed:

 -   Fixed the Service Exchange Knowledge Assistant replying 'Service Exchange is not installed on this instance' on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
-   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
-   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.

</td></tr><tr><td>

Customer Service Management AI agent collection

</td><td>

9.0.2

</td><td>

-   Similar historical case search: Fixed the similar historical case search for the CRM AI Specialist, so it finds and returns similar past cases correctly.
-   Duplicate detection: Enhanced duplicate detection for the CRM AI Specialist.
-   A confirmed duplicate now uses a single duplicate\_detected outcome across the worker state mapping, response template choices, CRM Case AI Agent instructions and the Post Activity Note action. The case closes and the run finishes instead of ending in Awaiting Info.
-   Duplicate detection now runs before sentiment in assess\_case. A duplicate skips sentiment, intent and field prediction. An escalation skips only field prediction.
-   Duplicates are handled in both execution modes. Autopilot posts the customer note and closes the case. Copilot keeps the case closed instead of routing it back to New and reassigning it.
-   The agent no longer waits for a customer reply after a duplicate note, so it doesn't run the follow-up step on a closed case.
-   Dashboard analytics record duplicate\_detected as the closed state.
-   The fetch\_activity\_note\_template and Save Activity Notes tools list the exact allowed states \(solution\_proposed, awaiting\_info, reassign, duplicate\_detected\). The agent now posts the correct customer note for a duplicate instead of the solution-proposed one.
-   Record lookup and Triage cases wrap-up:
-   Records now resolve correctly when record numbers are duplicated across tables.
-   The Triage cases wrap-up can now update work notes by record number.
-   Triage cases flows: The 'Interaction - Triage cases' trigger flows now run as the session user instead of the system user. Actions in these flows now respect the user's access and show the right user as the actor.

</td></tr><tr><td>

Telecommunications Foundation

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)

</td><td>

11.0.2

</td><td>

Changed: SPO MCP Server tools now carry standard MCP tool annotations \(read-only and destructive hints\), and the execute-task-action tool supports idempotency.

</td></tr><tr><td>

FSM - Advanced

</td><td>

2.2.1

</td><td>

New:

 -   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.

 Changed:

 -   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.

 Removed:

 -   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

ServiceNow Otto for OT Service Management

</td><td>

3.1.6

</td><td>

Fixed: Updated metadata.

</td></tr><tr><td>

sn-viz-designer

</td><td>

8.4.8

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

AI Agents for Service Exchange Provider

</td><td>

1.1.13

</td><td>

Fixed:

 -   Fixed the Service Exchange Knowledge Assistant replying 'Service Exchange is not installed on this instance' on instances where Service Exchange was installed through the provider or consumer tier. The assistant now detects the installed version and answers the question.
-   Fixed tables owned by another application being re-scoped to a different scope when the app was installed, which caused cross-scope issues.
-   Corrected the access control names for the Service Exchange Knowledge Assistant and the Service Exchange Assistant so they follow the platform's standard naming.

</td></tr><tr><td>

ServiceNow Otto for Cloud Cost Management

</td><td>

1.1.1

</td><td>

This patch release contains fixes to replace generic model aliases with concrete model identifiers and Genai platform plugin version refresh to 13.2.0.

</td></tr><tr><td>

sn-app-analytics-center

</td><td>

8.4.7

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

Goal Framework for SPM

</td><td>

2.13.0

</td><td>

New:

 -   Align goals and targets to fiscal periods to match your organization's goal and OKR processes.
-   Select a fiscal or Gregorian calendar for goals using a global system property.
-   Check-in frequencies follow the selected fiscal or Gregorian calendar.

</td></tr><tr><td>

sn-app-kpi-details

</td><td>

8.0.3

</td><td>

Fixed:

 -   Saving 'Apply to Hierarchy' writes a large JSON object to sys\_user\_preference, which causes Out of Memory errors.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.
-   Dashboard layout becomes inconsistent after discarding changes in edit mode, causing widget gaps and overlaps until the page is refreshed.
-   Data Visualization creation flow: Chart Type selection page no longer shown.
-   The Save button is greyed out in Platform Analytics dashboards.
-   Additional filter conditions in 'Group by' filter are broken in bar chart visuals after applying the Platform Analytics 8.4.6 upgrade.

</td></tr><tr><td>

CSM - Prime

</td><td>

2.2.3

</td><td>

SysCode change \(INTERNAL\).

</td></tr><tr><td>

ServiceNow Otto for Platform

</td><td>

13.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

Data Grid UI Component

</td><td>

26.0.15

</td><td>

Fixed:

 -   Resolved an issue where the group-by label was missing from the Grouped by header.
-   Resolved an issue where Agent Workspace failed to load with sn-datagrid version 25.1.1 or later because of a null translation message in the column expand and collapse aria-label.
-   Resolved horizontal scrolling issues that occurred after using Autofit all columns in the data grid.

 Fixed \(accessibility\):

 -   Resolved keyboard focus behavior issues by adding accessibility customization options to the data grid component.
-   Resolved a WCAG 1.3.1 accessibility violation in the sn-datagrid component caused by invalid child elements and the aria-busy loader.
-   Resolved an issue where icons did not meet the WCAG 2.2 AA minimum target size requirement \(Success Criterion 2.5.8\).
-   Resolved an issue where keyboard focus landed on the entire table instead of individual cells.

</td></tr><tr><td>

ServiceNow Otto for Setup

</td><td>

6.1.1

</td><td>

New: Premium chat is the enhanced Otto chat experience that coordinates AI agents and skills behind the scenes to complete multi-step tasks.

 -   ServiceNow Otto for Setup now runs exclusively on Premium chat. Hierarchical Agents have been disabled, along with the related Hierarchical Agents infrastructure and conversion artifacts.
-   ServiceNow Otto for Setup requires Premium chat. Customers who don't have Premium chat enabled see a banner prompting them to turn it on, with a Go to settings button that links directly to the settings page.

</td></tr><tr><td>

AI Experience Framework Components for Setup Hub

</td><td>

1.6.0

</td><td>

Key features.

 -   Source code support for Setup Hub widgets.
-   Fixed the Moveworks Admin Config UI for Headstart save errors.

</td></tr><tr><td>

ServiceNow Otto for IT Service Management \(ITSM\)

</td><td>

18.1.0

</td><td>

Changed:

 -   Gemini 3.5 Flash and Claude Sonnet 4.6 model updates.
-   Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority.
-   Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases.
-   The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite.
-   Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default.
-   The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default.
-   The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.

 Fixed:

 -   Create incident AI agent in Virtual Agent.
-   The agent now shows a closing message after the user confirms that the issue is resolved.
-   Investigate and resolve incidents.
-   The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.'.
-   Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.
-   Find catalog item AI agent.
-   The agent now generates a response in AI Agent Studio.
-   Incident classification and triage.
-   The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only.
-   The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.
-   Post incident report.
-   Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.
-   Change outage assistant AI agent.
-   The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy.
-   When a date is ambiguous, the agent now asks the user to confirm the day and month.
-   Suggest configuration items for a change request workflow.
-   The Configuration Item Suggestion no longer shows tags.
-   Flow Designer.
-   The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.
-   Resolve modal in Service Operations Workspace.
-   Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.
-   AI Search Assist for incident record producers.
-   AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used.
-   It now uses the search profile configured for the record producer when one is set.
-   Translation fixes added.

</td></tr><tr><td>

Playbook Experience

</td><td>

29.7.8

</td><td>

Fixed:

 -   Fixed an issue where the playbook context loaded incorrectly.
-   Fixed an issue where an activity that was In Progress remained in the Canceled state after a restart.

</td></tr><tr><td>

Setup Hub Common

</td><td>

6.1.2

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

AI Service Graph Connector for Amazon

</td><td>

2.3.4

</td><td>

Improved error messaging.

 -   Performance and scale.
-   SageMaker model cards and model tags are imported again. A previous update had caused these calls to fail with a 'configuration problem in the connector' error.

</td></tr><tr><td>

ITSM MCP Server

</td><td>

3.3.4

</td><td>

Changed: Version upgrades of dependent apps.

</td></tr><tr><td>

AI Agents for CSM - Major Issue Management

</td><td>

1.0.0

</td><td>

New: Introduces AI-driven similarity search and case correlation to automatically identify related cases, associate them with major cases, or propose new major case candidates.

</td></tr><tr><td>

Omnichannel Callback

</td><td>

2.1.1

</td><td>

Fixed: Added the missing translation for the alert message.

</td></tr><tr><td>

ServiceNow Otto for Digital End-user Experience \(DEX\)

</td><td>

5.3.0

</td><td>

Fixed: The DEX remediation trigger AI agent now receives the device operating system. Supported remedial actions run on end-user devices instead of being blocked.

</td></tr><tr><td>

CMDB MCP Server

</td><td>

2.1.0

</td><td>

New: The Get CI Topology and Get Impacted Items tools use the V2 Impact Analysis agent.

 Changed: Get CI Topology takes a change request or incident number in the task\_number parameter instead of a CI sys\_id in ci\_sys\_id. Update MCP clients to pass task\_number. Get Impacted Items continues to take change\_request\_number.

</td></tr><tr><td>

AI Specialists for HR Service Delivery

</td><td>

1.1.1

</td><td>

-   Fixed:
-   Backend defect fixes, AI agents' prompts refinement, and other minor enhancements.

</td></tr><tr><td>

AI Metric Engine

</td><td>

2.3.1

</td><td>

Changed: Build related changes that does not affect features.

</td></tr><tr><td>

AI Agents for AIOps

</td><td>

1.16.1

</td><td>

Fixed:

 -   Fix REST endpoint ai\_insights/trigger when working in autonomous mode.
-   Cmn\_department record installed by AI Agents for AIOps plugin should be removed.
-   Avoid SRE execution when alert is closed by the AI Specialist.
-   Fix parsing issues in KB skill responses as JSON.
-   During manual assignment to ai worker, unneeded check for 'handle unassigned' is happening.
-   Workflow status marked as error in em\_gai and AI insights lost when autonomous summarization JSON has invalid escape sequences.
-   Run Service Analysis fails on alert\_id input causing 'No record found' error \(4% rate on customer instance\).

 Changed: Support Gemma model for AI Search.

</td></tr><tr><td>

ServiceNow Otto for Platform Prime

</td><td>

3.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Advanced

</td><td>

3.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

Project Workspace

</td><td>

7.7.4

</td><td>

Fixed: A few workspace defects are fixed as part of this release.

</td></tr><tr><td>

ServiceNow Otto for IT Operations Management \(ITOM\)

</td><td>

2.10.0

</td><td>

New: Added the AIOps AI Specialist, now generally available. The specialist triages alerts, investigates probable cause using your CMDB, topology, and operational context, and closes noisy alerts so operators can focus on issues requiring human attention.

</td></tr><tr><td>

AI Agents for CSM - Complaint Case

</td><td>

1.5.2

</td><td>

Fixed: Defect fix to address the cross scope issues.

</td></tr><tr><td>

AI Control Tower Core

</td><td>

9.1.2

</td><td>

See AI Control Tower main store listing for the complete release notes. This app is a dependency of the overall AI Control Tower product.

</td></tr><tr><td>

Assist Order Management AI Agent

</td><td>

2.1.7

</td><td>

This release contains minor defect fixes.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent

</td><td>

24.0.4

</td><td>

New:

 -   Admins can now configure advanced voice assistant behaviors through a unified user interface. Admins can enable or disable user interruption management, utterance labeling, transfer deflection, conversation cache, threat detection, dynamic voice pacing, agent matching, and live transfer safeguards directly in the admin interface. Each feature includes editable prompts and settings for granular control.
-   Admins can now enhance the Language and Voice admin page with improved layout and controls. The updated page covers all relevant states, supports auto-populated welcome messages when a secondary language exists, and exposes a dropdown for adding secondary languages. The 'What is a welcome message?' section is now presented as an accordion.
-   Admins can now adjust bot pacing \(TTS response speed\) in advanced settings. The response speed slider allows selection from slower to faster, with values stored for each assistant.
-   Admins can now link to UI16 condition setup for Promoted Items from the Assistant edit flow. A direct link enables admins to add conditions for Promoted Items, automatically adjusting their order based on defined criteria.
-   Admins can now pull persona customization data for audit purposes. Instance analyzer exports assistant persona and default persona values for all customer instances in a structured format.
-   Admins can now enable voice mode in Chat UI across all assistant deployments. A new configuration option allows the voice mode button to be shown for all assistants.
-   Admins can now test DTMF input in the Testing UI. During active voice mode test calls, a keypad icon opens a popup with a standard 12-key layout. Keypad input is sent as tones and displayed in the test transcript, supporting both single and multi-language scenarios.
-   Admins can now add omni agents alongside voice agents in the add voice agents modal and landing page. The interface supports adding both agent types for expanded coverage.

 Changed:

 -   Admins experience improved user interface for Language and Voice page configuration. The welcome message auto-populates in English when a secondary language is present, the opening message and language input selection sections are updated, and the '+Add language' button is replaced by a drop-down list.
-   Testing UI transcript bubbles have updated styling. Bubble padding is reduced, bubble size is wider, colors match the latest requester experience, and timestamp size is decreased for improved readability.
-   Testing UI now alerts when no AI agents are linked and moves the 'Switch to voice mode' banner to a tooltip. The interface provides clearer feedback and guidance during testing.
-   Admin Test UI now sends authentication tokens via request headers. This change improves authentication reliability during testing.

 Fixed:

 -   Positive feedback header for Virtual Agent now matches the preview shown in Assistant Designer.
-   Conversation history is now correctly flushed before applying sensitivity filters, ensuring accurate filtering and transcript management.

</td></tr><tr><td>

Software Asset Management AI Advanced

</td><td>

2.8.0

</td><td>

Publisher and product normalization during entitlement import is now more accurate. AI automatically searches and reviews potential matches from the SAM Content Library to resolve normalization errors quickly, reducing manual reconciliation work.

</td></tr><tr><td>

AI Risk and Asset Management for ServiceNow AI

</td><td>

1.7.1

</td><td>

Fixed:

 -   Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists, were not working as expected.
-   Rejection comments now display correctly on AI Systems when an asset is rejected.
-   Status updates during asset rejection are now consistent-rejected change and offboarding requests are automatically set to the 'Cancelled' state.

</td></tr><tr><td>

Conversational Integration with Slack

</td><td>

6.1.6

</td><td>

Fixed: Removed the legacy sidebar from the iframe workspace and the related discuss UI action.

 Added the granular feedback for positive feedback in the VA Slack integration.

 Few Defect around citation links, a missing warning message, and a non-functional catalog picker in Slack.

</td></tr><tr><td>

ServiceNow Otto for Strategic Portfolio Management

</td><td>

9.13.0

</td><td>

Changed:

 -   The Target Generation skill now supports fiscal calendar periods. Generated targets include only the check-in frequencies supported by the active calendar. Unsupported or empty values are replaced with the calendar's default frequency.
-   Target forms, AI target generation, Goal Insights, actual value automation, and check-in history now support fiscal calendars:
-   Target forms offer only the check-in frequencies that are valid for the active calendar, with defaults based on the calendar type. The available frequencies update automatically when target dates change.
-   Goal Insights and actual value automation correctly handle fiscal period history and boundaries, including time zone edges.
-   Check-in history records use generated fiscal periods, and imports accept Period as a check-in frequency.
-   Improved the performance and responsiveness of AI status report generation in Project Workspace.

</td></tr><tr><td>

Omni-Experience Standard Feature Set

</td><td>

9.2.0

</td><td>

New: Added support for Sidebar in Lux.

</td></tr><tr><td>

Value Engine

</td><td>

8.0.1

</td><td>

Fixes functional and non functional IT defects in this release.

 Support creator metrics data for both managed and unmanaged ai system with the support of include in dashboard flag.

</td></tr><tr><td>

Third-party Risk Management Prime

</td><td>

23.1.0

</td><td>

Changed:

 -   Updated AI model configuration to support Gemma 4 26B A4B for issue recommendation and summarization skills.
-   Updated skill configuration prompts for TPRM issue summarization with Now LLM Generic model.
-   Updated AI asset subscription records to support Mixed AI Native SKU licensing.

</td></tr><tr><td>

Software Asset Management AI Prime

</td><td>

2.8.0

</td><td>

Publisher and product normalization during entitlement import is now more accurate. AI automatically searches and reviews potential matches from the SAM Content Library to resolve normalization errors quickly, reducing manual reconciliation work.

</td></tr><tr><td>

AWH for AI Control Tower

</td><td>

4.0.4

</td><td>

-   Client-Based Access Control \(CBAC\) lets administrators manage access by client.
-   Allowed tools with an empty list no longer return incorrect results in the API.
-   CBAC policy names are now unique across servers.
-   Access Management on DC instances now shows the correct Tool Groups count from the start.
-   The 'Sync MCP Server Registry' job no longer reports 'complete\_with\_errors' for intentionally skipped emoji records.
-   The MCP server catalog is no longer empty on new instances until the first weekly sync.

</td></tr><tr><td>

AI Troubleshooting

</td><td>

4.1.7

</td><td>

-   Troubleshoot setup issues for Now Assist in Virtual Agent, AI Search, and Now Assist skills in the Now Assist Admin console.
-   Set up proactive error monitoring to automate checks for execution errors and alert when acceptable threshold is crossed.
-   View actionable list of identified underlying issues for quick problem resolution.

</td></tr><tr><td>

SPM Planning Attributes Core

</td><td>

1.19.2

</td><td>

Fixed: Added translations for message in Project Checklist tab in Project workspace.

</td></tr><tr><td>

AICT UI Application

</td><td>

5.0.10

</td><td>

-   AI Gateway access management: RBAC on/off toggle, Client access policies \(create, edit, delete\), role-gated Arc policies tab with gate-rule editing.
-   Runtime security configuration: Post-runtime config for internal and external systems, new Runtime tab holding Data Privacy settings, Security Analyzer toggle, AISP metric consent.
-   Security Insights tab: New insights view. Security score panel moved to the Overview tab.
-   Connector upgrades: Azure Foundry OAuth plus resource ID support, Veza connector Check API, ACC ingestion mode.
-   LLM-based deduplication: New card in AI Agents settings.

</td></tr><tr><td>

ServiceNow Otto Conversational Data Collection

</td><td>

10.2.41

</td><td>

PRB2029691 resolved dynamic choice lists not loading properly.

</td></tr><tr><td>

AI Risk and Compliance Integration with Control Tower

</td><td>

23.2.1

</td><td>

Fixed: Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists were not working as expected.

</td></tr><tr><td>

Resource Management Workspace

</td><td>

5.11.3

</td><td>

Fixed:

 -   The allocation summary modal displayed for child user assignments is showing doubled value for parent assignment.
-   Tooltip transaltions for 'Primary action', 'More actions'.

</td></tr><tr><td>

Human Resources: Service Portal

</td><td>

44.4.2

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

AI Asset Management

</td><td>

6.3.4

</td><td>

What's New:

 -   Domain separation for lifecycle work items - Users now see only lifecycle requests and tasks within their current domain and child domains in Activity Center and Home views.
-   Onboarding Playbook with dynamic, risk-based execution - Streamline lifecycle task management with intelligent playbook-driven onboarding.

 What's fixed.

 -   Rejection comments now display correctly on AI Systems when an asset is rejected.
-   Status updates during asset rejection are now consistent-rejected change and offboarding requests automatically set to 'Canceled' state.

</td></tr><tr><td>

Strategic Portfolio Management - Advanced

</td><td>

1.3.2

</td><td>

New: Added AI Native SKU support for SPM Advanced, enabling access to AI-powered Strategic Portfolio Management features.

</td></tr><tr><td>

Enterprise Data Transform

</td><td>

1.0.3

</td><td>

Changed: Subscription review record from ServiceNow Enterprise Asset Management \(com.sn\_eam\) to ServiceNow Otto for Enterprise Asset Management \(com.sn\_eam\_now\_assist\).

</td></tr><tr><td>

Chat Summarization for Virtual Agent

</td><td>

1.12.10

</td><td>

Fixed: Chat summarization responses now display up to 1000 tokens, resolving previous truncation issues for longer outputs.

</td></tr><tr><td>

Portfolio Planning

</td><td>

8.20.0

</td><td>

Changed:

 -   The Record History tab is now hidden on the substate and WIP limits table forms.
-   Users with the sn\_align\_core.apw\_admin role can now edit and manage demand experiences.

 Fixed:

 -   Resolved an issue where resources in demands were not displayed based on the user's resource role.
-   Resolved an issue where the demand record page failed to load when users without the demand user role opened a demand with a playbook.

</td></tr><tr><td>

ServiceNow Otto for Setup Core

</td><td>

5.1.1

</td><td>

New: Premium chat is the enhanced Otto chat experience that coordinates AI agents and skills behind the scenes to complete multi-step tasks.

 -   ServiceNow Otto for Setup now runs exclusively on Premium chat. Hierarchical Agents have been disabled, along with the related Hierarchical Agents infrastructure and conversion artifacts.
-   ServiceNow Otto for Setup requires Premium chat. Users who don't have Premium chat enabled see a banner prompting them to turn it on, with a 'Go to settings' button that links directly to the settings page.

</td></tr></tbody>
</table>|App name|Version number|Last updated|
|--------|--------------|------------|
|Store app certification|Version|Market launch date|
|Compatibility Management|6.7.0|2026-09-10|
|Impact Value Management - App Engine|3.0.1|2026-10-08|
|Impact Value Management - Governance, Risk, and Compliance|4.0.1|2026-10-08|
|Impact Value Management - Enterprise Architecture|3.0.1|2026-10-08|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Impact Value Management - Security Operations|4.0.4|2026-10-08|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Impact Value Management - Strategic Portfolio Management|4.0.3|2026-10-08|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Strategic Portfolio Management - Prime|1.2.3|2026-11-05|
|Software Asset Management integration with Workday|1.0.12|2025-01-30|
|Product Configurator|1.0.1|2024-11-07|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Vulnerability Response Patch Orchestration|2.2.5|2025-05-01|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Oracle Financial Cloud Spoke|1.2.0|2025-11-06|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Financial Services Document Management|1.3.1|2022-02-03|
|Document Approval App Template|28.2.1|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|API Service Graph Connector for Kong Gateway|2.1.0|2025-10-16|
|AES Catalog Builder Wizard|28.2.1|2025-12-11|
|App Collaboration Component|28.2.1|2025-12-11|
|AES Flow Wizards|28.2.1|2025-12-11|
|Collaboration Request|28.2.1|2025-12-11|
|Creator Studio Configurations|28.2.1|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|AES Mobile Wizards|28.2.1|2025-12-11|
|AES Table Builder Wizard|28.2.1|2025-12-11|
|AES Role Builder|28.2.1|2025-12-11|
|AES Catalog Builder|28.2.1|2025-12-11|
|Event Registration App Template|28.2.1|2025-12-11|
|AES Mobile Templates|28.2.1|2025-12-11|
|AES Workspace UI Template|28.2.1|2025-12-11|
|sn-topology-map|4.0.0|2025-07-31|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Now Learning Integration|1.0.3|2024-02-01|
|Order Management Portal|2.1.0|2025-07-31|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|AES Decision Table Builder Wizard|4.0.0|2023-02-02|
|Migration Utility for Service Operations Workspace|2.3.1|2025-05-01|
|CLI Metadata|1.1.2|2021-04-15|
|Google Cloud VPC Access Spoke|1.0.1|2022-09-01|
|Check Point Integration for Security Operations|10.4.10|2025-07-31|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Observability Commons for CMDB|1.1.0|2023-11-02|
|CDM File Uploader|1.0.1|2023-11-02|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Workforce Optimization integration with Microsoft Outlook|1.3.0|2025-12-11|
|MS Teams Activities for PAD|1.0.3|2023-01-12|
|Service Graph Connector for NOKIA Altiplano|1.2.1|2025-12-11|
|Ethoca Spoke|3.0.1|2025-07-31|
|Aha! Spoke|1.7.2|2026-01-20|
|Kubernetes Spoke|1.3.0|2025-09-10|
|Guided Decisions|38.0.2|2025-12-11|
|Plivo Spoke|1.2.0|2025-11-06|
|Microsoft Active Directory v2 Spoke|2.5.1|2025-10-16|
|Personal Lines Claims|4.4.0|2026-03-12|
|Application Portfolio Management integration with Risk Management|1.0.2|2023-05-04|
|Tasks for mobile|27.1.0|2024-11-07|
|App Engine Studio|28.2.1|2025-12-11|
|AES Notification Builder Component|28.2.1|2025-12-11|
|Inventory Tracker App Template|28.2.1|2025-12-11|
|Service Request Management App Template|28.2.1|2025-12-11|
|AES Role Builder Component|28.2.1|2025-12-11|
|AES Portal UI Template|28.2.1|2025-12-11|
|Google Cloud SQL Spoke|1.0.2|2023-09-07|
|Now Assist for Service Graph Connectors|1.1.0|2025-01-30|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Workforce Optimization Configurable Workspace UI Components|4.4.1|2025-12-11|
|Workforce Optimization Configurable Workspace Core|1.11.0|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Customer Service Virtual Agent Conversations|1.0.5|2026-04-09|
|Service Graph Connector for OpenTelemetry|1.4.1|2024-05-09|
|Lucidchart Integration|2.4.1|2025-01-30|
|ArcSight Logger Integration for Security Operations|10.4.1|2024-11-07|
|Flow Templates for HR Management|1.4.4|2023-04-06|
|Google Cloud Pub Sub Spoke|1.0.4|2024-09-10|
|Utility Actions Spoke|1.3.0|2024-10-03|
|Cloud Migration Assessment|1.4.0|2024-11-07|
|Microsoft Azure Virtual Machine Spoke|2.0.0|2024-11-07|
|Microsoft Azure SQL Database Spoke|2.0.0|2024-11-07|
|Tasks for mobile|27.1.0|2024-11-07|
|Guidance|45.0.2|2026-09-10|
|Financial Services Document Management|1.3.1|2022-02-03|
|External Content Connectors Viva Engage|7.0.7|2026-05-28|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Credly Spoke|1.1.0|2026-06-16|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Dispute Rules Content Pack for Mastercard|3.0.0|2025-12-11|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Financial Services Document Management|1.3.1|2022-02-03|
|AES Flow Templates|28.2.1|2025-12-11|
|Customer Service RMA AI Agents|1.1.4|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Case Playbook for Product Support|6.0.1|2025-07-31|
|Magnit Spoke|1.2.1|2023-09-07|
|Customer Install Base Characteristics|2.5.4|2026-09-10|
|Order Management Portal|2.1.0|2025-07-31|
|Password Reset integration for Microsoft Active Directory|4.0.0|2025-07-31|
|Google Sheets Spoke|1.0.7|2023-09-20|
|AES UI Template Wizards|28.2.1|2025-12-11|
|Security Operations PhishTank Integration|10.5.0|2024-08-01|
|Amazon Elastic Container Service Spoke|1.0.2|2023-09-07|
|Microsoft Teams Chat Connector for Security Incident Management|1.2.30|2025-10-16|
|Service Operations Workspace Metric Explorer APIs|23.4.0|2025-07-31|
|Dun and Bradstreet DirectPlus Spoke|1.0.0|2025-01-30|
|Google Cloud Virtual Network Spoke|1.0.5|2023-09-07|
|GRC: Cybersecurity Controls Accelerator|18.1.0|2024-06-06|
|Ansible Spoke|2.2.9|2024-12-05|
|FSO - Advanced|1.0.0|2026-04-09|
|Flow Templates for Cloud Services|1.2.3|2023-01-12|
|Flow Templates for Service Desk|1.0.3|2023-04-06|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Financial Services Document Management|1.3.1|2022-02-03|
|DLP Incident Response integration with Proofpoint|1.1.0|2025-12-11|
|Card data security|1.0.1|2025-07-31|
|Dispute Rules Content Pack for Mastercard|3.0.0|2025-12-11|
|Google Docs Spoke|1.3.0|2025-09-10|
|Service Graph Connector for Infoblox|1.4.0|2025-07-31|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|External Content Connectors Admin|9.0.6|2026-09-10|
|Application Portfolio Management integration with Policy and Compliance|1.0.3|2023-05-04|
|Industry Core|1.0.9|2022-12-01|
|Service Graph Connector Integration for Claroty CTD|2.1.8|2025-05-01|
|Indoor Mapping for Assets|1.0.2|2025-10-16|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Microsoft Azure Artifacts Spoke|1.1.0|2024-11-07|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Insurance Claims Core|3.6.2|2026-08-07|
|Autonomous Engineer|30.1.0|2026-10-08|
|Workplace Move Management|1.14.5|2026-07-09|
|Order Management Portal|2.1.0|2025-07-31|
|HR Service Delivery Portal UI Components|1.0.5|2024-05-09|
|AI Experience Framework|1.4.3|2026-10-29|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Vulnerability Response Patch Orchestration with HCL Bigfix|1.3.0|2025-05-01|
|Amazon SNS Spoke|1.1.0|2023-09-07|
|GRC: Business Continuity Management User - Lite|5.0.1|2023-08-03|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Outlook Actionable Messages|4.7.0|2026-06-16|
|Export entities|3.6.0|2026-10-08|
|BigFix Inventory Spoke|1.5.4|2023-09-07|
|Time Off Request App Template|28.2.1|2025-12-11|
|Inventory Number Management|5.0.0|2025-07-31|
|Workforce Optimization Common|1.7.0|2025-12-11|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Oracle EBS Spoke|1.13.2|2025-07-10|
|Insurance Special Investigations|2.5.0|2026-03-12|
|Card data security|1.0.1|2025-07-31|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Event Inquiry|1.4.0|2025-07-31|
|Financial Services Operations AI agent collection|4.3.1|2026-08-07|
|FSO - Prime|1.0.0|2026-04-09|
|Amazon S3 Spoke|1.2.1|2024-09-10|
|Notify Connector for Microsoft Teams|2.10.0|2025-12-11|
|Cloud Action Library|1.4.0|2024-11-07|
|UI Components for Customer Portals|5.1.0|2026-09-10|
|sn-next-best-action-list|41.0.4|2026-09-10|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Sales and Order Management for Telecommunications - Advanced|3.0.4|2026-10-08|
|FSM - Foundation|2.2.1|2026-11-05|
|Insurance Claims Core|3.6.2|2026-08-07|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Retail MCP Server|1.0.1|2026-10-08|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|CTO Voice AI Agents|2.2.0|2026-10-08|
|Collaborative Work Management - Advanced|2.2.2|2026-10-08|
|SCCM Usage Metering Spoke|1.0.2|2023-09-07|
|GRC: integrations with third-party content|18.1.0|2024-06-06|
|CSM Contributor User|2.5.3|2026-09-10|
|Okta Spoke|4.7.1|2025-11-06|
|Commercial Lines Claims|4.4.0|2026-03-12|
|F5 BIG-IP Spoke|1.3.0|2025-09-10|
|Digital Signature API|26.0.0|2024-08-01|
|External Content Connectors Asana|7.0.7|2026-05-28|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Microsoft Dynamics CRM Spoke|1.9.0|2025-11-06|
|Generative AI Controller|15.2.1|2026-11-05|
|sn-app-par-components-dashboard-categories|8.4.12|2026-11-05|
|sn-guided-action-playbook-card|33.0.1|2025-12-11|
|Model Context Protocol Server|1.9.5|2026-11-05|
|Knowledge Graph|8.4.2|2026-11-05|
|Technology Foundation|1.0.17|2026-10-08|
|ServiceNow Otto for CSM Major Issue Management|1.3.1|2026-11-05|
|ServiceNow Otto for Finance and Procurement|8.0.0|2026-09-10|
|Employee experience taxonomy|28.2.5|2025-12-11|
|Expanded Model and Asset Classes|2.17.1|2026-09-10|
|Quote AI agent|3.0.8|2026-09-10|
|sn-smart-assessment-connected|23.0.4|2026-09-10|
|Usage Insights Application|6.4.2|2026-09-10|
|WSD - Advanced|1.0.2|2026-06-16|
|Security Operations RiskIQ Integration|10.4.1|2024-08-01|
|OneLogin Spoke|1.0.2|2023-09-07|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Order Case Self Service|2.2.0|2026-09-10|
|Financial Services Operations Core|12.4.2|2026-08-07|
|Performance Analytics Content Pack for Cloud Resources|1.5.0|2024-11-07|
|API Service Graph Connector for AWS API Gateway|2.2.0|2025-09-10|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|External Content Connectors Monday.com|7.0.7|2026-05-28|
|Financial Services Document Management|1.3.1|2022-02-03|
|Cloud Spend Dashboard|1.0.3|2022-06-02|
|Engagement dashboard for AI Control Tower|3.0.11|2025-12-12|
|Service Organization|2.10.1|2026-09-10|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Access Management Automation|2.1.0|2023-12-07|
|Customer Service with Request Management|2.1.0|2026-04-09|
|GitHub Spoke|3.5.1|2026-01-20|
|Digital Experience Score|5.1.1|2026-08-07|
|@servicenow/sn-cb-property-pane|27.2.29|2025-05-01|
|@devsnc/sn-uibtk-create-page|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-builder-in-builder|29.6.6|2026-09-10|
|GRC Privacy Case Management Integration with RadarFirst|21.1.0|2025-12-11|
|Microsoft Graph Security API Alert Ingestion Integration For Security Operations|10.5.5|2026-07-09|
|Workplace Central|1.16.5|2026-07-09|
|Configure, Price and Quote for Telecommunications, Media and Technology - Advanced|1.0.1|2026-04-09|
|Usage Insights Commons Connected|6.4.2|2026-09-10|
|Google Cloud Datastore Spoke|1.0.3|2023-09-07|
|Vulnerability Response Patch Orchestration with Microsoft SCCM|2.3.1|2025-05-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Amazon VPC Spoke|1.0.3|2023-09-07|
|Attribute Pack|5.0.0|2025-07-31|
|sn-rack|4.0.0|2025-07-31|
|Service Graph Connector Integration for Claroty CTD|2.1.8|2025-05-01|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|Customer Service Case Types|4.5.3|2026-09-10|
|Service Graph Connector for Wiz|1.4.0|2025-11-06|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Financial Services Document Management|1.3.1|2022-02-03|
|Product Configurator|1.0.1|2024-11-07|
|Watershed integration for ESG|16.0.1|2023-02-02|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Security Operations Hybrid Analysis Integration|10.7.0|2026-02-05|
|Workspace Inspector|20.1.1|2025-05-01|
|Talent feedback|1.4.1|2026-08-07|
|Advanced Work Assignment for Legal Service Delivery|1.1.1|2025-06-05|
|AWS IAM Spoke|1.1.0|2023-07-06|
|HR Service Delivery integration with Oracle HCM|1.0.10|2024-11-07|
|Word Document Templates|1.9.7|2026-01-20|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Microsoft Azure Virtual Network Spoke|2.0.0|2024-11-07|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Scrum Common|1.4.5|2025-01-30|
|Document Service Framework for OneDrive|3.0.0|2025-07-31|
|Oracle Object Storage Management Spoke|1.0.3|2022-09-21|
|CPRO Dashboard|2.0.5|2025-12-11|
|Physical Assets|2.3.0|2026-03-12|
|Hardware Asset Management for TNI|13.0.0|2025-11-06|
|Scan Engine|7.0.3|2026-10-08|
|Impact Content|12.0.3|2026-10-08|
|Workplace Reservations for Microsoft Outlook Add-in|1.12.2|2025-07-31|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|User Sense|1.1.13|2025-12-11|
|@devsnc/sn-feedback|2.0.0|2025-12-11|
|Oracle Autonomous DB Spoke|1.0.6|2022-12-01|
|Rally Spoke|1.0.3|2023-05-04|
|Order Management Portal|2.1.0|2025-07-31|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Asana Spoke|1.0.3|2024-08-01|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|Vulnerability Response Integration with Atlassian Jira|1.0.4|2024-05-09|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Site Reliability Operations|14.2.3|2024-05-09|
|Service Graph Connector Dependencies|1.0.0|2021-01-21|
|Metric Intelligence|2.7.11|2025-12-11|
|Appointment calendar component|28.1.1|2025-12-11|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Collaboration UI Component for Major Security Incident Management Workspace|1.2.1|2024-11-07|
|Amazon Bedrock Spoke|1.6.0|2026-10-08|
|Event Inquiry|1.4.0|2025-07-31|
|HR Multi Instance Integration for Provider|2.0.0|2025-07-31|
|sn-app-par-components-insights-panel|8.4.12|2026-11-05|
|Order Management Portal|2.1.0|2025-07-31|
|Setup Hub|4.1.1|2026-11-05|
|DCNAM - Advanced|2.3.0|2026-09-10|
|Process Mining for external data|29.5.10|2026-10-08|
|AIOps AI Specialist|3.0.0|2026-11-05|
|Performance Appraisal App Template|28.2.1|2025-12-11|
|sn-circuit-map|5.0.0|2025-07-31|
|Cloud Discovery Workspace|1.7.1|2025-05-01|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Digital Signature API|26.0.0|2024-08-01|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Log Export Service|3.2.0|2025-05-01|
|Order Management Portal|2.1.0|2025-07-31|
|Invoice Self-Service|1.5.0|2026-09-10|
|Common UIB Wrapper Components|1.5.1|2025-12-11|
|Financial Services Document Management|1.3.1|2022-02-03|
|HR Success Dashboard indicators|1.0.15|2025-05-01|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Jenkins Spoke|2.3.0|2025-09-10|
|Jenkins v2 Spoke|1.2.0|2023-02-02|
|Secureworks Ticket Ingestion Integration for Security Operations|11.1.2|2026-02-05|
|KnowBe4 Integration for SecOps|2.3.3|2024-12-05|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Amazon RDS Spoke|1.0.5|2025-06-05|
|Live CI View|19.1.2|2023-05-04|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|CRO Dashboard|2.0.10|2025-12-11|
|Financial Services Document Management|1.3.1|2022-02-03|
|Service Graph Connector for ExtraHop|2.0.3|2020-09-16|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Commercial Lines Servicing|2.5.0|2026-03-12|
|@devsnc/sn-vtb|26.0.0|2025-12-11|
|sn-app-par-components-export-email-composer|8.4.12|2026-11-05|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|sn-app-par-components-chart-drilldown-configuration|8.4.12|2026-11-05|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Expense Pre-Approval Template|28.2.1|2025-12-11|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Team Contacts App Template|28.2.1|2025-12-11|
|Service Operations Workspace Service Map Monitoring|26.5.0|2025-07-31|
|Emergency Alert App Template|28.2.1|2025-12-11|
|Document display component|27.0.0|2025-05-01|
|Change Password Custom Component|1.3.0|2025-12-11|
|Card data security|1.0.1|2025-07-31|
|Confluence Cloud Spoke|1.2.6|2026-01-20|
|Google Cloud DNS Spoke|1.0.2|2022-09-01|
|CrowdStrike Falcon Sandbox Integration for Security Operations|11.0.10|2024-09-10|
|Financial Services Complaint Management|2.6.0|2026-03-12|
|Flow Templates for Notifications|1.2.4|2024-06-06|
|CCO Dashboard|2.0.8|2025-12-11|
|Card data security|1.0.1|2025-07-31|
|sn-app-analytics-workflow-source|8.0.3|2026-11-05|
|HR Service Delivery for Healthcare|1.0.4|2025-05-01|
|Invoice Self-Service|1.5.0|2026-09-10|
|@devsnc/sn-uibtk-extension-point-pane|29.6.6|2026-09-10|
|Employee Center Pro Kiosk|2.3.4|2025-12-11|
|Manufacturing Sales Promotion Claim Management|2.3.1|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Smart Assessment Core|23.0.2|2026-09-10|
|Event Inquiry|1.4.0|2025-07-31|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Creator Studio Configurations|28.2.1|2025-12-11|
|AI Agents for Health and Safety|1.4.3|2026-10-08|
|Cyber Physical Systems Operations Prime|1.0.5|2026-09-10|
|@devsnc/sn-uibtk-diff-renderer|29.6.6|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|KPI Composer|4.3.1|2025-12-11|
|Customer Life Cycle Management Workflows|5.1.1|2025-12-11|
|Workplace Service Delivery for Mobile|1.16.2|2025-12-11|
|AI Help Framework|2.0.7|2026-11-05|
|Portfolio Planning Core|5.14.0|2026-11-05|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Tasks for mobile|27.1.0|2024-11-07|
|Compatibility Management|6.7.0|2026-09-10|
|Performance Analytics Content Pack for Essential SAFe|1.4.2|2023-09-20|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Analytics Pack for Contract Management Pro|1.2.0|2025-05-01|
|Service Graph Connector for Trellix|1.0.0|2025-06-05|
|Smartsheet Spoke|2.6.1|2026-01-20|
|Event Inquiry|1.4.0|2025-07-31|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Digital Signature API|26.0.0|2024-08-01|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Financial Services Document Management|1.3.1|2022-02-03|
|Udemy Spoke|1.0.2|2022-12-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Notify Zoom Connector|1.9.0|2025-07-31|
|FSO - Foundation|1.0.0|2026-04-09|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Card data security|1.0.1|2025-07-31|
|Card data security|1.0.1|2025-07-31|
|Commercial Lines Servicing|2.5.0|2026-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|Cybersecurity Executive Dashboard|2.4.3|2025-05-01|
|ServiceNow Remote Instance Spoke|2.2.9|2025-11-06|
|Google Drive Spoke|2.3.0|2025-09-10|
|Security Incident Response integration with Microsoft Defender for Endpoint|1.2.1|2026-02-05|
|FSO - Advanced|1.0.0|2026-04-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Chat Recommendation|1.10.0|2026-10-08|
|Microsoft Azure AI Speech Spoke|1.0.1|2025-06-05|
|Secureworks CTP Spoke|1.0.3|2022-09-21|
|Infoblox Spoke|2.0.4|2024-03-20|
|External Content Connectors Aha Roadmaps|7.0.7|2026-05-28|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Process Mining Content Pack for SPM|1.0.2|2026-03-12|
|Individual Life Underwriting|2.5.0|2026-03-12|
|Dispute Rules Content Pack for Mastercard|3.0.0|2025-12-11|
|Financial Services Complaint Management|2.6.0|2026-03-12|
|Order Management Portal|2.1.0|2025-07-31|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|AI Agents for Core Business Suite|3.3.2|2026-08-07|
|Industrial Core|4.1.6|2026-09-10|
|Navex EthicsPoint Spoke|1.0.3|2025-12-11|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|WHOIS Integration for Security Operations|10.4.0|2024-08-01|
|Amazon EBS Spoke|1.0.2|2023-09-20|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Impact Common|12.0.3|2026-10-08|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Checklist component|26.0.0|2025-12-11|
|HR Service Delivery NLU Model for Virtual Agent Conversations|22.2.0|2023-11-02|
|Financial Services Document Management|1.3.1|2022-02-03|
|Flow Templates for Document Management|1.1.10|2023-04-06|
|Care Team Portal|2.2.0|2026-03-12|
|Threat Intelligence Security Center integration with Microsoft Defender for Endpoint|1.0.4|2025-06-05|
|HR Multi Instance Integration Base|2.0.0|2025-07-31|
|Incident Management for Field Service|1.1.1|2025-01-02|
|Health dashboard for AI Control Tower|3.0.11|2025-12-12|
|Microsoft Exchange Online Spoke|3.12.0|2025-11-06|
|Foundation Data Sync for Providers|2.2.25|2026-08-07|
|Financial Services Operations Integration with Mastercard|2.0.0|2025-12-11|
|Event Inquiry|1.4.0|2025-07-31|
|Financial Services Business Deposit Operations|3.6.0|2026-03-12|
|Financial Services Operations Integration with Mastercard|2.0.0|2025-12-11|
|Financial Services Payment Operations|2.6.0|2026-03-12|
|Fortify Application Vulnerability Integration|2.7.1|2025-09-10|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|AI Agent Advisor|1.5.1|2026-11-05|
|observ-ai-agents-app|6.4.2|2026-11-05|
|AI Discovery|2.11.2|2026-11-05|
|Service Graph Connector for NOKIA NSP|1.2.1|2025-12-11|
|Microsoft Integrations - Core|5.8.1|2025-12-11|
|Setup Hub Config|6.1.1|2026-11-05|
|app-ai-metric-ui|2.3.1|2026-11-05|
|Service Catalog AI Core|1.1.3|2026-10-08|
|@servicenow/sn-enhanced-content-editor|32.7.5|2026-10-08|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|Financial Services Document Management|1.3.1|2022-02-03|
|WSD - Foundation|1.0.2|2026-06-16|
|Manage Skills Configurable Page|1.1.12|2025-01-30|
|Security Operations Spoke|10.6.7|2025-06-05|
|AWS Certificate Manager Spoke|1.0.1|2022-09-21|
|CPQ - Advanced|1.0.1|2026-04-09|
|Threat Intelligence Security Center integration with CrowdStrike Intelligence|3.0.4|2025-03-12|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Digital signature component|27.1.0|2025-07-31|
|External Content Connectors Miro|7.0.7|2026-05-28|
|sn-app-par-components-divider|8.4.12|2026-11-05|
|Product Catalog Advanced|10.5.0|2026-09-10|
|Manufacturing Commercial Operations Prime|4.0.0|2026-10-08|
|ServiceNow Otto for Knowledge Management|32.8.5|2026-11-05|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Dispute Rules Content Pack for Mastercard|3.0.0|2025-12-11|
|sn-rack|4.0.0|2025-07-31|
|service-observability-app|1.10.12|2025-12-11|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Software Asset Management integration with Salesforce Marketing Cloud|1.2.7|2025-03-12|
|Advanced Recommended actions for ITSM|8.1.0|2025-09-10|
|AWS Lambda Spoke|1.1.3|2023-09-07|
|Product Configurator|1.0.1|2024-11-07|
|Order Operations Case Management|3.1.3|2026-09-10|
|Oracle Block Storage Spoke|1.0.4|2022-12-01|
|Safe Workplace Dashboard|1.41.0|2025-07-31|
|Enterprise Service Management Integrations Framework|3.8.2|2025-07-31|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Guided Decisions Experience|39.0.2|2025-12-11|
|sn-cwm-agile|2.2.1|2026-09-10|
|Intelligent Servicing for Fraud|2.6.0|2026-03-12|
|Individual Life Claims|1.4.0|2026-03-12|
|Employee Health Screening|1.28.0|2025-07-31|
|SOM - Prime|1.0.1|2026-04-09|
|Financial Services Document Management|1.3.1|2022-02-03|
|SumTotal Spoke|1.1.0|2023-03-02|
|Chat Zoom Connector|1.0.6|2023-01-12|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Approvals Hub integration with Workday|2.0.1|2025-07-31|
|SurveyMonkey Spoke|2.0.6|2024-08-01|
|External Content Connectors Smartsheet|7.0.7|2026-05-28|
|External Content Connectors Confluence Cloud|7.0.7|2026-05-28|
|Dispute Rules Content Pack for Visa|5.5.0|2025-12-11|
|AI Trace Collector|3.2.2|2026-11-05|
|AI Agents for Enterprise|1.1.1|2026-11-05|
|Service Builder Components|2.2.0|2025-12-11|
|ServiceNow Document Designer with Word|23.0.3|2026-09-10|
|Kanban board component|26.0.1|2026-02-05|
|Order Management for Business Locations|2.0.0|2026-03-12|
|Cloud Cost Management Infra Stack|11.0.0|2026-09-10|
|HRSD Process Mining Content Pack|6.0.3|2026-03-12|
|Oracle Cloud IAM Spoke|1.1.3|2022-09-21|
|Microsoft Azure DevOps Pipelines Spoke|1.0.0|2023-08-03|
|CrowdStrike Spoke|1.1.0|2025-01-30|
|Cloud Flow Wizards|1.2.1|2022-08-24|
|Digital Product Release Policy Content Pack|2.2.0|2025-07-31|
|Document Flow Wizards|2.0.2|2022-09-21|
|Service Graph Connector for Microsoft Defender Endpoint|1.2.0|2025-05-01|
|Health and Safety - Foundation|1.0.9|2026-10-08|
|Virtual Agent for PPM|1.0.1|2023-05-04|
|FSO - Prime|1.0.0|2026-04-09|
|Related party|1.0.6|2023-02-02|
|Financial Services Document Management|1.3.1|2022-02-03|
|Google Gemini Spoke|1.6.3|2026-11-05|
|Service Graph Connector Licensing|1.0.0|2022-05-05|
|Remediation Playbooks|1.1.0|2022-11-03|
|Portal Next Experience Theme|24.3.2|2026-06-16|
|Slack Chat Connector for Security Incident Management|1.0.1|2025-05-01|
|Major Issue Management|4.2.1|2026-09-10|
|AWS OpsWorks Spoke|1.0.2|2023-09-20|
|Financial Services Document Management|1.3.1|2022-02-03|
|Service Graph Connector for NOKIA NSP|1.2.1|2025-12-11|
|ServiceNow Otto AI Agents|9.1.7|2026-10-22|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Looker Spoke|1.0.2|2025-01-30|
|CFO Dashboard|2.0.1|2025-12-11|
|Workplace PPE Inventory Management|1.18.0|2025-07-31|
|Coupa Spoke|4.14.0|2025-10-16|
|SharePoint Online Search Connector|6.1.2|2024-11-07|
|Personal Lines Servicing|2.5.0|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Commercial Lines Underwriting|2.5.0|2026-03-12|
|Recommended Actions for Customer Service|30.0.1|2025-07-31|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Financial Services Document Management|1.3.1|2022-02-03|
|Conversational Appointment Booking Components|2.0.5|2023-09-07|
|Cloudify Spoke|2.1.1|2023-04-06|
|Admin Workspace for Service Providers \(SPs\)|1.1.4|2025-07-31|
|Security Operations Palo Alto Networks - AutoFocus|10.4.0|2025-01-30|
|Agent Forecast|5.7.0|2025-12-11|
|Workforce Optimization for CSM Configurable Workspace|4.5.0|2025-12-11|
|Flow Template Builder|1.0.9|2023-05-04|
|Financial Services Document Management|1.3.1|2022-02-03|
|Legal Practice Apps Core|1.0.2|2023-02-02|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Field Service NLU Model for Virtual Agent Conversations|1.3.0|2025-07-31|
|Agent Client Collector Spoke|1.1.5|2024-01-04|
|Case lines and workflows|4.6.1|2026-09-10|
|ITSM Admin Experience|3.4.0|2026-10-08|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Portfolio Planning integrations for Shared Infrastructure|3.12.3|2026-10-08|
|Business Continuity Management Prime|1.0.3|2026-10-08|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|DevOps Integration with Argo CD|7.0.0|2026-06-16|
|Digital Portfolio Management|7.4.1|2026-01-20|
|Recruiter Workspace|8.0.1|2026-07-09|
|Socure Spoke|1.2.2|2026-03-12|
|IT Service Management AI voice agent collection|1.4.0|2026-06-16|
|Advanced Appointment Booking|30.0.1|2026-03-12|
|Notifications Email Agents|3.0.2|2026-09-10|
|Workplace Maintenance Management|1.11.5|2026-07-09|
|CrowdStrike Falcon Host for Security Operations|10.4.5|2024-11-07|
|Channel Management|7.0.0|2025-12-11|
|Shift Planning for Configurable Workspace|3.7.0|2025-12-11|
|Shopping Hub Mobile|7.6.24|2025-07-31|
|Product Configurator|1.0.1|2024-11-07|
|Configuration Data Management|5.0.2|2024-03-20|
|Service Graph Connector for Microsoft Defender for IoT \(Azure\)|2.0.2|2024-11-07|
|Aria Systems Spoke|2.1.2|2023-04-06|
|CSM Data Classification|1.0.0|2025-07-31|
|Learning|5.7.0|2026-06-16|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Security Operations 'Have I been pwned?' Integration|10.5.1|2025-03-12|
|Security Operations Metadefender Integration|10.5.0|2024-08-01|
|Google Identity And Access Spoke|1.1.1|2022-09-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|GitLab Spoke|2.4.0|2025-11-06|
|Salesforce Spoke|2.3.4|2025-11-06|
|CMDB Application for APIs and CLI|1.0.1|2021-07-22|
|DevOps Flow Wizards|1.1.1|2022-09-21|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|policy-as-code-engine-ui|3.3.0|2026-06-16|
|Service Graph Connector for Observability - Dynatrace|1.13.1|2025-09-10|
|CDO Dashboard|2.0.5|2025-12-11|
|Workday Learning Spoke|1.1.4|2024-04-04|
|UCF Spoke|1.1.0|2023-05-04|
|Vulnerability Response Common Workspace|1.9.0|2026-01-20|
|Conversational SMS Integration with AWS End User Messaging|1.0.2|2025-01-30|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Breakdown Data Grid UI Component|1.4.0|2023-05-04|
|Performance Analytics Content Pack for Agile 2.0|1.4.6|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Security Operations Shodan Integration|10.4.1|2024-08-01|
|Threat Intelligence Security Center Integration with Palo Alto Networks NGFW|2.0.1|2025-03-12|
|Event Inquiry|1.4.0|2025-07-31|
|Predictive Intelligence Store App|1.0.3|2025-12-11|
|Financial Services Know Your Customer|2.5.0|2026-03-12|
|Dispute Rules Content Pack for Visa|5.5.0|2025-12-11|
|Content Experiences|33.1.0|2026-07-09|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Contracts Core components|1.4.1|2025-07-31|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Field Service Management AI agent collection|4.2.1|2026-11-05|
|Content Understanding|7.3.1|2026-11-05|
|ITOM AI Agents For Service Mapping|1.4.3|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Advanced|1.0.10|2026-10-08|
|Core Business Suite Advanced for Source to Pay|3.3.2|2026-08-07|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Investigation Framework|9.4.2|2026-09-10|
|GRC: Regulatory Change Management integration with RSS Feeds|21.1.0|2025-12-11|
|Agent Client Collector Log Analytics|3.9.1|2025-12-11|
|SPW Jira Integrations|1.0.0|2025-12-11|
|Cloud Configuration Governance|1.6.0|2025-12-11|
|Document Intelligence for Contract Management Content Pack|1.5.0|2026-07-09|
|Field Service Contractor for mobile|4.8.3|2026-03-12|
|Password Reset integration with Google Directory|1.0.3|2023-06-01|
|Record lookup connected component|28.0.1|2025-12-11|
|File Explorer Component for Security Operations|1.2.13|2025-08-22|
|Advanced AI Search Management Tools|8.0.1|2025-12-11|
|Source-to-Pay Operations with Contract Management Pro|2.0.1|2025-05-01|
|Emergency Self Report|1.21.0|2025-07-31|
|Sales Cart|2.1.0|2025-12-11|
|SPO - Prime|2.0.2|2026-11-05|
|Universal MCP Client|1.1.3|2026-10-08|
|AI Insight Engine|4.2.1|2026-11-05|
|List AI Experience|3.1.6|2026-10-08|
|Meeting CAB|9.4.2|2026-09-10|
|Legal Simple Compliance|1.1.0|2025-12-11|
|Financial Services Document Management|1.3.1|2022-02-03|
|Spoke Generator|4.2.4|2026-03-12|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Mobile Time Sheets|2.3.0|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|API Service Graph Connector for Azure API Management|2.2.0|2025-07-31|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Service Graph Connector for SolarWinds|2.6.0|2025-07-31|
|Investment Funding|1.1.3|2026-09-10|
|DocuSign Activities for PAD|1.1.3|2023-01-12|
|Safe Workplace suite|1.34.2|2025-07-31|
|Confluent Kafka REST Proxy Spoke|1.0.0|2021-03-11|
|Health and Safety Testing|1.27.0|2025-07-31|
|Docker Spoke|2.3.4|2025-07-10|
|sn-guided-action-playbook-card|33.0.1|2025-12-11|
|Microsoft OneDrive Spoke|2.8.1|2025-11-06|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Asset Audit Response|2.0.6|2026-09-10|
|Dispute Rules Content Pack for Mastercard|3.0.0|2025-12-11|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Financial Services Operations Integration with Visa|3.4.0|2025-12-11|
|Flow Templates for Access Management|1.0.4|2023-04-06|
|Safe Workplace for mobile|2.10.3|2025-07-31|
|Emergency Exposure Management|1.27.0|2025-07-31|
|Recommended Actions - Advanced|12.0.1|2025-12-11|
|Microsoft Azure RBAC Spoke|1.0.2|2025-09-10|
|Vendor Manager Workspace|3.5.0|2024-11-07|
|BMC Remedy Spoke|1.4.1|2024-10-03|
|Microsoft Azure Traffic Manager Spoke|2.0.0|2024-11-07|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Payment Card|1.5.1|2026-08-07|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|UX Commons|27.0.2|2025-07-31|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|GRC: Business User - Lite|18.0.0|2024-02-01|
|Financial Services Operations Integration with Visa|3.4.0|2025-12-11|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Agent Client Collector Monitoring|3.16.1|2026-01-20|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Export to PowerPoint for Application Portfolio Management|1.0.1|2024-02-01|
|DevOps Config Policy Content Pack|1.6.0|2023-11-02|
|Group Life Underwriting|2.5.0|2026-03-12|
|ITSM Virtual Agent Conversations|9.3.6|2026-10-08|
|App Engine - Prime|30.2.4|2026-10-08|
|Proactive Engagement|5.2.0|2026-09-10|
|Core Business Suite Foundation for Source to Pay|3.3.2|2026-08-07|
|@servicenow/sn-cb-experiences|27.2.29|2025-05-01|
|Operational Technology Manager|4.1.6|2026-09-10|
|Process Mining for external data|29.5.10|2026-10-08|
|Cloud Services Catalog|1.5.1|2025-12-11|
|DevOps Change Velocity|7.0.0|2026-06-16|
|Performance Analytics Content Pack for Legal Service Delivery|2.7.0|2025-12-11|
|AI Admin Hub|11.1.3|2026-11-05|
|Universal Request for Source-to-Pay Operations|1.2.2|2026-06-16|
|Event Inquiry|1.4.0|2025-07-31|
|CPQ Integration|3.3.0|2026-07-09|
|Employee Profile|14.3.3|2026-11-05|
|MID Server Infrastructure|2.0.1|2026-07-09|
|Safe Workplace suite Professional|1.25.2|2025-07-31|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Insurance claims|1.2.2|2026-03-12|
|Business Object Core|2.1.0|2025-12-11|
|monday.com Spoke|1.1.5|2025-06-05|
|Common Guidances|16.0.2|2026-09-10|
|Jack Henry jXchange Spoke|2.1.0|2025-07-31|
|sn-nlq-query-input|30.1.2|2026-11-05|
|Conversation Evaluator|3.2.2|2026-10-08|
|Adobe Experience Platform Spoke|2.2.0|2025-01-02|
|Cryptographic Asset Compliance|1.1.1|2026-10-08|
|Integrated Risk Management Standard|23.0.2|2026-09-10|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Parallel Review and Feedback|21.1.0|2025-12-11|
|Service Graph Connector for Observability - New Relic|1.4.0|2025-12-11|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Product Support for Technology|4.3.6|2026-07-09|
|sn-apm-diagram-builder|3.7.0|2026-06-16|
|Calendar component|27.0.1|2026-06-16|
|Order Management Portal|2.1.0|2025-07-31|
|Customer Request for Quote|1.0.0|2025-12-11|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|sn-guided-action-experience|39.0.1|2025-12-11|
|Operational Sustainability Management Advanced|23.0.1|2026-09-10|
|Agile Development v2|1.1.0|2023-02-02|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Recommended Actions - Advanced|12.0.1|2025-12-11|
|Cloud Access Interface|1.1.3|2026-06-23|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Verifi Spoke|1.0.0|2024-08-01|
|Document Processor|1.8.6|2026-07-09|
|Google Cloud Translator Service Spoke|3.2.6|2025-05-01|
|External Content Connectors SAP Document Management System|7.0.7|2026-05-28|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|Form data collector|2.3.1|2026-08-07|
|Record Page for Service Operations Workspace|9.4.2|2026-09-10|
|Legal Content Review|1.3.0|2025-12-11|
|GRC: Workbench|21.1.0|2025-12-11|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Usage Insights in Data Visualizations|6.4.2|2026-09-10|
|AWS Elastic Load Balancing Spoke|1.0.1|2022-09-01|
|PagerDuty Spoke|1.5.1|2026-01-20|
|Financial Services Payment Operations|2.6.0|2026-03-12|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Workday HR Spoke|2.7.0|2025-12-11|
|Workday Financials Spoke|2.1.0|2025-07-31|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|AI Agents for ACC|1.0.3|2026-04-09|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Workspace Builder for App Engine|28.2.0|2025-12-11|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|HR taxonomy|1.2.1|2022-12-01|
|ServiceNow Voice for CSM|3.10.0|2026-02-05|
|Financial Services Business Deposit Operations|3.6.0|2026-03-12|
|Financial Services Credit Operations|3.7.0|2026-03-12|
|Jira Service Management Spoke|1.2.0|2025-10-16|
|Individual Life Servicing|2.5.0|2026-03-12|
|Financial Services Personal Loan Operations|3.6.0|2026-03-12|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Financial Services Business Loan Operations|3.6.0|2026-03-12|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Event Inquiry|1.4.0|2025-07-31|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Flow Templates for IntegrationHub Enterprise|1.0.2|2023-04-06|
|Goal Framework|4.17.0|2026-11-05|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Salesforce Marketing Cloud Spoke|1.5.1|2025-03-12|
|AI Search Admin Console|9.2.4|2026-09-04|
|Knowledge API|29.0.1|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Financial Services Document Management|1.3.1|2022-02-03|
|Google Cloud Functions Spoke|1.0.3|2025-06-05|
|HR Flow Wizards|1.1.0|2022-05-05|
|Workplace Indoor Map Component|1.1.1|2024-08-01|
|External Content Connectors Microsoft OneDrive|7.0.7|2026-05-28|
|Security Incident Response integration with AWS SecurityHub|1.1.0|2025-12-11|
|Insurance Special Investigations|2.5.0|2026-03-12|
|Commercial Lines Underwriting|2.5.0|2026-03-12|
|DCNAM - Advanced|2.3.0|2026-09-10|
|sn-app-par-components-dynamic-renderer|8.4.12|2026-11-05|
|ServiceNow Arc|1.1.2|2026-11-05|
|ServiceNow Otto for Order Management|2.4.1|2026-10-08|
|ServiceNow Otto for App Engine|30.2.1|2026-10-08|
|Common AI Framework|2.1.1|2026-10-08|
|Core Business Suite For Source To Pay|3.3.2|2026-08-07|
|@servicenow/sn-cb-presets|27.2.29|2025-05-01|
|@servicenow/sn-cb-api|27.2.29|2025-05-01|
|Amazon EC2 Spoke|1.4.0|2025-09-10|
|Event Inquiry|1.4.0|2025-07-31|
|Microsoft Intune Spoke|1.2.0|2025-11-06|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Financial Services Treasury Operations|3.6.0|2026-03-12|
|Financial Services Operations Integration with Mastercard|2.0.0|2025-12-11|
|IntegrationHub Enterprise Flow Wizards|1.0.0|2021-08-19|
|AWS Translate Spoke|1.0.0|2022-11-03|
|Customer Service with Service Portfolio Management \(SPM\)|2.0.1|2025-01-30|
|Creator Studio|28.2.1|2025-12-11|
|Theme Builder AI|1.1.0|2026-05-05|
|Vulnerability Response Integration with CISA|1.5.1|2025-07-31|
|Sales Cart|2.1.0|2025-12-11|
|GRC: Virtual Agent|19.1.0|2024-11-07|
|Financial Services Client Lifecycle|3.6.0|2026-03-12|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Core Business Suite Advanced|3.3.2|2026-08-07|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|Health and Safety Case Management|6.4.1|2026-09-10|
|AI features for Deal Registration|1.0.3|2026-10-08|
|ServiceNow Otto for Platform Foundation|3.2.0|2026-11-05|
|Third-party Risk Management Advanced|23.1.0|2026-10-08|
|CMDB Workspace|9.7.0|2026-10-08|
|Pluralsight Spoke|1.3.0|2026-08-07|
|@devsnc/sn-uibtk-draggable-dialog|29.6.6|2026-09-10|
|@servicenow/sn-controller-builder|29.5.10|2026-09-10|
|ServiceNow Otto context menu|3.11.3|2026-11-05|
|Security Operations Reverse WHOIS Integration|10.5.0|2025-12-11|
|Oracle HCM Cloud Spoke|4.3.0|2025-12-11|
|CMDB and CSDM Data Foundations Dashboards|4.2.0|2025-12-11|
|GRC: Advanced Dashboards|21.1.1|2025-12-11|
|Quick links component for Service Operations Workspace|9.4.2|2026-09-10|
|Core Business Suite Advanced for Legal|3.3.2|2026-08-07|
|Asset Management for mobile|27.0.2|2025-07-31|
|Microsoft Exchange Server Spoke|2.5.1|2025-11-06|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Individual Life Underwriting|2.5.0|2026-03-12|
|YouTube Spoke|1.0.5|2025-07-10|
|Opportunity Marketplace|2.7.0|2026-06-16|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Microsoft Azure Resource Management Spoke|2.0.0|2024-11-07|
|Application Insights|2.0.3|2021-11-18|
|UiPath Spoke|2.5.1|2025-11-06|
|Order Management Portal|2.1.0|2025-07-31|
|Context Menu Component for Configuration Data Management UI|1.2.1|2023-05-04|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Threat Intelligence Security Center integration with WHOIS|5.0.4|2025-03-12|
|Intelligent Approvals|3.2.2|2026-11-05|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Export entities|3.6.0|2026-10-08|
|Sales and Order Management for Telecommunications - Prime|3.0.2|2026-10-08|
|ServiceNow Otto for Service Exchange|1.1.13|2026-11-05|
|Impact Content|12.0.3|2026-10-08|
|Data Privacy|9.1.1|2026-10-08|
|Build Agent Premium|1.7.0|2026-10-08|
|Business domain|23.0.2|2026-09-10|
|Value dashboard for AI Control Tower|8.0.1|2026-11-05|
|Manufacturing Repair Claim Management|1.3.3|2025-12-11|
|Employee Travel Safety|1.22.0|2025-12-11|
|GRC: Predictive Intelligence|21.1.0|2025-12-11|
|Service Operations Workspace Admin Center|9.4.2|2026-09-10|
|Contact Center Integration Core|1.4.4|2025-12-11|
|Dispute Rules Content Pack for Visa|5.5.0|2025-12-11|
|ServiceNow Otto for Code|28.5.32|2026-09-10|
|Metadata Search|1.2.1|2026-09-10|
|Contract Management for Sales and Order Management|1.1.0|2025-12-11|
|Sales Quota Data Model|1.1.0|2025-12-11|
|Group Life Servicing|2.5.0|2026-03-12|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Financial Services Operations Integration with Mastercard|2.0.0|2025-12-11|
|Financial Services Business Lifecycle|3.6.0|2026-03-12|
|Microsoft SharePoint Online Spoke|2.10.0|2025-09-10|
|Universal Request integration with Microsoft Teams|1.0.2|2022-12-01|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|Amazon DynamoDB Spoke|1.0.1|2022-09-01|
|Customer Data Models for B2B2C|2.1.0|2025-07-31|
|Work Progress Status for SAFe|1.0.4|2025-06-05|
|Procurement File Transfer Framework|2.2.2|2023-05-04|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|ServiceNow EmployeeWorks Web App Base|2.5.3|2026-11-05|
|sn-app-par-components-saved-data-visualization|8.4.12|2026-11-05|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|AI Policy Framework|2.0.12|2026-11-05|
|IT Service Management AI agent collection|12.1.0|2026-11-05|
|Order Management Portal|2.1.0|2025-07-31|
|Impact|12.0.7|2026-10-08|
|Insurance Claims Core|3.6.2|2026-08-07|
|CSM MCP Server|1.4.6|2026-10-08|
|SOM for Manufacturing Advanced|4.0.0|2026-10-08|
|DEX Desktop Assistant|5.1.1|2026-08-07|
|FSO - Prime|1.0.0|2026-04-09|
|@devsnc/library-uibtk-undo-redo|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-viewport-config-panel|29.6.6|2026-09-10|
|Integrated Risk Management Advanced|23.1.1|2026-10-08|
|Sales Development AI Agents|1.0.12|2026-09-10|
|Manufacturing Recall Claim Management|1.3.3|2025-12-11|
|Mobile Builder AI|27.6.0|2026-07-09|
|Tag Based Alert Clustering Engine|18.24.0|2026-06-16|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Enterprise Architecture - Prime|1.0.1|2026-06-16|
|Enterprise Architecture Workspace|10.1.3|2026-10-08|
|Financial Services Personal Deposit Operations|3.6.0|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Financial Services Client Lifecycle|3.6.0|2026-03-12|
|Group Life Underwriting|2.5.0|2026-03-12|
|Personal Lines Underwriting|2.5.0|2026-03-12|
|Agent Client Collector for Security Incident Response|20.2.0|2023-05-04|
|Employee Readiness Surveys|1.5.3|2025-07-31|
|AI Agents for Universal Request|1.1.3|2026-09-10|
|GovNotify Spoke|1.2.0|2025-09-10|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|GRC: Privacy Lite User|19.0.0|2024-08-01|
|First Advantage Spoke|1.8.0|2025-11-06|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|sn-app-par-components-share-info|8.4.12|2026-11-05|
|sn-dashboards-view|29.0.3|2026-11-05|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Impact Health Content|7.0.3|2026-10-08|
|Industrial Process Manager|4.2.5|2026-09-10|
|Email Interaction for CSM|1.5.0|2025-12-11|
|Schedule Optimization|29.0.22|2026-08-07|
|Gantt UI Builder Component|26.1.4|2026-09-10|
|Technology Core|3.8.4|2026-06-16|
|Manufacturing Sales Promotion Claim Management|2.3.1|2025-12-11|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|HR License meter|1.1.6|2026-06-16|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Dispute Rules Content Pack for Visa|5.5.0|2025-12-11|
|ITSM Autonomous Workforce|1.3.1|2026-11-05|
|Emergency Outreach|1.34.0|2025-07-31|
|Decision Builder|29.1.4|2026-04-09|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Hardware Asset Management for Zero Touch Mobility|12.0.0|2025-01-30|
|Customer Request for Quote|1.0.0|2025-12-11|
|Health and Safety - Advanced|1.0.9|2026-10-08|
|Core Business Suite Advanced for Workplace Services|3.3.5|2026-11-05|
|Sales and Order Management for Telecommunications - Advanced|3.0.4|2026-10-08|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|GRC: Business Continuity Planning|12.1.2|2026-10-08|
|Core Business Suite Prime for Source to Pay|3.3.2|2026-08-07|
|Workplace Reservation Management|3.6.1|2026-08-07|
|@devsnc/sn-ui-interaction-modals|29.4.8|2026-09-10|
|AI Skill Kit|10.2.1|2026-11-05|
|Atlassian Jira Integration for Agile Development|2.3.2|2025-12-23|
|GRC: Technology Controls Monitoring Accelerator|21.1.0|2025-12-11|
|Legal Conflict of Interest|4.7.0|2025-12-11|
|Customer Service Problem Management|5.0.2|2025-12-11|
|DevOps Vulnerability Integrations|7.0.0|2026-06-16|
|ArcSight ESM Event Ingestion for Security Operations|10.5.0|2025-12-11|
|sn-csm-custom-activity-tile|4.3.1|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Manage Invoice Operations|1.3.0|2026-09-10|
|Marketplace Core|30.0.1|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|HR Service Delivery Virtual Agent Conversations|24.2.8|2025-05-01|
|Event Inquiry|1.4.0|2025-07-31|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|ServiceNow Otto for HRSD - Galileo Inside|2.3.7|2026-09-10|
|Event Inquiry|1.4.0|2025-07-31|
|Automation Anywhere Spoke|1.2.1|2025-05-01|
|Health and Safety Incident Management|13.3.3|2026-10-08|
|@servicenow/sn-cb-asset-picker|27.2.29|2025-05-01|
|@servicenow/sn-cb-events-navigator|27.2.29|2025-05-01|
|@servicenow/sn-cb-slide-modal|27.2.29|2025-05-01|
|Playbook Experience Components|29.7.3|2026-11-05|
|Regulatory Agency Library|23.0.2|2026-09-10|
|PA AI Tools|1.0.4|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Field Service Quality Management|29.1.1|2026-03-12|
|Admin Experience Framework|5.3.0|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|Service Graph Connector for VMware Workspace ONE UEM|1.8.0|2025-07-31|
|Financial Services Operations Core|12.4.2|2026-08-07|
|Collaborative Work Management|11.0.1|2026-09-10|
|AWS Elastic Beanstalk Spoke|1.0.3|2024-06-06|
|Google Persistent Disk Spoke|1.0.2|2022-09-01|
|Asset Audits|1.0.0|2026-03-12|
|Human Resources Service Delivery Integration with Workday Learning|1.4.0|2025-07-31|
|Personal Lines Servicing|2.5.0|2026-03-12|
|Platform Analytics|8.4.12|2026-11-05|
|AES Application Object Templates|30.1.2|2026-10-08|
|sn-next-best-action-list|41.0.4|2026-09-10|
|Google Cloud Load Balancer Spoke|1.0.2|2023-09-07|
|Technology Advanced|1.0.14|2026-10-08|
|@devsnc/sn-uibtk-instance-config-editor|29.6.6|2026-09-10|
|Metrics and CI Actions Framework|9.4.2|2026-09-10|
|AI agents for Synthetic Monitoring|1.4.4|2026-07-09|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Manufacturing Core|2.3.3|2025-12-11|
|Threat Intelligence Support Common UI Components|1.1.4|2025-12-11|
|sn-circuit-map|5.0.0|2025-07-31|
|Vulnerability Response Integration with Palo Alto Prisma Cloud|2.8.0|2025-12-11|
|AI Risk and Compliance Content|21.1.1|2025-12-11|
|Sales Quota Application|1.1.0|2025-12-11|
|Workplace Visitor Management|1.19.20|2026-07-09|
|Agent Workspace for HR Case Management|4.6.2|2026-08-07|
|Twilio Spoke|1.2.0|2023-02-02|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Financial Services Document Management|1.3.1|2022-02-03|
|Multi-case creation framework|2.1.0|2025-07-31|
|Recommended Actions|44.0.4|2026-09-10|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Service Exchange for Providers|2.2.25|2026-08-07|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Palo Alto Networks NGFW for Security Operations|10.5.2|2025-12-11|
|Data Model Navigator|1.1.3|2026-09-10|
|sn-guided-action-experience|39.0.1|2025-12-11|
|AI Experience Framework Components|1.6.0|2026-11-05|
|ITSM - Foundation|2.4.3|2026-11-05|
|Microsoft Exchange Online for Security Operations|10.7.2|2026-01-20|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|ServiceNow Otto for Zero Copy Connector|2.0.6|2026-08-07|
|Product Capability Core|2.2.2|2026-07-09|
|Indoor Mapping|1.16.8|2026-06-16|
|Enterprise Asset Management for DCNAM|2.0.0|2026-09-10|
|Carousel component|28.0.1|2026-03-12|
|Service Graph Connector Integration for Claroty CTD|2.1.8|2025-05-01|
|TNI - Advanced|2.3.0|2026-09-10|
|Approvals Hub integration with Workday|2.0.1|2025-07-31|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|Walk-Up for CSM|2.0.1|2026-03-12|
|Content Experiences|33.1.0|2026-07-09|
|External Content Connectors SN Docs|9.0.6|2026-09-10|
|Core Business Suite Foundation for Workplace Services|3.3.3|2026-08-07|
|Microsoft Endpoint Configuration Manager for Investigation|9.4.2|2026-09-10|
|Microsoft Defender for Cloud Integration for Security Operations|2.8.0|2025-12-11|
|Hiring Connector|7.0.0|2025-12-11|
|Admin Experience for Hardware Asset Management|1.0.0|2026-09-10|
|Security Incident Response integration with FireEye HX|1.1.0|2025-12-11|
|ServiceNow Otto for Software Asset Management \(SAM\)|13.0.0|2026-11-05|
|Surveys for mobile|1.0.2|2021-09-16|
|External Content Connectors|9.0.6|2026-09-10|
|Care Team Mobile|1.2.0|2026-03-12|
|Document Service Framework for Google Drive|3.0.0|2025-07-31|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Lucidchart Diagramming Spoke|1.1.1|2024-01-04|
|External Content Connectors Cornerstone|7.0.7|2026-05-28|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Dispute Rules Content Pack for Visa|5.5.0|2025-12-11|
|Knowledge Center|32.8.4|2026-11-05|
|ServiceNow Otto for AI Control Tower|26.0.2|2026-11-05|
|sn-dashboard|8.4.12|2026-11-05|
|sn-app-par-components-create-dashboard-modal|8.4.12|2026-11-05|
|Microsoft Azure Cosmos DB Spoke|2.0.0|2024-11-07|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|Document Processor|1.8.6|2026-07-09|
|Payment Card|1.5.1|2026-08-07|
|AI Agents for HR Service Delivery|7.4.3|2026-10-08|
|Legal Service Delivery - Prime|1.0.18|2026-10-08|
|IT Service Management|3.4.0|2026-10-08|
|Cyber Physical Systems Security Prime|1.0.7|2026-09-10|
|Screen Summarization|1.2.6|2026-08-07|
|Order Management Portal|2.1.0|2025-07-31|
|Configurable Workspace for Order Management|16.1.0|2026-09-10|
|Order Qualification Management|5.2.1|2026-09-10|
|Microsoft Azure DevOps Integrations Common|1.9.0|2025-12-11|
|ServiceNow Voice for HR Service Delivery \(HRSD\)|1.0.5|2025-12-11|
|Touchpoint Meeting|3.0.7|2026-08-07|
|Entitlements Verification|6.2.1|2026-09-10|
|Core Business Suite Foundation for Legal|3.3.2|2026-08-07|
|Docusign eSignature Spoke|4.2.2|2026-02-05|
|CrowdStrike Falcon Insight Integration for Security Operations|1.4.1|2026-01-20|
|Conversational Integration with Facebook Messenger|3.0.8|2025-12-11|
|Financial Services Document Management|1.3.1|2022-02-03|
|Metric Rules|1.1.4|2024-06-06|
|Collaboration Services|3.12.2|2025-12-11|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Financial Services Complaint Management|2.6.0|2026-03-12|
|AWS CloudFormation Spoke|1.1.4|2024-03-20|
|Patch Management Data Model|1.0.4|2025-05-01|
|AES Decision Table Builder Templates|4.0.0|2023-02-02|
|DLP Incident Response integration with Microsoft|1.3.1|2026-01-20|
|ServiceNow Otto for Configuration Management Database \(CMDB\)|4.5.1|2026-10-08|
|ITSM L1 AI Specialist|1.3.1|2026-11-05|
|GRC: Performance Analytics Premium Integration|19.1.0|2024-11-07|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|sn-component-guidance-experience|42.0.2|2026-09-10|
|Critical Event Management|1.2.5|2026-07-09|
|Event Inquiry|1.4.0|2025-07-31|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Integrated Risk Management Foundation|23.1.1|2026-10-08|
|Targeted Communications|30.4.1|2026-09-10|
|Financial Services Operations Integration with Visa|3.4.0|2025-12-11|
|Product Catalog Advanced|10.5.0|2026-09-10|
|Flow Templates for CRM|1.0.3|2023-04-06|
|sn-app-par-components-config-panel|8.4.12|2026-11-05|
|ITSM - Prime|2.4.3|2026-11-05|
|Coaching With Learning|5.4.2|2026-03-12|
|AES Application Object Wizard Components|30.1.2|2026-10-08|
|Manufacturing Commercial Operations Advanced|4.0.0|2026-10-08|
|Operational Technology Setup|1.0.0|2026-09-10|
|Content Experiences|33.1.0|2026-07-09|
|Financial Services Operations AI agent collection|4.3.1|2026-08-07|
|UKG Spoke|3.5.0|2025-12-11|
|Sales Agreement Management|8.0.0|2025-12-11|
|Financial Services Operations Integration with Visa|3.4.0|2025-12-11|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|Profanity filter for agent chat|3.0.17|2026-09-10|
|Service Observability UI|1.10.12|2025-12-11|
|DLP Incident Response integration with ICAP|1.1.1|2026-01-20|
|Cloud Cost Management GCP|11.0.0|2026-09-10|
|Threat Intelligence Security Center integration with Elasticsearch|3.0.4|2025-05-01|
|Cloud Deployment Automation|1.0.3|2024-12-05|
|Performance Analytics for Sourcing and Procurement Operations|3.0.9|2024-08-01|
|RSM - Prime|1.1.1|2026-08-07|
|Customer Request for Quote|1.0.0|2025-12-11|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|ServiceNow Otto for Creator|29.7.2|2026-10-08|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|ServiceNow AI Lens|8.2.1|2026-11-05|
|Sales and Order Management for Technology Provider - Prime|1.0.9|2026-10-08|
|FSO - Advanced|1.0.0|2026-04-09|
|@devsnc/sn-uibtk-json-navigator|29.6.6|2026-09-10|
|Finance and Procurement - Prime|2.0.0|2026-09-10|
|On-Call UI Components for Configurable Workspaces|9.4.2|2026-09-10|
|AI Experience Framework Skills|1.4.4|2026-09-10|
|Microsoft Outlook Add-In for Legal Service Delivery|1.5.0|2025-12-11|
|Service Operations Workspace ITSM Common|9.4.2|2026-09-10|
|Customer Engagement Sequences|2.0.1|2025-12-11|
|Smart Assessment Collaboration|22.3.0|2026-06-16|
|Configure, Price and Quote for Telecommunications, Media and Technology - Foundation|1.0.2|2026-04-09|
|Service Operations Workspace Integrations launchpad|27.0.3|2026-03-12|
|Beans.ai Spoke|29.0.7|2026-03-12|
|Task SLA cards|26.0.0|2026-03-12|
|System Events and Jobs Dashboard|3.1.5|2026-03-12|
|Microsoft Entra ID Spoke|4.7.3|2025-12-11|
|Performance Analytics Content Pack for Public Sector Digital Services|2.0.3|2024-09-10|
|ERP Customization Mining|7.0.5|2025-05-01|
|Portal navigation demo|27.0.0|2025-06-05|
|Coaching with Learning Migration Utility|1.0.1|2021-09-16|
|Asset Management for mobile|27.0.2|2025-07-31|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|ServiceNow Otto for Health and Safety|1.6.2|2026-10-08|
|Keyboard Shortcuts AI Skills|1.0.4|2026-08-07|
|SLO - Prime|2.0.0|2026-09-10|
|Broadcom Rally Integration with DevOps|7.0.0|2026-06-16|
|Universal Task|2.8.0|2026-06-16|
|Box Spoke|3.7.1|2026-06-26|
|Insurance Special Investigations|2.5.0|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Indoor Mapping Service|1.0.8|2025-12-11|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Insurance Claims Core|3.6.2|2026-08-07|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Microsoft Entra ID Integration for Password Reset|3.0.3|2025-01-30|
|iManage Spoke|1.1.6|2026-01-20|
|Payment Card|1.5.1|2026-08-07|
|Flow Templates for DevOps|1.1.3|2023-04-06|
|Customer Household Data Model|2.0.11|2026-09-10|
|Integration Hub Usage Dashboards|3.0.0|2025-07-31|
|External Content Connectors Adobe AEM|7.0.7|2026-05-28|
|External Content Connectors Notion|7.0.7|2026-05-28|
|Foundation Data Sync for Consumers|2.2.25|2026-08-07|
|Individual Life Claims|1.4.0|2026-03-12|
|sn-component-guidance-experience|42.0.2|2026-09-10|
|Amazon Connect Spoke|1.2.0|2025-03-12|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|DevOps Insights|7.0.0|2026-06-16|
|Bot Interconnect|1.7.0|2025-07-31|
|Oracle Boot Volume Spoke|1.0.6|2022-12-01|
|Oracle Compute Engine Spoke|1.0.4|2022-12-01|
|Application Service Extensions|1.1.7|2024-11-07|
|Service Graph Connector for Tanium|1.8.2|2025-11-06|
|Workforce Optimization for HR|1.1.2|2025-07-31|
|AI Dashboard Insights|1.3.4|2026-08-07|
|Performance Analytics for Security Incident Response|10.5.2|2025-05-01|
|Header App Shell|23.0.0|2023-06-01|
|CRM Core|1.10.1|2026-09-10|
|ITOM Mobile Agent|1.0.0|2025-05-01|
|Form data collector|2.3.1|2026-08-07|
|Asset Audit Response AI Advanced|1.0.0|2026-04-09|
|Invicti Application Vulnerability Integration|1.2.1|2024-11-07|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|CSM - Foundation|2.2.3|2026-11-05|
|Microsoft 365 for ServiceNow Reporting|23.0.2|2026-09-10|
|Service Builder|3.6.1|2025-12-11|
|Qualys Integration for Security Operations|12.19.6|2025-12-11|
|Breadcrumb navigation demo|27.0.0|2025-06-05|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Service Bridge for Public Sector Digital Services \(PSDS\)|1.0.2|2025-05-01|
|External Content Connectors Adobe Acrobat Sign|7.0.7|2026-05-28|
|EA MCP Server|2.0.2|2026-10-08|
|GRC: Business Continuity Management - Core|12.1.1|2026-10-08|
|AI Readiness Evaluation|1.5.2|2026-09-10|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Cloud Spend Reports GCP|11.0.0|2026-09-10|
|Service Operations Workspace Alert Automation API|25.11.0|2026-03-12|
|ITAM Common for DaaS|11.2.1|2026-03-12|
|Field Service Capacity and Reservations Management|30.0.3|2026-03-12|
|Contact Tracing|1.30.0|2025-07-31|
|Document Processor|1.8.6|2026-07-09|
|Synthetic Monitoring|1.4.4|2025-12-11|
|Requester Experience Templates|1.0.0|2024-11-07|
|External Content Connectors GitHub Enterprise Cloud|7.0.7|2026-05-28|
|CPQ - Foundation|1.0.1|2026-04-09|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Insights Clustering Utils|3.5.1|2026-11-05|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Advanced Approval Management|2.7.0|2026-10-08|
|AI Desktop Actions Core|7.0.0|2026-10-08|
|ServiceNow Otto for Impact|7.0.6|2026-10-08|
|ServiceNow Otto for CSM Complaint Case|2.3.3|2026-11-05|
|Predictive Intelligence for Legal Service Delivery|1.2.0|2025-12-11|
|DEX for Zoom|5.0.0|2026-07-09|
|Flow Summarization|29.4.4|2026-08-07|
|Conversational SMS Integration with Twilio|4.3.0|2026-10-08|
|DevOps Feature Flag Integrations|7.0.0|2026-06-16|
|Leader Hub|1.5.0|2026-03-12|
|Configure, Price an Quote for Technology Provider - Advanced|1.0.2|2026-04-09|
|Slack Spoke|1.8.0|2025-09-10|
|Microsoft Azure DevOps Boards Spoke|3.1.0|2025-09-10|
|Vulnerability Response|26.5.3|2026-01-20|
|Service Graph Connector for Akamai API Security|1.0.0|2025-10-16|
|Vulnerability Response Integration with NVD|1.7.2|2025-07-31|
|External Content Connectors Trello|7.0.7|2026-05-28|
|RMA Case Management|2.3.4|2026-09-10|
|Financial Services Personal Deposit Operations|3.6.0|2026-03-12|
|Telecommunications Prime|2.5.2|2026-11-05|
|AIS ZTSD Gemma|1.0.6|2026-09-10|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|ServiceNow Otto for Customer Service Management \(CSM\)|17.0.1|2026-11-05|
|AI Agents for Meetings|1.0.11|2026-10-08|
|AI Analytics|5.5.2|2026-11-05|
|FSO - Foundation|1.0.0|2026-04-09|
|@devsnc/sn-uibtk-scope-picker|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-features-catalog-modal|29.6.6|2026-09-10|
|AI Risk and Compliance Management|23.2.1|2026-11-05|
|Professional Data Model|1.1.0|2025-12-11|
|Standard ticket page summarization|1.3.3|2026-08-07|
|DEX Desktop Assistant|5.1.1|2026-08-07|
|GRC: Advanced Core|22.0.1|2026-03-12|
|DEX for Zoom|5.0.0|2026-07-09|
|Map Integrations for Field Service|29.0.8|2026-03-12|
|Microsoft Security Response Center Spoke|1.3.0|2025-09-10|
|Zoom Spoke|4.6.2|2026-01-20|
|sn-guided-action-playbook-card|33.0.1|2025-12-11|
|Google Chat Spoke|1.2.0|2025-09-10|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Microsoft Azure Notification Hub Spoke|2.0.0|2024-11-07|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|Software Asset Management for CPE support|1.0.0|2022-08-04|
|Service Graph Connector for Google Console|1.0.0|2024-08-01|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Status Report UI Component for MSIM Workspace|1.0.2|2024-11-07|
|DLP Incident Response integration with Netskope|1.2.1|2026-01-20|
|External Content Connectors Microsoft Teams|7.0.7|2026-05-28|
|Software Asset Management integration with Tableau|1.0.1|2024-08-01|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Privacy Employee User|19.0.1|2024-08-01|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Matrix report|21.0.1|2025-07-31|
|Financial Services Document Management|1.3.1|2022-02-03|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|sn-app-par-components-scheduled-export|8.4.12|2026-11-05|
|sn-app-par-components-library-recommendation-widgets|8.4.12|2026-11-05|
|GRC Compliance Case Management Full Access|18.1.1|2024-06-06|
|PPM Collaboration|2.1.0|2024-11-07|
|Core Business Suite|3.3.2|2026-08-07|
|Service Exchange - Advanced|1.1.14|2026-11-05|
|Password Reset for Virtual Agent|5.0.6|2025-07-31|
|CPQ for Manufacturing Foundation|4.0.0|2026-10-08|
|ITOM - Prime|1.2.6|2026-11-05|
|Group-Action Framework|8.1.0|2026-10-08|
|FSO - Foundation|1.0.0|2026-04-09|
|Google Cloud Storage Spoke|1.1.1|2025-12-11|
|ServiceNow Otto for Document Voice|2.0.13|2026-11-05|
|Service Graph Connector for Microsoft Intune|2.7.1|2025-10-16|
|CSM - Advanced|2.2.3|2026-11-05|
|Microsoft Defender for Office365 Integration for SecOps|2.3.4|2024-12-05|
|Financial Services Document Management|1.3.1|2022-02-03|
|GRC: Compliance Case Management|21.1.0|2025-12-11|
|Workplace Space Mapping|1.20.5|2026-06-16|
|CCG Content Pack|1.3.12|2024-11-07|
|SPM Common UI Component|4.1.1|2026-09-10|
|Order Case Playbook|1.4.1|2025-12-11|
|SPO - Foundation|2.0.2|2026-11-05|
|Core Business Suite for Health and Safety|3.3.2|2026-08-07|
|TSOM - Prime|3.0.5|2026-10-08|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|Core Business Suite|3.3.2|2026-08-07|
|Claim Common|2.3.3|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Major Security Incident Management|3.5.1|2026-01-20|
|CMDB CI Class Models|1.94.3|2026-09-10|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|Vulnerability Response Common|2.15.0|2026-01-20|
|@devsnc/uibtk-uxf-assets|29.6.6|2026-09-10|
|Flow Designer - Designer|29.5.2|2026-08-07|
|Build Agent \(Trial\)|2.7.1|2026-10-08|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|ITOM Configuration Console|28.1.1|2026-06-16|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Activity Timer|1.0.2|2026-03-12|
|Customer Service integration with Social Media Store|1.0.2|2026-03-12|
|GRC: Crisis Management integration with Everbridge Notifications|12.1.2|2026-10-08|
|Vulnerability Response Mobile|11.1.1|2023-05-04|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Tableau Spoke|1.0.2|2024-08-01|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Card data security|1.0.1|2025-07-31|
|Microsoft Azure Automation Spoke|2.0.0|2024-11-07|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|DevOps Config Exporter Content Pack|2.3.0|2023-08-03|
|RSM - Advanced|1.1.1|2026-08-07|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|sn-app-par-components-export-modal|8.4.12|2026-11-05|
|DEX for Zoom|5.0.0|2026-07-09|
|ServiceNow Otto for RPA Hub|5.1.1|2026-08-07|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|AI Enhanced Recommended Actions|1.0.5|2026-08-07|
|Email Interaction Core|1.0.3|2025-12-11|
|ServiceNow Otto for Care Team Operations|2.1.1|2026-09-10|
|sn-topology-map|4.0.0|2025-07-31|
|Field Service Management for Telecommunications|3.0.2|2025-12-11|
|@devsnc/sn-devops-pipeline|21.0.5|2022-08-04|
|Collaboration applications - common|1.1.0|2025-12-11|
|Vulnerability Response Integration with Tenable|5.2.1|2025-12-11|
|Territory Planning|30.0.3|2026-03-12|
|sn-guided-action-playbook-card|33.0.1|2025-12-11|
|FSO - Prime|1.0.0|2026-04-09|
|Manufacturing Sales Promotion Claim Management|2.3.1|2025-12-11|
|Strategic Planning|4.20.0|2026-11-05|
|IRM Risk GenAI|23.1.1|2026-10-08|
|ServiceNow Otto for Financial Services Operations \(FSO\)|3.4.3|2026-09-04|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Atlassian Administration Spoke|1.0.1|2025-01-30|
|Wrike Spoke|1.3.0|2025-09-10|
|External Content Connectors ServiceNow Instance|7.0.7|2026-05-28|
|Personal Lines Underwriting|2.5.0|2026-03-12|
|sn-app-analytics-workflow-kpi|8.0.3|2026-11-05|
|sn-app-par-components-config-panel-section-message|8.4.12|2026-11-05|
|AI Control Tower for Enterprise AI Foundation|1.9.7|2026-11-05|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Enterprise Architecture for AICT|1.0.1|2026-10-08|
|@devsnc/sn-uibtk-element-context-menu|29.6.6|2026-09-10|
|@devsnc/library-uibtk-commons|29.6.6|2026-09-10|
|sn-guided-action-playbook-card|33.0.1|2025-12-11|
|Flow Generation|29.4.4|2026-08-07|
|FSO - Foundation|1.0.0|2026-04-09|
|Conversational Integration with Google Business Messages|1.1.1|2024-02-01|
|Flow troubleshooting agent|1.0.12|2026-09-10|
|Site Reliability Metrics|2.1.7|2023-11-02|
|Predictive Intelligence for User Reported Phishing|10.3.7|2024-09-10|
|Amazon Alexa Spoke|1.1.0|2024-11-07|
|Microsoft Azure Application Insights Spoke|2.0.0|2024-11-07|
|FSO - Foundation|1.0.0|2026-04-09|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Zoom extension for Omnichannel Callback|1.3.6|2025-07-31|
|Service Graph Connector for GCP|1.11.0|2025-10-16|
|Engagement Messenger|5.12.1|2026-01-20|
|Roadmunk Spoke|1.6.5|2024-07-11|
|External Content Connectors Sharepoint Online|7.0.7|2026-05-28|
|External Content Connectors FluidTopics|7.0.7|2026-05-28|
|GRC: Mobile|18.0.0|2024-02-01|
|Analytics toolkit|8.4.12|2026-11-05|
|Core Business Suite Foundation for Health and Safety|3.3.2|2026-08-07|
|Process Automation Designer|29.7.11|2026-11-05|
|sn-task-planner|22.16.1|2026-10-08|
|KPI Framework|7.0.0|2026-09-10|
|Cloud Workspace|2.2.0|2025-12-11|
|Cloud Spend Reports AWS|11.0.0|2026-09-10|
|Post Assessment Actions for Smart Assessments|23.0.3|2026-09-10|
|Shodan Exploit Integration for Security Operations|10.8.0|2024-11-07|
|Authentication for conversational channels|1.1.0|2026-03-12|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Tasks for mobile|27.1.0|2024-11-07|
|Credentials Core|1.2.0|2026-06-16|
|Scope 3 emissions management|21.1.1|2025-12-11|
|Manufacturing Sales Promotion Management|2.3.4|2025-12-11|
|Digital Signature API|26.0.0|2024-08-01|
|Financial Services Document Management|1.3.1|2022-02-03|
|Manage Order Operations|2.2.0|2026-09-10|
|Oracle Virtual Cloud Network Spoke|1.0.4|2022-12-01|
|ReleaseOps|2.5.1|2026-11-05|
|External Content Connectors Docusign|7.0.7|2026-05-28|
|Order Management Portal|2.1.0|2025-07-31|
|Threat Intelligence Security Center integration with Shodan|1.0.7|2025-05-01|
|@devsnc/library-uibtk-screen|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-menu-elements|29.6.6|2026-09-10|
|Integrated Risk Management Professional|23.0.2|2026-09-10|
|Agentic Contact Center for Insurance|1.3.3|2026-09-04|
|Agentic Contact Center for Banking|1.4.5|2026-09-04|
|Vulnerability Crisis Management|1.0.1|2024-08-01|
|Field Service Manager Mobile|1.1.0|2026-04-09|
|Microsoft Azure Managed Storage Spoke|2.0.1|2024-11-07|
|Microsoft Azure Blob Storage Spoke|2.0.0|2024-11-07|
|Cloud Insights Billing|6.0.1|2024-04-04|
|External Content Connectors Jira Cloud|7.0.7|2026-05-28|
|OpenAI Generative AI Spoke|3.4.0|2025-07-31|
|Sales and Order Management for Telecommunications - Prime|3.0.2|2026-10-08|
|Attribute propagation|9.4.3|2026-09-10|
|Sales and Order Management for Technology Provider - Advanced|1.0.10|2026-10-08|
|ServiceNow Otto for Virtual Agent Configurations|19.0.4|2026-11-05|
|@devsnc/behavior-uibtk-media|29.6.6|2026-09-10|
|Core Business Suite Advanced for Health and Safety|3.3.2|2026-08-07|
|CIO Dashboard|2.1.1|2025-12-11|
|Unified Security Exposure Management \(USEM\) - Foundation|2.2.3|2026-08-07|
|CRM Touchpoint|1.6.1|2026-09-10|
|CPQ Config Agent A2A|1.1.7|2026-09-10|
|MID Guardian|1.0.4|2025-12-11|
|Proactive Engagement|5.2.0|2026-09-10|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Employee Center|44.4.3|2026-11-05|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|CMDB success advisor|3.2.0|2026-10-08|
|Intelligent Servicing for Fraud|2.6.0|2026-03-12|
|sn-app-par-components-data-visualization-wrapper|8.4.12|2026-11-05|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|External content connectors - ServiceNow Otto agent|1.2.0|2026-08-07|
|Vulnerability Response Integration with Veracode|4.7.3|2025-12-11|
|Change Management for Field Service|1.1.2|2025-01-02|
|Blue Prism Spoke|1.0.2|2022-09-21|
|MIF Customer Instance|4.1.3|2026-08-07|
|X Spoke|2.3.0|2025-09-10|
|ATF troubleshooting agent|1.0.6|2026-03-12|
|Site Reliability Metrics UX|2.1.7|2023-11-02|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|Google Compute Engine Spoke|1.0.5|2024-09-10|
|FDIH Dashboard|25.0.5|2024-11-07|
|Microsoft Endpoint Configuration Manager Spoke|1.8.1|2025-06-05|
|Security Incident Response Mobile|10.4.0|2024-11-07|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Microsoft Azure Sentinel Incident Ingestion Integration For Security Operations|11.2.3|2026-05-05|
|Instance Security Center: NLU|3.0.1|2022-09-01|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|AI Data Explorer|5.2.14|2026-11-05|
|TSOM - Prime|3.0.5|2026-10-08|
|Guided Decisions|38.0.2|2025-12-11|
|AI Data Kit|9.1.6|2026-11-05|
|ServiceNow Otto for Lux Builder|1.0.14|2026-11-05|
|Cyber Physical Systems Security Foundation|1.0.5|2026-09-10|
|Cyber Physical Systems Operations Foundation|1.0.5|2026-09-10|
|@devsnc/sn-uibtk-content-tree-picker|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-stage-preview|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-element-navigator|29.6.6|2026-09-10|
|ServiceNow Otto for Workplace Service Delivery \(WSD\)|1.1.20|2026-08-07|
|Contact card component|26.0.0|2025-12-11|
|Guided Self-Service in Employee Center|3.2.2|2025-12-11|
|Forecast planning analysis|21.1.0|2025-12-11|
|Security Posture Control Core|7.0.1|2025-12-11|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Gifts and Entertainment Compliance|1.3.0|2025-12-11|
|GRC: Common Workspace Elements|23.1.4|2026-10-08|
|Process Mining|29.7.17|2026-11-05|
|Core Business Suite for Legal|3.3.2|2026-08-07|
|Process Mining Workspace Components|29.7.17|2026-11-05|
|DEX for Zoom|5.0.0|2026-07-09|
|Healthcare Operations Core|2.3.0|2026-03-12|
|ServiceNow Studio for App Engine|28.2.1|2025-12-11|
|External Content Connectors Dropbox|7.0.7|2026-05-28|
|API Service Graph Connector for Kong Konnect|1.0.0|2025-10-16|
|Core Business Suite Advanced for Health and Safety|3.3.2|2026-08-07|
|Project Status Report|1.1.0|2023-02-02|
|Employee Experience VA Components|1.0.0|2023-08-03|
|ServiceNow Otto for Talent|1.9.3|2026-10-08|
|@devsnc/sn-uibtk-text-link|29.6.6|2026-09-10|
|Scenario Planning for PPM|2.4.0|2025-12-11|
|ICW - Foundation|1.0.3|2026-05-05|
|Journey Accelerator|6.10.0|2026-06-16|
|Conversational subflows and actions|30.0.4|2026-08-07|
|Amazon SQS Spoke|1.0.1|2025-01-02|
|GRC: Common Dashboard Elements|18.1.4|2024-06-06|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|ServiceNow Kafka Consumer|1.0.1|2023-04-06|
|Snowflake Spoke|1.0.3|2025-09-10|
|Slack Activities for PAD|1.0.3|2023-01-12|
|Document Template integration with DocuSign|1.7.1|2026-03-12|
|Vulnerability Solution Management|10.4.3|2022-12-01|
|Natural Language Understanding Models for Sourcing and Procurement Operations|2.0.5|2023-05-04|
|Business Location|5.7.3|2026-09-10|
|Retry Handler Framework|1.0.2|2022-09-21|
|Team Performance|202507.0.2|2025-07-31|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Oracle Netsuite Spoke|1.0.3|2025-09-10|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|COVID-19 Global Health Data Set|1.20.3|2024-05-09|
|Financial Services Document Management|1.3.1|2022-02-03|
|Service Graph Connector for AWS|2.12.1|2025-10-16|
|SGC Central|2.7.9|2026-10-08|
|HR Service Delivery Integration with Ultimate Kronos Group|2.0.6|2024-06-06|
|sn-docs|7.9.1|2026-09-10|
|CRM Flow Wizards|1.0.1|2023-04-06|
|GoTo Spoke|2.0.1|2021-08-19|
|ACL Assessment for Reports|3.1.2|2025-01-30|
|Related party|1.0.6|2023-02-02|
|Service Graph Connector Support Tools|1.0.0|2024-02-01|
|Insurance claims|1.2.2|2026-03-12|
|sn-circuit-map|5.0.0|2025-07-31|
|sn-app-par-nacm-component|8.4.12|2026-11-05|
|Google Directory Spoke|1.5.2|2024-10-03|
|Virtual Machine Management for Virtual Agent|3.0.11|2023-08-03|
|ServiceNow Otto AI web agent|34.0.3|2026-10-08|
|Sales and Order Management for Telecommunications, Media and Technology - Prime|1.0.12|2026-10-08|
|Gmail Spoke|1.3.3|2025-12-11|
|Card data security|1.0.1|2025-07-31|
|Virtual Agent Adapter Common|6.2.8|2026-10-08|
|Order Management Portal|2.1.0|2025-07-31|
|Card data security|1.0.1|2025-07-31|
|Conversational Help|2.0.3|2026-03-12|
|Software Asset Management Professional for Engineering Applications|1.0.3|2026-03-12|
|App Life Cycle AI Agents|29.5.2|2026-08-07|
|Amazon Route 53 Spoke|1.0.2|2022-12-01|
|API Service Graph Connector for Apigee X|2.2.2|2025-10-16|
|Flow Diagramming|29.1.1|2026-08-07|
|Splunk Search Integration for Security Operations|10.5.0|2025-07-31|
|Service Graph Connector for Jamf|2.14.4|2025-09-10|
|ServiceNow Otto for Privacy Management|23.1.1|2026-10-08|
|ITOM Line chart|27.1.1|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Work Progress Status for Agile Teams|1.0.4|2025-06-05|
|Dropbox Business Spoke|1.0.5|2024-03-07|
|External Content Connectors Box|7.0.7|2026-05-28|
|Card data security|1.0.1|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Security Operations VirusTotal Integration|10.4.1|2025-12-11|
|sn-nlq-analytics|29.0.3|2026-11-05|
|Asset Management - Procurement Integration|1.0.1|2024-11-07|
|Security Operations LogRhythm Integration|11.2.1|2025-12-11|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|AI Service Graph Connector for Google|1.5.2|2026-11-05|
|ServiceNow Otto for Voice Agents|6.2.4|2026-11-05|
|App Engine Notifications|30.1.2|2026-10-08|
|AI Agents for Core Business Suite|3.3.2|2026-08-07|
|Order Operations Case Management|3.1.3|2026-09-10|
|ITSM Employee Experience|3.4.0|2026-10-08|
|Security Support Orchestration|12.13.4|2025-01-30|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|@servicenow/sn-ai-engagement-experience|3.8.0|2026-11-05|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|SOM for Manufacturing Prime|4.0.0|2026-10-08|
|Knowledge Capabilities in UI Builder|32.7.5|2026-10-08|
|prompt-management|3.0.2|2026-10-08|
|@servicenow/sn-builder-core|29.5.14|2026-09-10|
|Microsoft Dynamics 365 Spoke|1.1.0|2025-07-31|
|User Experience Analytics API|3.1.2|2024-02-01|
|Issue Auto Resolution for HR|4.0.3|2024-06-06|
|FSO - Prime|1.0.0|2026-04-09|
|FSO - Advanced|1.0.0|2026-04-09|
|Search Configurations for mobile|29.0.7|2025-05-01|
|FSO - Foundation|1.0.0|2026-04-09|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Cisco Webex Meetings Spoke|2.3.3|2024-08-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|External Content Connectors Slack|7.0.7|2026-05-28|
|Notification Flow Wizards|2.0.1|2022-09-21|
|Legal Virtual Agent Conversations|1.3.2|2023-05-04|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|sn-app-par-components-info-content|8.4.12|2026-11-05|
|Integration Commons for CMDB|2.26.0|2026-09-10|
|Workplace Core|2.29.9|2026-10-08|
|Conversational Catalog Requests|8.1.2|2026-10-08|
|Core Business Suite Advanced|3.3.2|2026-08-07|
|@devsnc/sn-uibtk-tabs|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-minimized-dialogs-dropdown|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-domain-picker|29.6.6|2026-09-10|
|Sales Common|8.1.2|2026-09-10|
|Service Operations Workspace ITSM Applications|9.4.2|2026-09-10|
|Virtual Agent API|4.4.4|2026-11-05|
|Secops Health Analytics|2.4.3|2025-12-11|
|Vulnerability Exposure Assessment|5.2.3|2025-12-11|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|RAG for code generation|1.1.14|2026-09-10|
|Strategic Portfolio Management for Telecom Project Templates|2.0.0|2025-12-11|
|GRC: Approver Configurator|23.0.5|2026-09-10|
|App Engine Management Center|29.2.1|2026-06-16|
|Event Inquiry|1.4.0|2025-07-31|
|Impact Value Management - IT Service Management|6.0.2|2026-10-08|
|Impact Value Management - HR Service Delivery|5.0.1|2026-10-08|
|Group Life Servicing|2.5.0|2026-03-12|
|ICW Core|1.0.4|2026-05-05|
|Proactive Prompts|3.5.1|2026-06-16|
|Product Configurator|1.0.1|2024-11-07|
|ServiceNow Otto for Field Service Management|11.2.1|2026-11-05|
|Discovery and Service Mapping Patterns|1.35.1|2026-10-08|
|Calendly Spoke|1.2.0|2023-08-03|
|AI agents for SLO|2.4.0|2026-11-05|
|@devsnc/behavior-ui-interaction|29.4.8|2026-09-10|
|Cisco Webex Teams Spoke|2.3.6|2025-12-11|
|Industrial Workspace Common|4.2.4|2026-09-10|
|app-ent-data-map-components|1.0.0|2026-09-10|
|Financial Services Know Your Customer|2.5.0|2026-03-12|
|Asset Management for mobile|27.0.2|2025-07-31|
|Fallout management|8.0.0|2026-09-10|
|Milestones|2.9.1|2026-09-10|
|ITSM - Advanced|2.4.3|2026-11-05|
|ServiceNow Otto for Contract Management Pro|2.6.1|2026-10-08|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|Collaboration Services for Service Operations Workspace|9.4.3|2026-09-10|
|Field Service Mobile|29.2.3|2026-08-07|
|Data Context Engine|3.3.2|2026-06-16|
|AI Case Management|23.1.1|2026-10-08|
|Individual Life Servicing|2.5.0|2026-03-12|
|GRC Employee User|19.0.1|2024-08-01|
|External Content Connectors Gitlab|7.0.7|2026-05-28|
|Asset Shipments|1.0.0|2026-03-12|
|sn-cmdb-nlq-search|2.3.3|2024-11-07|
|Bubble trend|1.0.0|2025-05-01|
|Jira Spoke|6.0.1|2026-04-09|
|Workfront Spoke|1.3.0|2025-11-06|
|Zendesk Spoke|1.8.0|2025-11-06|
|Adobe Sign Spoke|2.7.2|2025-10-16|
|ServiceNow Voice|5.0.1|2026-02-05|
|Vulnerability Response Integration with Agile Management|1.2.2|2025-07-31|
|Order Management Portal|2.1.0|2025-07-31|
|Enterprise Asset Management for Facilities|1.0.0|2024-08-01|
|Digital Product Release Workspace|2.3.0|2025-12-11|
|Oracle Peoplesoft Financial Spoke|1.1.0|2024-03-07|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Workplace from Facebook Spoke|4.2.1|2025-11-06|
|GC Dashboard|2.0.5|2025-12-11|
|External Content Connectors Lucid|7.0.7|2026-05-28|
|External Content Connectors Zoom|7.0.7|2026-05-28|
|Access Management Flow Wizards|1.0.1|2021-09-16|
|IT Service Management Advanced|3.4.0|2026-10-08|
|AI Security and Privacy|6.3.3|2026-11-05|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|CPQ for Manufacturing Advanced|4.0.0|2026-10-08|
|ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)|6.0.17|2026-10-08|
|HRSD - Foundation|2.3.1|2026-10-08|
|@devsnc/sn-uibtk-conditional-renderer|29.6.6|2026-09-10|
|@devsnc/library-uibtk-uxvalue|29.6.6|2026-09-10|
|HCLS - Foundation|3.1.0|2026-09-10|
|FSO - Advanced|1.0.0|2026-04-09|
|Manufacturing Repair Claim Management Advanced|1.3.1|2025-12-11|
|Enterprise Asset Management for Healthcare Advanced|2.0.1|2026-09-10|
|Employee Slate \(built for Now Assist\)|1.6.2|2026-11-05|
|Qualtrics Spoke|1.3.0|2025-11-06|
|External Content Connectors Workvivo|7.0.7|2026-05-28|
|External Content Connectors Google Drive|7.0.7|2026-05-28|
|Employee Center for Microsoft Viva Connections|2.0.8|2025-07-31|
|External Content Connectors Workday|7.0.7|2026-05-28|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|ITOM Guided Setup - New|27.3.1|2026-06-16|
|Licensing Engine|6.6.1|2026-11-05|
|Public Sector Digital Services AI Agent Collection|2.1.1|2026-10-08|
|ServiceNow Otto for Purchase Order Management \(POM\)|1.4.1|2026-09-10|
|Formula builder connected|23.0.2|2026-09-10|
|HR Service Delivery Advanced Integration with Workday|2.2.6|2025-12-11|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|Case Digests|2.0.0|2026-03-12|
|Manufacturing Labor Common|1.3.1|2025-12-11|
|Finance Common Architecture|15.0.0|2026-09-10|
|Health and Safety - Prime|1.0.9|2026-10-08|
|Process Mining for Source-to-Pay Operations|1.0.1|2024-08-01|
|Service Exchange Order Management for Providers|2.2.25|2026-08-07|
|AI Agents for Talent|6.1.0|2026-10-08|
|AI Control Tower - Evaluations|4.2.3|2026-11-05|
|sn-app-par-components-share-dialog|8.4.12|2026-11-05|
|Zero Touch Service Desk|3.3.3|2026-10-08|
|AI Control Tower|7.1.9|2026-11-05|
|AI Admin Center|6.2.5|2026-11-05|
|@devsnc/sn-uibtk-data-navigator|29.6.6|2026-09-10|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|BCM mobile app|9.1.3|2025-12-11|
|HR Service Delivery for Microsoft 365|3.8.0|2025-12-11|
|Business Object Core|2.1.0|2025-12-11|
|Task Plan Templates|5.0.0|2026-09-10|
|Reporting UI Component for Workspace|2.5.0|2026-07-09|
|Cloud Cost Management Azure|11.0.0|2026-09-10|
|PSDS - Foundation|1.0.1|2026-04-09|
|OTSM Foundation|1.0.1|2026-04-09|
|Audio player component|27.3.1|2026-03-12|
|Product Configurator|1.0.1|2024-11-07|
|External Content Connectors Zendesk|7.0.7|2026-05-28|
|External Content Connectors Amazon S3|7.0.7|2026-05-28|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Financial Services Document Management|1.3.1|2022-02-03|
|CrowdStrike Falcon EDR Integration for Threat Intelligence Security Center|3.0.0|2024-11-07|
|HR Multi Instance Integration for Consumer|2.0.0|2025-07-31|
|Amazon CloudWatch Spoke|1.0.2|2022-12-01|
|External Content Connectors Application Suite|7.0.7|2026-05-28|
|External Content Connectors Wordpress|7.0.7|2026-05-28|
|External Content Connectors Hubspot|7.0.7|2026-05-28|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Attribute Pack|5.0.0|2025-07-31|
|sn-app-par-components-info-panel|8.4.12|2026-11-05|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Enhanced Features for IRM Professional|23.1.0|2026-10-08|
|Core Business Suite Foundation|3.3.2|2026-08-07|
|@devsnc/library-uibtk-macroponent|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-preset-pane|29.6.6|2026-09-10|
|Core Business Suite for Human Resources|3.3.2|2026-08-07|
|Product Inventory Advanced|14.3.3|2026-09-10|
|Vulnerability Response Integration with Palo Alto Networks Prisma Cloud Compute|3.5.0|2025-12-11|
|ESG integration with DEX|21.1.0|2025-12-11|
|GRC: SOX Content Pack|21.1.0|2025-12-11|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Workflow Studio|29.2.2|2026-08-07|
|ServiceNow Otto for Automation Center|1.3.0|2026-08-07|
|Strategic Portfolio Management for Telecom Project Templates|2.0.0|2025-12-11|
|External Credential Storage and Management Application|1.3.1|2025-12-11|
|Care Team Mobile|1.2.0|2026-03-12|
|sn-reusable-impact-framework|22.3.2|2026-06-16|
|Field Service Management Scheduling Automations|29.0.6|2026-03-12|
|AI Agents Platform Usecase|1.0.5|2025-03-12|
|Flow Execution Analysis|29.2.8|2026-06-16|
|Vulnerability Response Integration Framework|1.3.0|2026-01-20|
|Customer Request for Quote|1.0.0|2025-12-11|
|Financial Services Business Lifecycle|3.6.0|2026-03-12|
|ServiceNow Otto for Core Business Suite|3.3.2|2026-08-07|
|sn-experiment-ui|1.1.20|2026-10-08|
|Cyber Physical Systems Control Tower Foundation|1.0.2|2026-09-10|
|@devsnc/sn-uibtk-form-factor-controls|29.6.6|2026-09-10|
|Meeting Watcher - UI Builder Data Resource|9.4.2|2026-09-10|
|Lead Management Application|5.0.0|2025-12-11|
|GRC: Compliance Management Workspace|21.1.3|2025-12-11|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Manufacturing Recall Claim Management Advanced|1.1.1|2025-12-11|
|AIOps Dashboards|26.2.0|2025-12-11|
|GRC: Audit Management Workspace|22.0.1|2026-03-12|
|ER integration with NAVEX|1.1.1|2024-02-01|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|Google Meet Spoke|1.2.1|2025-11-06|
|Strategic Spend Tracking for PPM|1.2.0|2025-12-11|
|Trello Spoke|1.4.0|2025-11-06|
|GRC: Management Reporting|18.1.0|2024-06-06|
|SPM Benchmarking|1.0.0|2022-11-03|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Vulnerability Response Licensing and Usage|2.9.1|2026-01-20|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|AI Native Experience for AI Control Tower - ServicenowAI|4.0.6|2026-11-05|
|Alert Assist|3.16.3|2026-11-05|
|@devsnc/library-uibtk-ux-value-resolver|29.6.6|2026-09-10|
|Workplace Connectors|2.3.8|2026-08-07|
|Enterprise Asset Management Advanced|2.0.0|2026-09-10|
|Request Management for Service Operations Workspace|9.4.2|2026-09-10|
|Configuration Compliance|15.5.3|2025-12-11|
|Total Cost of Ownership|1.1.0|2026-06-16|
|Manufacturing Recall Claim Management|1.3.3|2025-12-11|
|Configure, Price an Quote for Telecommunications - Advanced|1.0.2|2026-04-09|
|Field Service Territory Planning|30.0.3|2026-03-12|
|Resolution Shaper|29.0.10|2026-03-12|
|Field Service Virtual Agent Conversations|1.7.0|2025-07-31|
|SmartRecruiters Spoke|1.0.0|2021-11-18|
|Order Case Playbook|1.4.1|2025-12-11|
|Process Automation Content|28.1.4|2025-09-10|
|AI SGC Discovery|2.2.0|2026-11-05|
|Procurement Case Management|20.0.0|2026-09-10|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|ITSM Mobile Agent|10.2.0|2025-12-11|
|CRM Territory Extensions|2.0.3|2026-03-12|
|Enterprise Portfolio|1.3.0|2025-12-11|
|Threat Intelligence Security Center integration with Splunk Search|3.0.5|2025-03-12|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|RSM - Foundation|1.1.1|2026-08-07|
|sn-formula-kit|1.2.2|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Financial Services Know Your Customer|2.5.0|2026-03-12|
|Financial Services Credit Operations|3.7.0|2026-03-12|
|Personal Lines Claims|4.4.0|2026-03-12|
|Inventory Number Management|5.0.0|2025-07-31|
|Impact Common|12.0.3|2026-10-08|
|Analytics Generation|4.1.21|2026-10-08|
|Service Exchange - Prime|1.1.14|2026-11-05|
|ServiceNow AI Lens Core|8.2.1|2026-11-05|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|DEX Self Service|5.1.1|2026-08-07|
|Business Portal|2.4.0|2026-06-16|
|Industrial Workspace Common|4.2.4|2026-09-10|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|Cloud Integrations GCP|11.0.0|2026-09-10|
|Advanced Response Automation for Smart assessments|23.0.2|2026-09-10|
|GRC: Financial Services Controls Accelerator|22.0.1|2026-03-12|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|SOM - Advanced|1.0.1|2026-04-09|
|Order Management|5.0.0|2023-02-02|
|Problem Management Migration Utility|2.3.0|2026-03-12|
|Conversational Integration with Apple Messages for Business|1.3.0|2026-03-12|
|Work Item Integrations Common|1.15.0|2026-06-16|
|Security Operations Setup Assistant|10.4.41|2026-06-16|
|Workplace Concierge|1.7.11|2026-07-09|
|Elasticsearch Integration for Security Operations|10.3.4|2024-11-07|
|Homepage deprecation help tool|2.0.2|2024-11-07|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|sn-app-par-components-create-indicator-modal|8.4.12|2026-11-05|
|ServiceNow Otto for Employee Experience|4.4.3|2026-08-07|
|ServiceNow Enterprise Asset Management|11.0.0|2026-09-10|
|Care Team Portal|2.2.0|2026-03-12|
|Problem Management for Service Operations Workspace|9.4.2|2026-09-10|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|Personal Lines Underwriting|2.5.0|2026-03-12|
|Foundation Data Sync|2.2.25|2026-08-07|
|Recommended Actions for Security Operations|2.3.7|2026-10-08|
|Health and Safety Incident Management PA Content Pack|10.1.2|2026-09-10|
|Care Team Operations AI agent collection|2.2.0|2026-10-08|
|Dynamic Guidance|28.6.2|2026-10-08|
|sn-ia-summary-card|1.1.0|2026-08-07|
|Manufacturing Sales Promotion Management|2.3.4|2025-12-11|
|ATF Test Generator and Cloud Runner|3.2.1|2026-08-27|
|AIOps Experience|27.0.0|2026-03-12|
|sn-app-par-coreui-migration-center|4.0.3|2026-03-12|
|Chat integration with Security Incident Management|1.2.10|2025-07-31|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Requirement Intake Diagram|1.0.1|2024-12-05|
|Virtual Agent for Source-to-Pay Operations|3.11.0|2025-07-31|
|Workplace Agent for mobile|1.4.5|2026-03-12|
|Customer Request for Quote|1.0.0|2025-12-11|
|Fallout management|8.0.0|2026-09-10|
|Equifax Spoke|1.0.0|2023-08-03|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|AI slot-filling for catalog items|1.4.5|2026-08-07|
|Mitigation Controls Monitoring|4.1.4|2025-12-11|
|Cloud Cost Management Core|11.0.0|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Customer Service Portal|25.3.3|2026-06-16|
|ServiceNow Otto in Document Management|4.0.11|2026-09-18|
|Craft Spoke|1.0.0|2024-11-07|
|Core Business Suite Prime|3.3.2|2026-08-07|
|Retail Core|7.6.1|2026-10-08|
|ITSM NLU Model for Virtual Agent Conversations|8.2.0|2025-05-01|
|Agency Support Model|4.0.1|2026-09-10|
|ServiceNow Otto for Public Sector Digital Services \(PSDS\)|2.6.1|2026-10-08|
|Visibility Content|6.35.0|2026-09-10|
|SBOM Core|6.2.2|2025-12-11|
|Security Incident Response|14.4.0|2026-09-10|
|Health and Safety Case Management|6.4.1|2026-09-10|
|MISP integration for Security Operations|1.4.4|2026-02-05|
|Process Automation Experience Demo|24.1.4|2024-10-03|
|TSOM - Advanced|3.0.5|2026-10-08|
|sn-topology-map|4.0.0|2025-07-31|
|Core Business Suite Prime for Health and Safety|3.3.3|2026-09-10|
|@servicenow/sn-cb-usage|27.2.29|2025-05-01|
|Data Model for Order Management|17.1.0|2026-09-10|
|Price Management|18.0.4|2026-09-10|
|Core Business Suite Prime for Legal|3.3.2|2026-08-07|
|Application spoke selector|1.6.0|2026-08-07|
|Dispute Content Pack for US Regulations|1.1.3|2025-12-11|
|Incident Management for Service Operations Workspace|9.4.2|2026-09-10|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Shift Handover Application|2.1.0|2026-09-10|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Financial Services Payment Operations|2.6.0|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|PAR CoreUI Migration Scripts|4.0.3|2026-03-12|
|Cloud Cost Management Advanced|1.1.1|2026-11-05|
|Instance Security Center: Virtual Agent|3.0.0|2022-02-03|
|sn-app-par-components-component-builder|8.4.12|2026-11-05|
|Subscription Management v2|6.6.1|2026-11-05|
|Manufacturing Commercial Operations AI agents collection|5.1.0|2026-10-08|
|Microsoft Word Add-in for ServiceNow Contracts|1.6.7|2025-12-11|
|Order to cash common architecture|1.6.6|2026-09-10|
|Platform AI Agents and Skills|14.2.5|2026-11-05|
|Threat Intelligence Security Center integration with VirusTotal|3.0.3|2025-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Employee Experience VA topics and topic blocks|1.1.2|2023-05-04|
|Core Business Suite for Finance|3.3.2|2026-08-07|
|Content Publishing|37.3.3|2026-08-07|
|Node map Experience Component|27.3.2|2026-08-07|
|Legal Simple Intellectual Property|1.6.0|2025-12-11|
|Financial Services Document Management|1.3.1|2022-02-03|
|Care Team Mobile|1.2.0|2026-03-12|
|APO - Foundation|2.0.0|2026-09-10|
|Agent-Initiated Messaging Interface|1.0.22|2026-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|GRC: Policy and Compliance integrator|21.1.0|2025-12-11|
|Touchpoint Meeting|3.0.7|2026-08-07|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|AI Agents for Domain Separation|1.0.5|2026-04-09|
|Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Site Mapping for Field Service Management|2.1.1|2026-03-12|
|Commercial Lines Claims|4.4.0|2026-03-12|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Setup Hub Content|6.1.1|2026-11-05|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Core Business Suite For Workplace Service Delivery|3.3.3|2026-08-07|
|@devsnc/sn-uibtk-style-provider|29.6.6|2026-09-10|
|Integrated Risk Management Enterprise|23.0.2|2026-09-10|
|Cloud Services Catalog Terraform Connector|1.9.1|2025-12-11|
|GRC: Risk Management Workspace|21.1.1|2025-12-11|
|Operational Sustainability Management Prime|23.0.3|2026-09-10|
|Github Application Vulnerability Integration|2.3.1|2025-12-11|
|DEX Self Service|5.1.1|2026-08-07|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Conversation Improvement themes|1.0.8|2026-05-05|
|Financial Services Business Loan Operations|3.6.0|2026-03-12|
|Core Business Suite Foundation for Workplace Services|3.3.3|2026-08-07|
|Order Management Portal|2.1.0|2025-07-31|
|ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)|5.1.0|2026-10-08|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Google Tasks Spoke|1.4.0|2025-09-10|
|AI Control Tower for ServiceNow Otto|7.1.2|2026-11-05|
|@devsnc/sn-uibtk-style-pane|29.6.6|2026-09-10|
|WDF Unified Hub|1.1.0|2026-07-09|
|Case Playbook for Onboarding|8.1.0|2025-12-11|
|Invoice Case Management|13.2.4|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-csm-custom-activity-tile|4.3.1|2026-03-12|
|Proactive Customer Service Operations with Event Management|25.0.2|2026-03-12|
|Workplace Stack Plan|1.5.12|2026-06-16|
|Card data security|1.0.1|2025-07-31|
|Core Business Suite Prime for Workplace Services|3.3.5|2026-11-05|
|ServiceNow Otto for Advanced Approval Management|1.3.0|2026-10-08|
|Enterprise Architecture Cloud Assessment|1.0.1|2025-01-30|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Contracts and Entitlement Workflows|13.0.0|2025-12-11|
|SBOM Response|6.4.1|2025-12-11|
|Tasks for mobile|27.1.0|2024-11-07|
|Asset Management for mobile|27.0.2|2025-07-31|
|Mobile App Builder API|27.11.0|2025-07-31|
|Attribute propagation|9.4.3|2026-09-10|
|Resizable panes component|28.0.3|2025-12-11|
|ITSM Fulfiller Experience|3.4.0|2026-10-08|
|Manufacturing Commercial Operations Foundation|4.0.0|2026-10-08|
|Financial Services Personal Loan Operations|3.6.0|2026-03-12|
|TNI - Advanced|2.3.0|2026-09-10|
|Telecommunications Advanced|2.5.2|2026-11-05|
|sn-rack|4.0.0|2025-07-31|
|ServiceNow Otto for Telecommunications Service Management|2.5.2|2026-11-05|
|Group Life Servicing|2.5.0|2026-03-12|
|AI Service Graph Connector for Microsoft|3.3.1|2026-11-05|
|Service Exchange - Foundation|1.1.14|2026-11-05|
|Document Processor|1.8.6|2026-07-09|
|Model Context Protocol Client|2.4.5|2026-10-08|
|Security Center|3.2.5|2026-06-16|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Intent Discovery|3.3.8|2026-05-05|
|Financial Services Treasury Operations|3.6.0|2026-03-12|
|Compatibility Management|6.7.0|2026-09-10|
|MCP for Strategic Portfolio Management|1.5.0|2026-10-08|
|GRC Common GenAI|23.1.3|2026-10-08|
|Digital Product Release|2.3.2|2025-12-11|
|GRC: NIST CSF Use Case Accelerator|21.1.0|2025-12-11|
|Security Incident Response - Prime|1.0.10|2026-09-10|
|Cloud Insights Billing|6.0.1|2024-04-04|
|Individual Life Servicing|2.5.0|2026-03-12|
|Deployment Pipeline|30.1.2|2026-10-08|
|@devsnc/sn-uibtk-replace-component|29.6.6|2026-09-10|
|Payment Card|1.5.1|2026-08-07|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-component-account-hierarchy|29.0.7|2026-03-12|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|TNI and DCNAM AI Content Collection|2.3.0|2026-09-10|
|AI Agents for Telecommunications, Media and Technology|6.3.2|2026-10-08|
|SuccessFactors Learning Spoke|1.0.0|2025-01-30|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Customer Service Management AI agent collection|9.0.2|2026-11-05|
|@devsnc/sn-uibtk-toolbox|29.6.6|2026-09-10|
|AI Platform skills|3.2.2|2026-09-10|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Telecommunications Foundation|2.5.2|2026-11-05|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|GRC Compliance Case Management Advanced|18.1.1|2024-06-06|
|Financial Services Document Management|1.3.1|2022-02-03|
|IBM QRadar Integration for Security Operations|10.3.7|2024-11-07|
|Service Graph Connector for NOKIA Altiplano|1.2.1|2025-12-11|
|Access Analyzer|6.0.6|2026-05-21|
|ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)|11.0.2|2026-11-05|
|FSM - Advanced|2.2.1|2026-11-05|
|Document Processor|1.8.6|2026-07-09|
|Unified Security Exposure Management \(USEM\) - Prime|2.2.3|2026-08-07|
|Security Operations CrowdStrike Intelligence Integration|10.8.0|2025-12-11|
|DevOps Change Health Scan Content Pack|6.2.0|2025-12-11|
|ServiceNow Otto for OT Service Management|3.1.6|2026-11-05|
|sn-hla-admin-experience|1.0.2|2026-01-20|
|sn-viz-designer|8.4.8|2026-11-05|
|AI Agents for Service Exchange Provider|1.1.13|2026-11-05|
|TNI - Advanced|2.3.0|2026-09-10|
|Query Generation|7.0.1|2026-10-08|
|Source-to-Pay Workspace|21.0.0|2026-09-10|
|OT Asset Management|2.2.1|2026-09-10|
|GRC: Compliance Assessment|23.0.2|2026-09-10|
|GRC: taxonomy management|23.0.2|2026-09-10|
|Operational Technology Vulnerability Response|3.2.7|2026-09-10|
|Manufacturing Core|2.3.3|2025-12-11|
|Planned Task Common|1.1.0|2025-12-11|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Interceptor UI for Service Operations Workspace|9.4.2|2026-09-10|
|Content Pack for CMDB|2.1.1|2026-08-07|
|Service Test Management|5.0.1|2025-12-11|
|Enterprise Asset Management for DCNAM Advanced|2.0.0|2026-09-10|
|Employee Experience Foundation|30.0.3|2025-12-11|
|AI Search For Next Experience|5.0.2|2026-02-05|
|FSO - Foundation|1.0.0|2026-04-09|
|IBM License Compliance for Software Asset Management|6.0.7|2026-03-12|
|Geo Map component|1.2.0|2025-07-31|
|ServiceNow Otto for Cloud Cost Management|1.1.1|2026-11-05|
|Security Simulation and Training Integration for SecOps|2.1.3|2024-05-09|
|sn-app-analytics-center|8.4.7|2026-11-05|
|Data Relationships Framework|12.0.2|2026-09-10|
|Experimentation Framework Core|1.1.20|2026-10-08|
|GRC: Metrics|23.1.2|2026-10-08|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|GRC: Composite Entity|21.1.1|2025-12-11|
|GRC integration with Thomson Reuters Regulatory Intelligence|21.1.0|2025-12-11|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Voice input for Now Assist|1.5.0|2026-07-09|
|Order Management for Telecom, Media and Tech|13.1.2|2025-12-11|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|ACC Admin Workspace|1.0.0|2025-12-11|
|Workplace Service Delivery integration with Microsoft Places|1.2.5|2025-12-11|
|GRC Feature roles|23.0.3|2026-09-10|
|Goal Framework for SPM|2.13.0|2026-11-05|
|Manufacturing Repair Claim Management|1.3.3|2025-12-11|
|AI Search Spoke|2.0.3|2023-09-20|
|ServiceNow Add-Ins for Microsoft Office|7.4.0|2025-12-11|
|Customer Service NLU Model for Virtual Agent Conversations|1.0.5|2026-03-12|
|Record - vertical|23.1.2|2026-10-08|
|ServiceNow Otto for Integration Hub|2.3.2|2026-08-07|
|sn-app-kpi-details|8.0.3|2026-11-05|
|ServiceNow Voice UI components|3.8.0|2026-02-05|
|Policy as Code Engine|3.3.1|2026-09-10|
|ServiceNow Otto Agents for requestor|3.7.9|2026-10-08|
|HR Voice AI Agents|2.4.1|2026-10-08|
|Form data collector|2.3.1|2026-08-07|
|Contract Management Pro MCP Server|1.0.4|2026-09-10|
|Skills Workspace|6.1.0|2025-12-11|
|Data Loss Prevention Incident Response|2.2.2|2026-02-05|
|Health and Safety Components|12.2.2|2026-10-08|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|Roadmap UI Builder Component|22.14.3|2026-10-08|
|Manufacturing Repair Claim Management Advanced|1.3.1|2025-12-11|
|RPA Plugin Bundle|18.0.4|2026-08-07|
|Walk-up Experience for Service Operations Workspace|9.4.2|2026-09-10|
|Recommended Actions - Advanced|12.0.1|2025-12-11|
|CSM - Prime|2.2.3|2026-11-05|
|ITSM Change Admin Experience|1.3.1|2026-10-08|
|Query Orchestrator|1.4.0|2026-10-08|
|Cyber Physical Systems Control Tower Prime|1.0.2|2026-09-10|
|ServiceNow Otto for WDF|2.3.4|2026-08-07|
|Export to PowerPoint|2.3.0|2025-12-11|
|GRC: Compliance UCF|21.1.0|2025-12-11|
|Agent Messaging Component|3.0.17|2026-03-12|
|Recommended Actions - Advanced|12.0.1|2025-12-11|
|ServiceNow Otto for AIRC|23.1.1|2026-10-08|
|Digital Signature API|26.0.0|2024-08-01|
|OTSM Prime|1.0.1|2026-04-09|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|ServiceNow Otto for Sales Automation|1.2.2|2026-10-08|
|Security Incident Response Integration with Zscaler|11.2.3|2026-02-05|
|Order Case Self Service|2.2.0|2026-09-10|
|AI Websearch|4.1.2|2026-10-08|
|ServiceNow Otto for HR Service Delivery \(HRSD\)|13.6.4|2026-10-08|
|Core Business Suite Foundation for Health and Safety|3.3.2|2026-08-07|
|Capacity Management|4.1.0|2025-12-11|
|DEX Desktop Assistant|5.1.1|2026-08-07|
|Redox Inbound Integration|6.0.0|2024-08-01|
|Build Agent Glide Tools|1.0.10|2026-03-12|
|Saba Spoke|1.2.2|2026-06-16|
|Guided Decisions Experience|39.0.2|2025-12-11|
|DevOps Config|5.2.0|2024-11-07|
|Asset Management for mobile|27.0.2|2025-07-31|
|Unified Developer Core|30.1.2|2026-10-08|
|Core Business Suite Foundation|3.3.2|2026-08-07|
|TSOM - Advanced|3.0.5|2026-10-08|
|ServiceNow Otto for Platform|13.2.0|2026-11-05|
|Task Intelligence for Customer Service|25.4.0|2025-12-11|
|Conversational IVR with Amazon Connect|1.6.3|2025-07-31|
|One-time Password Generator|1.1.0|2025-12-11|
|Purchase Order Management|3.0.4|2026-09-10|
|Conversational Integration with Alexa|1.5.5|2024-08-01|
|Data Grid UI Component|26.0.15|2026-11-05|
|Password Reset integration with Okta|1.1.2|2023-04-06|
|sn-attach-article-guidance|32.0.1|2026-09-10|
|ServiceNow Otto for Wrap Up|1.0.4|2026-08-07|
|Career Conversations|3.11.2|2026-08-07|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Health Log Analytics|38.0.17|2025-12-11|
|ServiceNow Otto for Process Mining|4.1.5|2026-09-10|
|IT Service Management for Microsoft 365|2.11.1|2025-12-11|
|HCLS - Prime|3.1.0|2026-09-10|
|ITOM - Advanced|1.1.7|2026-10-08|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Asset Security Posture Management|5.5.1|2025-12-11|
|Asset Management for mobile|27.0.2|2025-07-31|
|Discovery Admin Workspace|1.17.0|2026-06-16|
|HR Service Delivery Advanced Integration with Oracle HCM|1.3.0|2025-12-11|
|Service Request Criteria|3.1.0|2026-06-16|
|ServiceNow Otto for Setup|6.1.1|2026-11-05|
|AI Experience Framework Components for Setup Hub|1.6.0|2026-11-05|
|Conversation Insights|3.2.0|2026-10-08|
|ServiceNow Otto for Operational Sustainability|23.1.2|2026-10-08|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|sn-next-best-action-list|41.0.4|2026-09-10|
|ServiceNow Otto for Sales and Order Management for Telecommunications|5.0.2|2026-10-08|
|Vendor Risk Management integration with EcoVadis|21.1.1|2025-12-11|
|Virtual Agent Topic Recommendations|4.5.9|2026-09-10|
|Workplace Indoor Mapping|1.18.6|2026-07-09|
|Pipeline|30.1.2|2026-10-08|
|ServiceNow Otto for IT Service Management \(ITSM\)|18.1.0|2026-11-05|
|Guidance|45.0.2|2026-09-10|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Playbook Experience|29.7.8|2026-11-05|
|API Insights|2.2.1|2025-12-11|
|AI Specialists for Security Incident Response|1.0.10|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-docintel-iframe|1.0.4|2024-02-01|
|Configurable Workspace for Order Management|16.1.0|2026-09-10|
|Setup Hub Common|6.1.2|2026-11-05|
|Security Incident Response Integration with CrowdStrike Next-Gen SIEM|2.3.1|2025-12-11|
|Core Business Suite Foundation for Finance|3.3.2|2026-08-07|
|ServiceNow Otto for Integrated Risk Management|23.1.1|2026-10-08|
|Service Graph Experience|1.0.2|2026-10-08|
|Financial Services Operations Integration with Mastercard|2.0.0|2025-12-11|
|Core Business Suite For Workplace Service Delivery|3.3.3|2026-08-07|
|HCLS - Advanced|3.2.0|2026-09-10|
|Third-party Risk Management Professional Plus|23.1.0|2026-10-08|
|FSO - Advanced|1.0.0|2026-04-09|
|Fallout management|8.0.0|2026-09-10|
|Telecom Discovery Patterns|1.0.2|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Customer Success Management|6.6.3|2026-07-09|
|Customer Install Base Management|4.10.3|2026-09-10|
|Impact Value Management - App Engine|3.0.1|2026-10-08|
|Personal Lines Servicing|2.5.0|2026-03-12|
|sn-component-workspace-ribbon|30.0.0|2026-03-12|
|Process Mining for external data|29.5.10|2026-10-08|
|Transporter|2.3.29|2026-08-07|
|CMDB Page Templates|3.2.6|2026-06-16|
|Core Business Suite Analytics|3.3.1|2026-08-07|
|IRM Compliance GenAI|23.1.0|2026-10-08|
|Core Business Suite Prime|3.3.2|2026-08-07|
|Threat Intelligence Security Center - Advanced|3.3.1|2026-09-10|
|Notify UI Components for Configurable Workspaces|9.4.2|2026-09-10|
|Legal Request Management|10.3.4|2026-09-10|
|Event Management Core|23.16.0|2026-06-16|
|DevOps Workspace|7.0.0|2026-06-16|
|Third-party Risk Due Diligence|23.0.5|2026-09-10|
|Manufacturing Labor Common|1.3.1|2025-12-11|
|AI Service Graph Connector for Amazon|2.3.4|2026-11-05|
|FSO - Prime|1.0.0|2026-04-09|
|SLO - Foundation|2.0.2|2026-09-10|
|Source-to-Pay Common Architecture|25.0.0|2026-09-10|
|@devsnc/sn-uibtk-props-pane|29.6.6|2026-09-10|
|Service Operations Workspace ITOM Apps|27.0.0|2026-03-12|
|ITSM MCP Server|3.3.4|2026-11-05|
|Service Mapping Plus|1.17.2|2026-01-20|
|Telecommunications, Media and Technology - Prime|1.0.15|2026-10-08|
|AI Agents for CSM - Major Issue Management|1.0.0|2026-11-05|
|@devsnc/sn-uibtk-experience-assistant|29.6.6|2026-09-10|
|Agent Client Collector Framework|7.0.4|2026-09-10|
|Summarization for Order Management|2.2.4|2026-09-10|
|Omnichannel Callback|2.1.1|2026-11-05|
|GRC: Continuous Authorization and Monitoring|21.1.1|2025-12-11|
|App Generation|28.3.12|2026-07-09|
|Microsoft Teams Graph Spoke|4.4.1|2026-02-05|
|Financial Services Business Deposit Operations|3.6.0|2026-03-12|
|RSM - Prime|1.1.1|2026-08-07|
|ServiceNow Otto for Digital End-user Experience \(DEX\)|5.3.0|2026-11-05|
|ServiceNow Otto for Security Incident Response \(SIR\)|6.6.1|2026-10-08|
|@devsnc/behavior-form-intent-translator|29.0.9|2026-03-12|
|@devsnc/sn-uibtk-mcp-event-definitions-config-pane|29.6.6|2026-09-10|
|Conversational Interfaces - Diagnostics|2.2.1|2024-11-07|
|Cloud Integrations Azure|11.0.0|2026-09-10|
|Order Qualification Management|5.2.1|2026-09-10|
|CMDB MCP Server|2.1.0|2026-11-05|
|Service Graph Connector for Observability - AppDynamics|1.6.0|2025-12-11|
|Payment Card|1.5.1|2026-08-07|
|Legal and Contracts Common Utilities|1.2.4|2026-10-08|
|Compatibility Management|6.7.0|2026-09-10|
|Operational Sustainability Management|23.1.0|2026-10-08|
|ServiceNow Otto for Unified Security Exposure Management|5.2.3|2026-08-07|
|Approvals Hub integration with Workday|2.0.1|2025-07-31|
|HCLS - Advanced|3.2.0|2026-09-10|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|Advanced Work Assignment for Source-to-Pay Operations|3.1.1|2025-12-11|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Agentic Usage Overview Dashboard|1.2.0|2026-09-10|
|Coaching|9.9.3|2026-10-08|
|Privacy Management Prime|23.1.0|2026-10-08|
|@devsnc/library-uibtk-caching|29.6.6|2026-09-10|
|ESG Risk Management|21.0.1|2025-12-11|
|Stream Connect Designer|5.0.1|2026-03-12|
|Product Catalog Management Core|20.2.0|2026-10-08|
|Scan Engine|7.0.3|2026-10-08|
|Microsoft Dynamics 365 for Finance and Operations Spoke|2.4.3|2026-01-20|
|HRSD - Advanced|2.3.1|2026-10-08|
|Core Business Suite Analytics|3.3.1|2026-08-07|
|ITSM Process Mining Content Pack|2.0.0|2026-03-12|
|Urjanet ESG integration|21.1.1|2025-12-11|
|API Notification Management|4.0.1|2025-12-11|
|DevOps Data Model|7.0.0|2026-06-16|
|Contract Management Pro|1.6.0|2025-12-11|
|Performance Analytics for Configuration Compliance|1.5.2|2025-12-11|
|Service Operations Workspace Service Reliability Management \(SRM\) Common|7.0.0|2026-06-16|
|Operational Technology Manager|4.1.6|2026-09-10|
|Health and Safety Incident Management PA Content Pack|10.1.2|2026-09-10|
|Order Management Portal|2.1.0|2025-07-31|
|Manufacturing Core|2.3.3|2025-12-11|
|Event Management Connectors|2.18.2|2026-03-12|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Participant Suggestions|2.0.1|2024-08-01|
|ServiceNow Otto for AI Search|18.1.2|2026-10-08|
|Health and Safety Core|13.5.0|2026-10-08|
|App Studio Commons|30.1.1|2026-10-08|
|ServiceNow Otto for Service Quality|2.3.2|2026-10-08|
|AI Desktop Actions|7.0.0|2026-10-08|
|GRC: Business Impact Analysis|12.1.3|2026-10-08|
|Finance and Procurement - Foundation|2.0.0|2026-09-10|
|@devsnc/sn-uibtk-element-properties-configuration-pane|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-events-pane|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-stage-scale-controls|29.6.6|2026-09-10|
|ServiceNow Otto for ICW|1.1.0|2026-08-07|
|@devsnc/sn-uibtk-draggable-list|29.6.6|2026-09-10|
|Legal Mobile|5.6.0|2025-12-11|
|Recommended Actions - Advanced|12.0.1|2025-12-11|
|GRC: Cyber Risk Institute \(CRI\) Profile Accelerator|21.1.0|2025-12-11|
|DevOps Integrations|7.0.0|2026-06-16|
|Flow Designer GenAI|30.1.4|2026-09-10|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|AI Specialists for HR Service Delivery|1.1.1|2026-11-05|
|Customer Discovery Hub|1.2.2|2026-07-09|
|Service Operations Workspace Service Dashboard|27.1.0|2025-12-11|
|External Trigger Builder|1.1.0|2026-03-12|
|AI Metric Engine|2.3.1|2026-11-05|
|Security Operations Palo Alto Networks - WildFire|10.4.0|2025-01-30|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Legal Tracker Spoke|1.0.4|2025-01-30|
|Contract Management Pro - Prime|1.0.23|2026-10-08|
|Manufacturing Labor Common|1.3.1|2025-12-11|
|UI shared library|1.6.2|2026-06-16|
|Document Processor|1.8.6|2026-07-09|
|ITSM Admin Experience Components|3.4.0|2026-10-08|
|Product Configurator|1.0.1|2024-11-07|
|Basic Scoring for Smart Assessments|23.0.3|2026-09-10|
|Microsoft SharePoint File Explorer Connector for Security Incident Response integration|1.3.0|2025-12-11|
|Custom App Record Summarization|30.2.3|2026-10-08|
|Asset Management for mobile|27.0.2|2025-07-31|
|Asset Management for mobile|27.0.2|2025-07-31|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|AI Agents for Workplace Service Delivery|3.3.12|2026-10-08|
|@devsnc/sn-uibtk-formula-builder|29.6.6|2026-09-10|
|ServiceNow Otto for Accounts Payable Operations \(APO\)|9.0.0|2026-09-10|
|Manufacturing Dealer Management|2.3.2|2025-12-11|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|Impact Value Management - Governance, Risk, and Compliance|4.0.1|2026-10-08|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|ServiceNow Otto for Enterprise Architecture \(EA\)|7.6.1|2026-10-08|
|ITSM Advanced Admin Experience|3.4.0|2026-10-08|
|LEAP|4.4.0|2026-10-08|
|Search Configurations for mobile|29.0.7|2025-05-01|
|ServiceNow Studio|30.1.3|2026-10-08|
|HCLS - Foundation|3.1.0|2026-09-10|
|AI Agents for Customer Success Management|2.7.22|2026-10-08|
|GRC Case Management Core|23.0.2|2026-09-10|
|Agent Client Collector for Investigation|9.4.2|2026-09-10|
|POM - Foundation|1.1.2|2026-06-16|
|App Summary|29.4.0|2026-07-09|
|Now Assist for Platform for Requestor|3.1.0|2026-05-05|
|Quote Management for Business Locations|2.0.0|2026-03-12|
|AI Agents for AIOps|1.16.1|2026-11-05|
|Portfolio Planning with PPM, Agile 2.0, and SAFe|4.7.4|2026-10-08|
|ServiceNow Otto for Platform Prime|3.2.0|2026-11-05|
|@servicenow/sn-cb-theme-picker|27.2.29|2025-05-01|
|Healthcare Professional Data Model|1.3.0|2025-12-11|
|Applicant Center|8.0.2|2026-07-09|
|Content Engagement for Employee Center Pro|1.4.1|2026-03-12|
|Talent Development Core|5.5.0|2026-06-16|
|Data Discovery|9.1.0|2026-10-08|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Telecommunications, Media and Technology - Advanced|1.0.13|2026-10-08|
|Cyber Physical Systems Security Advanced|1.0.5|2026-09-10|
|Cyber Physical Systems Control Tower Advanced|1.0.2|2026-09-10|
|POM - Prime|1.3.1|2026-09-10|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Proactive Triggers|3.0.10|2025-12-11|
|telemetry-data-connector|2.1.0|2026-08-07|
|UI Generation|29.2.14|2026-10-08|
|MSIM VTB Task Card|1.0.1|2024-02-01|
|ServiceNow Otto for Platform Advanced|3.2.0|2026-11-05|
|MID Admin Workspace|2.0.1|2026-07-09|
|Cloud Cost Management|11.0.0|2026-09-10|
|Quick filter component|27.2.3|2026-06-16|
|Financial Services Client Lifecycle|3.6.0|2026-03-12|
|Project Workspace|7.7.4|2026-11-05|
|Task SLA cards|26.0.0|2026-03-12|
|Privacy Management Advanced|23.1.0|2026-10-08|
|Security Incident Response - Foundation|1.0.10|2026-09-10|
|ServiceNow Otto for IT Operations Management \(ITOM\)|2.10.0|2026-11-05|
|ServiceNow Otto for Collaborative Work Management \(CWM\)|7.1.0|2026-10-08|
|Autonomous workforce for Strategic Portfolio Management|1.0.1|2026-10-08|
|AI Agents for CSM - Complaint Case|1.5.2|2026-11-05|
|AI Control Tower Core|9.1.2|2026-11-05|
|GRC Shared GenAI|23.1.1|2026-10-08|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|@servicenow/sn-cb-property-navigator|27.2.29|2025-05-01|
|HR Service Delivery for mobile|21.2.9|2025-12-11|
|Now Assist for Employee Center Pro|1.1.9|2025-12-11|
|GRC: Continuous Authorization and Monitoring Workspace|21.1.1|2025-12-11|
|Microsoft Azure DevOps Integration for Agile Development|1.7.0|2025-12-11|
|Task Communications Management UI Components for Configurable Workspaces|9.4.3|2026-09-10|
|Product Catalog Management Portal|2.2.0|2025-12-11|
|Conversational Analytics|9.3.1|2026-09-10|
|Digital Resilience Third-party Information Register|21.1.7|2025-12-11|
|WebRTC Voice|1.0.7|2026-09-10|
|APO - Prime|2.0.0|2026-09-10|
|Incident Communications Management for Service Operations Workspace|9.4.2|2026-09-10|
|Recommendation template|23.0.2|2026-09-10|
|Service Operations Workspace Alert Automation|25.11.1|2026-03-12|
|Assist Order Management AI Agent|2.1.7|2026-11-05|
|sn-actionable-insights|1.2.1|2026-08-07|
|@devsnc/sn-uibtk-script-config-panel|29.6.6|2026-09-10|
|DEX for Zoom|5.0.0|2026-07-09|
|Service Operations Workspace ITSM Admin Center|9.4.2|2026-09-10|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Hardware Asset Management - Prime|1.0.16|2026-10-08|
|Browser Extension for Employee Center|1.1.1|2025-12-11|
|Software Asset Management integration with Salesforce CRM|2.0.1|2025-12-11|
|AI for document designer|23.1.2|2026-10-08|
|Cyber Physical Systems Operations Advanced|1.0.5|2026-09-10|
|Financial Services Document Management|1.3.1|2022-02-03|
|@devsnc/sn-list-selector|26.1.3|2026-03-12|
|Workplace Service Delivery Suite|2.17.2|2025-12-11|
|Technology Prime|1.0.14|2026-10-08|
|Journey designer|7.6.5|2026-08-07|
|Vulnerability Response Integration with Microsoft Threat and Vulnerability Management|2.8.1|2025-12-11|
|Employee Center integration with Zoom|2.0.16|2025-12-11|
|Accounts Payable Invoice Processing|13.2.7|2026-09-10|
|Certificate Inventory and Management|4.5.0|2026-09-10|
|CPQ Configurator|1.4.0|2026-06-16|
|ServiceNow Otto for Virtual Agent|24.0.4|2026-11-05|
|@devsnc/sn-uibtk-modal|29.6.6|2026-09-10|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|Manufacturing Dealer Management|2.3.2|2025-12-11|
|Software Asset Management Guided Experiences|7.0.1|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Telecommunications, Media and Technology - Foundation|1.0.15|2026-10-08|
|Enhanced Features for IRM Enterprise|23.1.0|2026-10-08|
|Tag Governance|1.8.0|2025-12-11|
|Employee Goals|1.4.3|2026-08-07|
|Search Configurations for mobile|29.0.7|2025-05-01|
|GRC: Entity Based Access|21.1.4|2025-12-11|
|Service Level Management Experience for Workspace|9.4.2|2026-09-10|
|Lead Management Data Model|5.0.1|2025-12-11|
|Task activity timeline|25.4.0|2025-12-11|
|Case Playbook for Complaints|9.1.1|2026-07-09|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Task Intelligence Admin Console|5.2.1|2025-12-11|
|Field Service Marketplace|30.0.1|2026-03-12|
|Opportunity Management Application|14.1.12|2026-10-08|
|Advanced Work Assignment for Supplier Lifecycle Operations|10.0.0|2026-09-10|
|News Integration for Supplier Lifecycle Operations|10.0.0|2026-09-10|
|ITSM Enterprise UI Components|3.5.0|2025-12-11|
|ERP Integration Framework|19.0.3|2026-06-16|
|Software Asset Management AI Advanced|2.8.0|2026-11-05|
|Financial Services Remote Tables|1.5.0|2026-03-12|
|ServiceNow IDE|5.1.1|2026-10-08|
|Core Business Suite Advanced for Finance|3.3.2|2026-08-07|
|AI Agents for Discovery|3.2.2|2026-09-10|
|Lead-to-Cash Process Management|2.2.2|2025-12-11|
|ServiceNow Otto for Contract Analysis|1.1.0|2026-10-08|
|Core Business Suite Prime for Finance|3.3.2|2026-08-07|
|Sales Agreement Data Model|8.0.0|2025-12-11|
|Metric data table|22.5.0|2026-08-07|
|Process Mining for Telecommunications|5.0.0|2024-02-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Data registry|23.0.1|2026-09-10|
|Financial Services Operations AI agent collection|4.3.1|2026-08-07|
|Configuration Hub|1.0.11|2026-08-07|
|@devsnc/behavior-list-intent-translator|29.0.9|2026-03-12|
|@devsnc/sn-uibtk-is-hidden-property-input|29.6.6|2026-09-10|
|@servicenow/sn-preset-builder|29.5.10|2026-09-10|
|Employee Readiness Core|1.42.0|2025-12-11|
|Notify Webex Connector|1.4.0|2025-12-11|
|Advanced Promotion Engine|4.2.1|2025-12-11|
|Event Inquiry|1.4.0|2025-07-31|
|Tasks for mobile|27.1.0|2024-11-07|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Technician driven sales with Field Service|29.1.2|2026-03-12|
|Digital Integration Management|1.6.4|2026-08-07|
|Preferred tables|29.1.1|2026-03-12|
|Service Contractor Base|2.0.0|2026-03-12|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Business Continuity Management Advanced|2.1.2|2026-10-08|
|@devsnc/sn-uibtk-transaction-alert|29.6.6|2026-09-10|
|Telecommunication Open APIs|6.0.9|2025-12-11|
|Omnichannel Callback for Customer Service Management|1.5.1|2025-12-11|
|Order Qualification Management|5.2.1|2026-09-10|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Shopping Hub|11.1.1|2026-06-16|
|Common Vendor Core|5.0.2|2026-09-10|
|Mentoring|2.4.3|2026-08-07|
|sn-uxf-formula-parser|29.1.0|2026-03-12|
|Vaccination Status|1.25.0|2025-12-11|
|GRC: Risk Management|23.0.3|2026-09-10|
|Talent profile|7.0.1|2026-07-09|
|Customer Project Management|2.0.0|2026-03-12|
|Security Incident Response Workspace|1.10.1|2026-09-10|
|AI Agents for Employee Experience|2.3.4|2026-08-07|
|Admin Center|6.2.1|2026-08-07|
|Core Business Suite Advanced for Human Resources|3.3.2|2026-08-07|
|Customer Life Cycle Management Self Service|2.1.1|2025-12-11|
|Tasks for mobile|27.1.0|2024-11-07|
|Enterprise Asset Management for Providers|1.0.0|2025-12-11|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Enterprise Architecture - Advanced|1.0.1|2026-06-16|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|ServiceNow Otto for Vault|2.2.2|2026-08-07|
|ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)|9.0.1|2026-09-10|
|@devsnc/sn-uibtk-shelf-pane|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-param-row|29.6.6|2026-09-10|
|AI Agents for Health Log Analytics|2.7.2|2026-10-08|
|@servicenow/sn-cb-commons|27.2.29|2025-05-01|
|@devsnc/uibtk-api|29.6.6|2026-09-10|
|UI Builder|29.6.11|2026-09-10|
|Legal Stock Preclearance|4.9.0|2025-12-11|
|Service Operations Workspace Core|9.4.2|2026-09-10|
|External Legal Service Center|1.2.0|2025-12-11|
|Playbooks for Customer Service Management|6.5.1|2026-06-16|
|Smart Assessment Migration tools|23.0.3|2026-09-10|
|Manufacturing Sales Promotion Management|2.3.4|2025-12-11|
|Manufacturing Recall Claim Management Advanced|1.1.1|2025-12-11|
|OTSM Advanced|1.0.1|2026-04-09|
|Process Mining Content Pack for FSM|1.5.0|2026-03-12|
|Remedial Actions Framework|9.3.3|2026-08-07|
|Service Operations Workspace Express List App|27.0.0|2026-03-12|
|@devsnc/sn-uibtk-site-map|29.6.6|2026-09-10|
|AI Risk and Asset Management for ServiceNow AI|1.7.1|2026-11-05|
|Digital Product Release Data Model|2.6.1|2026-09-10|
|Conversational Integration with Slack|6.1.6|2026-11-05|
|Order Management Portal|2.1.0|2025-07-31|
|Theme Builder|6.1.5|2026-01-22|
|Service Reliability Management|7.0.0|2026-06-16|
|@devsnc/sn-uibtk-style-select|29.6.6|2026-09-10|
|Guided Decisions|38.0.2|2025-12-11|
|Meeting Extensions for Microsoft Teams|1.8.0|2025-12-11|
|Personal Lines Claims|4.4.0|2026-03-12|
|Data Foundation Model|1.13.2|2026-09-10|
|Service Operations Workspace Alert Automation UI|25.11.0|2026-03-12|
|Service Exchange Remote Process Sync Transport|2.3.29|2026-08-07|
|@devsnc/sn-uibtk-icon|29.6.6|2026-09-10|
|McAfee ePO Integration for Security Operations|10.6.0|2025-12-11|
|ServiceNow Otto for Strategic Portfolio Management|9.13.0|2026-11-05|
|@devsnc/behavior-uibtk-supporting-records|29.6.6|2026-09-10|
|Service Operations Workspace Log Analytics|26.5.0|2025-12-11|
|Cloud Storage|6.1.0|2026-03-12|
|@devsnc/sn-uibtk-actionable-list-item|29.6.6|2026-09-10|
|ServiceNow Otto for Enterprise Asset Management|2.0.1|2026-09-10|
|Core Business Suite Foundation for Human Resources|3.3.2|2026-08-07|
|@devsnc/sn-uibtk-test-values-editor|29.6.6|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Usage Insights Funnel|6.1.12|2026-03-12|
|@devsnc/sn-uibtk-editor-header|29.6.6|2026-09-10|
|Context Rule Management|10.8.1|2026-09-10|
|Employee Center Pro|42.0.4|2026-07-09|
|OT Manager Foundation|3.3.3|2026-06-16|
|@devsnc/sn-uibtk-placeholder|29.6.6|2026-09-10|
|Change Management AI Orchestrator|1.0.4|2026-09-10|
|Order Management Portal|2.1.0|2025-07-31|
|Cloud Spend Reports Core|11.0.0|2026-09-10|
|Mobile App Builder|27.11.0|2025-07-31|
|Indoor Mapping Component|1.6.1|2026-06-16|
|AI Agents for ITAM|5.1.0|2026-10-08|
|Security Incident UI Card Component|1.0.5|2026-09-10|
|ServiceNow Otto for Core Business Suite|3.3.2|2026-08-07|
|@devsnc/sn-interaction-builder|29.4.16|2026-09-10|
|Miro Spoke|3.3.1|2025-12-11|
|Guided Decisions Experience|39.0.2|2025-12-11|
|Now Assist for Playbook|28.0.1|2025-12-11|
|Password Reset UI components for Configurable Workspaces|9.4.2|2026-09-10|
|Product Offering Recommendations|1.2.0|2025-12-11|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Private cloud orchestration|1.0.0|2025-12-11|
|Conversational Integration with Microsoft Teams|10.6.4|2026-10-08|
|Smart Assessment Collaboration|22.3.0|2026-06-16|
|Performance Analytics for Vulnerability Response|12.16.1|2025-12-11|
|GRC: Continuous Authorization and Monitoring Advanced|21.1.1|2025-12-11|
|Healthcare Operations Core|2.3.0|2026-03-12|
|Cloud Integrations Core|11.0.0|2026-09-10|
|HRSD - Prime|2.3.1|2026-10-08|
|ITOM Cloud Services Core|4.3.0|2026-08-07|
|Task Plan Template AI Agents|2.0.1|2026-09-10|
|Data Model for SBOM|4.2.1|2025-12-11|
|CSC Content Pack|1.7.0|2025-12-11|
|UI Components of Collaboration for Configurable Workspaces|9.4.2|2026-09-10|
|On Call Scheduling for Service Operations Workspace|9.4.3|2026-09-10|
|ServiceNow Otto for Spoke Generation|2.0.1|2026-08-07|
|ServiceNow Otto for CPQ|1.1.8|2026-09-10|
|Attribute Pack|5.0.0|2025-07-31|
|Operational Technology Vulnerability Response|3.2.7|2026-09-10|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|GRC: Profiles|23.0.7|2026-09-10|
|Third-party Risk Management|23.0.7|2026-09-10|
|Impact Value Management - Strategic Portfolio Management|4.0.3|2026-10-08|
|External Agent Management Util Pack|1.2.0|2025-07-31|
|Microsoft Azure AI Spoke|1.0.3|2025-01-30|
|Order Management Portal|2.1.0|2025-07-31|
|Supplier Common Architecture|12.0.0|2026-09-10|
|sn-component-workspace-ribbon|30.0.0|2026-03-12|
|Order Case Self Service|2.2.0|2026-09-10|
|Document Intelligence|8.0.9|2026-08-07|
|CISO Dashboard|2.0.5|2025-12-11|
|Product Catalog Management Portal|2.2.0|2025-12-11|
|Product Offering Recommendations|1.2.0|2025-12-11|
|Jamf Spoke|1.2.1|2025-12-11|
|@devsnc/sn-uibtk-client-state-config-panel|29.6.6|2026-09-10|
|@devsnc/sn-uibtk-mcp-props-config-pane|29.6.6|2026-09-10|
|Pattern Designer Enhancements|3.9.0|2025-12-11|
|Service Graph Connector for Observability - Datadog|1.4.0|2025-12-11|
|Security Case Management common PAD artefacts|1.1.12|2026-01-20|
|@devsnc/sn-uibtk-loader|29.6.6|2026-09-10|
|Sourcing and Purchasing Automation|11.7.0|2026-09-10|
|Conversational SMS Service Channel|2.0.23|2026-03-12|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Security Incident Response Integration with Palo Alto Networks XSIAM|3.0.2|2026-01-20|
|Asset Management Common|16.0.0|2026-09-10|
|@servicenow/sn-component-builder|29.5.13|2026-09-10|
|Atlassian Jira Integrations Common|2.4.2|2025-12-23|
|Microsoft Teams Communications Spoke|1.5.0|2025-12-11|
|Operational Technology Incident Management|4.1.5|2026-09-10|
|Agent Client Collector for Visibility Content|2.0.4|2026-09-10|
|Unified Security Exposure Management \(USEM\) - Advanced|2.2.3|2026-08-07|
|Manufacturing Dealer Management|2.3.2|2025-12-11|
|Telecommunications Alarm Management Open API|7.0.1|2025-12-11|
|HCLS - Prime|3.1.0|2026-09-10|
|Spend and Savings Management|5.0.5|2026-08-07|
|Document Intelligence for Accounts Payable Operations Content Pack|2.0.0|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Document Intelligence Admin|4.1.0|2025-12-11|
|Finance Case Management|1.5.1|2026-06-16|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Service Operations Workspace Integrations launchpad UI|27.0.0|2026-03-12|
|Insurance Claims Core|3.6.2|2026-08-07|
|CHRO Dashboard|2.0.4|2025-12-11|
|Hiring Connector|7.0.0|2025-12-11|
|GRC: Policy and Compliance Management|23.0.2|2026-09-10|
|Conversational Integration with Google Chat|2.0.4|2025-12-11|
|Strategic Portfolio Management for Telecom Project Templates|2.0.0|2025-12-11|
|Core Business Suite for Health and Safety|3.3.2|2026-08-07|
|Visa Spoke|2.2.2|2025-12-11|
|Core Business Suite Prime for Human Resources|3.3.2|2026-08-07|
|Service Graph Connector for Microsoft Excel|4.1.5|2026-09-10|
|Manufacturing Sales Promotion Management Advanced|1.3.1|2025-12-11|
|Tasks for mobile|27.1.0|2024-11-07|
|Formula Builder|29.1.1|2026-03-12|
|Hiring Connector|7.0.0|2025-12-11|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|CRM Outlook Add-in|1.2.1|2026-09-10|
|Approvals Hub integration with Workday|2.0.1|2025-07-31|
|Claim Common|2.3.3|2025-12-11|
|Financial Services Treasury Operations|3.6.0|2026-03-12|
|Performance Analytics Content Pack for Healthcare CDM|4.0.0|2024-05-09|
|Order Management Portal|2.1.0|2025-07-31|
|GRC: Crisis Map|12.1.1|2026-10-08|
|Order Management Portal|2.1.0|2025-07-31|
|ServiceNow Otto for Security Incident Response Integration Toolkit|1.2.5|2026-08-07|
|OT Asset Management Advanced|2.0.1|2026-09-10|
|Contract Workspace|1.7.2|2025-12-11|
|sn-guided-action-experience|39.0.1|2025-12-11|
|Rapid7 Integration for Security Operations|13.16.4|2025-12-11|
|Accounts Payable Operations integration with Document Intelligence|13.2.5|2026-09-10|
|Manufacturing Sales Promotion Management Advanced|1.3.1|2025-12-11|
|Opportunity Management Data Model|14.2.12|2026-10-08|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Invoice Self-Service|1.5.0|2026-09-10|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|GRC: Advanced Risk|23.1.2|2026-10-08|
|Timeline component|29.0.0|2026-03-12|
|Field Service Management Intelligent Task Recommendations|29.0.6|2026-03-12|
|Order Operations Case Management|3.1.3|2026-09-10|
|Vault Console|2.2.9|2026-08-07|
|Operational Technology Hardware Vulnerability Assessment|4.1.6|2026-09-10|
|Workplace Space Management|1.20.13|2026-08-07|
|Order Case Self Service|2.2.0|2026-09-10|
|Legal Simple Privacy|1.2.5|2025-12-11|
|Firewall Audits and Reporting|1.8.0|2025-12-11|
|Omni-Experience Standard Feature Set|9.2.0|2026-11-05|
|CSM Account Hierarchy|30.0.3|2026-03-12|
|Healthcare Computerized Maintenance Management System|7.0.0|2024-05-09|
|Invoice Self-Service|1.5.0|2026-09-10|
|Idea Manager Dashboard|2.2.0|2025-12-11|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|ISA Equipment Model|4.1.1|2026-09-10|
|Value Engine|8.0.1|2026-11-05|
|Next Experience All Menu Editing|29.6.9|2026-09-10|
|sn-hr-casecard|1.3.2|2025-12-11|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Service Graph Connector for Microsoft SCCM|3.8.0|2025-12-11|
|Threat Intelligence Security Center for Security Operations|4.8.1|2026-09-10|
|ServiceNow Voice for ITSM|4.1.1|2025-12-11|
|ISA Equipment Model|4.1.1|2026-09-10|
|GRC: Advanced Risk Assessment|23.0.3|2026-09-10|
|sn-reusable-impact-framework|22.3.2|2026-06-16|
|DLP Incident Response integration with Symantec|1.3.1|2026-01-20|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Order Management|18.3.3|2026-09-10|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Legal Counsel Center|2.4.0|2026-08-07|
|Contract Management Pro for Legal Service Delivery|3.0.2|2025-12-11|
|Workday ESG integration|21.1.1|2025-12-11|
|Manufacturing Labor Common|1.3.1|2025-12-11|
|Service Graph Connector for Microsoft Azure|1.15.0|2025-12-11|
|Third-party Risk Management Prime|23.1.0|2026-11-05|
|Manufacturing Recall Claim Management Advanced|1.1.1|2025-12-11|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Agile Integrations Common|1.4.0|2025-12-11|
|Client Software Distribution 2.0|1.4.0|2025-12-11|
|Data Collection for Oracle Global Licensing and Advisory Services|1.11.0|2025-12-11|
|Cornerstone Spoke|1.6.0|2026-07-09|
|Order Operations Case Management|3.1.3|2026-09-10|
|Task Intelligence for ITSM|8.2.1|2025-12-11|
|Export to PowerPoint for Strategic Portfolio Management|1.4.2|2025-12-11|
|HR Service Delivery Integration with Cornerstone OnDemand|1.2.0|2025-12-11|
|GRC: Risk Heatmap|22.3.2|2026-06-16|
|Product and pricing rules|9.0.0|2025-12-11|
|Password Reset for Service Operations Workspace|9.4.2|2026-09-10|
|Service Operations Workspace ITSM Advanced Applications|9.4.2|2026-09-10|
|Order Management Portal|2.1.0|2025-07-31|
|Product Conditions Core|4.6.9|2026-09-10|
|Order Management Portal|2.1.0|2025-07-31|
|ServiceNow Otto for Legal Service Delivery|1.9.7|2026-09-10|
|AI Search for Customer Portals|1.1.0|2025-12-11|
|Release Timeline Component|1.4.0|2025-12-11|
|Rich Text Editor Component for Security Operations|2.0.1|2026-06-16|
|Claim Common|2.3.3|2025-12-11|
|Craft.co Integration for Supplier Lifecycle Operations|9.0.0|2026-09-10|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Software Asset Management AI Prime|2.8.0|2026-11-05|
|Healthcare and Life Sciences Service Management Core|11.3.0|2026-03-12|
|Alert Rules Management|18.15.9|2026-06-16|
|Digital Experience Feedback Survey|5.0.0|2026-07-09|
|Digital Experience Score|5.1.1|2026-08-07|
|Vonage Spoke|1.2.0|2025-12-11|
|Digital Experience Score|5.1.1|2026-08-07|
|Kanban Components|1.2.0|2026-03-12|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Workplace Service Delivery Professional|1.4.0|2025-12-11|
|Vulnerability Response Integration with Black Duck|1.1.1|2025-12-11|
|Kubernetes Visibility Agent|3.13.0|2025-12-11|
|Impact Value Management - Customer Service Management|3.0.4|2026-10-08|
|Commercial Lines Servicing|2.5.0|2026-03-12|
|PSDS - Advanced|1.0.1|2026-04-09|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|IntegrationHub ETL|3.3.6|2025-12-11|
|Inventory Number Management|5.0.0|2025-07-31|
|Workplace Service Delivery Enterprise|1.6.0|2025-12-11|
|Hiring tab|8.0.1|2026-07-09|
|Unified Content Management|23.0.5|2026-09-10|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|ServiceNow Otto for Smart Assessment Engine|23.1.1|2026-10-08|
|Advanced Work Assignment for CSM|1.0.4|2026-03-12|
|Order Management Portal|2.1.0|2025-07-31|
|Invoice Case Self-Service|1.7.0|2026-09-10|
|Enterprise Modeling and Visualization|6.2.2|2026-06-16|
|Workplace Services Kiosk|1.5.2|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|RSM - Foundation|1.1.1|2026-08-07|
|Skills foundation|10.1.0|2026-06-16|
|ITOM Telemetry Ingest|1.0.0|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|GRC: SIG Questionnaire Integration|21.1.0|2025-12-11|
|Service Operations Workspace Link View|27.0.0|2026-03-12|
|Document Template Integration with AdobeSign|1.7.0|2025-12-11|
|Major Incident Management for Service Operations Workspace|9.4.2|2026-09-10|
|Service Graph Connector for NOKIA Altiplano|1.2.1|2025-12-11|
|Triggers|29.0.2|2026-03-12|
|Technology Portfolio Management|1.10.0|2026-06-16|
|App Best Practices Shared|29.2.0|2026-06-16|
|Contractor Service Center|1.0.7|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Public Sector Digital Services Core|15.0.6|2026-09-10|
|Interaction Management for Service Operations Workspace|9.4.2|2026-09-10|
|Change Management for Service Operations Workspace|9.4.2|2026-09-10|
|sn-reusable-impact-framework|22.3.2|2026-06-16|
|Security Integration Framework|13.13.0|2026-07-09|
|HR Service Delivery Integration with Workday|3.4.11|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Telecom Core|6.6.2|2026-07-09|
|GRC: Vendor Portal|23.0.5|2026-09-10|
|Source-to-Pay Integration Framework|14.0.2|2026-06-16|
|Manufacturing Repair Claim Management Advanced|1.3.1|2025-12-11|
|Microsoft Azure OEM Translator Service Spoke|4.0.2|2025-07-10|
|Financial Services Document Management|1.3.1|2022-02-03|
|Dynamic Related Records for Configurable Workspace|25.7.0|2026-06-16|
|Sitemap Generator|1.2.0|2025-07-31|
|Guidewire Spoke|1.3.0|2026-03-12|
|Asset Management for mobile|27.0.2|2025-07-31|
|Tasks for mobile|27.1.0|2024-11-07|
|DEX Content Playbook|5.2.2|2026-09-10|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|Interview management|4.0.2|2026-07-09|
|Finance Operations Workspace|1.5.1|2026-06-16|
|Product Catalog Management Portal|2.2.0|2025-12-11|
|Procurement for Field Service|3.0.0|2026-03-12|
|Dashboard and visualization export|1.4.1|2026-09-10|
|DEX Application and Device Health|5.2.3|2026-09-10|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|ITOM Infra Services Workspace|2.0.3|2026-07-09|
|Commercial Lines Claims|4.4.0|2026-03-12|
|Skill Rule|1.0.3|2026-03-12|
|Security Incident Response - Advanced|1.0.10|2026-09-10|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Hardware Asset Management|16.0.1|2026-09-10|
|Security Incident Response integration with Proofpoint|1.1.0|2025-12-11|
|Service Graph Connector for NOKIA NSP|1.2.1|2025-12-11|
|AWH for AI Control Tower|4.0.4|2026-11-05|
|Cloud Integrations AWS|11.0.0|2026-09-10|
|Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)|2.0.2|2024-11-07|
|Localization Workspace|1.0.6|2025-05-01|
|Value stream artifacts|2.3.0|2026-06-16|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Operational Technology Hardware Vulnerability Assessment|4.1.6|2026-09-10|
|Service Graph Connector for Microsoft Excel|4.1.5|2026-09-10|
|Operational Technology Incident Management|4.1.5|2026-09-10|
|Telecom Service Operations Core|1.2.1|2025-12-11|
|Industrial Core|4.1.6|2026-09-10|
|AI agents and skills for Quote Management|3.0.1|2026-07-09|
|Service Operations Workspace Alert Automation|25.11.1|2026-03-12|
|SPM Enterprise-Wide Deployment|1.1.0|2026-10-08|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Product Catalog Management Portal|2.2.0|2025-12-11|
|Product Offering Recommendations|1.2.0|2025-12-11|
|Operational Technology Health|4.1.2|2026-08-13|
|Operational Technology Change Management|4.1.4|2026-08-13|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|AI Troubleshooting|4.1.7|2026-11-05|
|AI sales activity association|1.2.1|2026-09-10|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|SPM Planning Attributes Core|1.19.2|2026-11-05|
|Usage Insights Query Builder Core|6.4.2|2026-09-10|
|AICT UI Application|5.0.10|2026-11-05|
|Software Asset Management|4.1.8|2026-10-08|
|ITAM common hub|1.1.0|2025-12-11|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Opportunity Management for Business Locations|2.0.0|2026-03-12|
|Field Service Manager Workforce|1.1.0|2026-04-09|
|ServiceNow Otto for Threat Intelligence Security Center|2.6.1|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|AI Search RAG|7.0.3|2026-09-10|
|IT Discovery for OT Networks|2.0.5|2025-05-01|
|Field Service Advanced Capacity and Reservations Management|30.0.3|2026-03-12|
|Supplier Collaboration Portal|12.0.0|2026-09-10|
|Strategic Portfolio Management for Telecom Project Templates|2.0.0|2025-12-11|
|Healthcare and Life Sciences Service Management Core|11.3.0|2026-03-12|
|Care Team Portal|2.2.0|2026-03-12|
|Hardware Asset Management - Advanced|1.0.16|2026-10-08|
|Proactive Service Experience Workflows|8.6.2|2026-07-09|
|GRC: Vendor Risk Management Workspace|23.0.5|2026-09-10|
|sn-smart-assessment-designer|23.0.5|2026-09-10|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Threat and alert data feeds for Crisis Management|12.1.1|2026-10-08|
|Conversational Integration with WhatsApp \(powered by Twilio\)|2.0.11|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Task activity timeline|25.4.0|2025-12-11|
|Learning Core|9.10.0|2026-06-16|
|Order Management Portal|2.1.0|2025-07-31|
|Cloud Cost Management AWS|11.0.0|2026-09-10|
|SOW Funnel Highchart Component|28.3.1|2026-03-12|
|Outsourced Customer Service|2.1.2|2026-03-12|
|Shared Library for Talent Development|2.5.0|2026-06-16|
|Cloud Spend Reports Azure|11.0.0|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Voice Controls Simulator Tool|1.1.0|2025-12-11|
|Customer Contracts and Entitlements|15.0.1|2026-09-10|
|Smart Assessment Collaboration|22.3.0|2026-06-16|
|ServiceNow Otto Conversational Data Collection|10.2.41|2026-11-05|
|Manufacturing Recall Claim Management|1.3.3|2025-12-11|
|Financial Services Business Lifecycle|3.6.0|2026-03-12|
|Integrated Risk Management Prime|23.1.1|2026-10-08|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Performance Analytics - Content Pack - Guided Tours|1.4.0|2026-03-12|
|Intelligent Task Recommendations|29.0.7|2026-03-12|
|Action Status Automation|2.0.0|2026-03-12|
|Customer Service with Service Management|2.0.1|2026-03-12|
|Task Quality Review Management|29.1.1|2026-03-12|
|Knowledge Graph Affinity Signals|1.0.1|2026-09-10|
|Proactive Customer Service Operations|25.0.1|2026-03-12|
|SPM Team Member|1.0.0|2026-04-09|
|WSD - Prime|1.0.2|2026-06-16|
|Customer Service Document Template|2.0.0|2026-03-12|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Customer Success Advanced|2.4.10|2026-07-09|
|Cloud Security Posture Management|2.5.0|2024-02-01|
|Financial Services Operations Integration with FRISS|1.3.0|2026-03-12|
|Digital Signature API|26.0.0|2024-08-01|
|ServiceNow Otto for Hardware Asset Management|5.1.0|2026-10-08|
|Planned Maintenance Management|2.14.0|2026-06-16|
|Task activity timeline|25.4.0|2025-12-11|
|Financial Services Document Management|1.3.1|2022-02-03|
|Manufacturing Sales Promotion Management Advanced|1.3.1|2025-12-11|
|Manufacturing Core|2.3.3|2025-12-11|
|Configure, Price an Quote for Telecommunications - Foundation|1.0.1|2026-04-09|
|NLU Workbench - Advanced Features|7.0.22|2025-07-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|AI Risk and Compliance Integration with Control Tower|23.2.1|2026-11-05|
|Threat Intelligence|13.4.4|2026-02-05|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Service Level Objective Management for Service Operations Workspace|2.0.0|2026-06-16|
|Aleph Alpha Spoke|1.0.2|2025-01-30|
|IBM watsonx Spoke|1.0.4|2025-01-30|
|Microsoft Office add-in|22.3.0|2026-06-16|
|PSDS - Prime|1.0.1|2026-04-09|
|Individual Life Claims|1.4.0|2026-03-12|
|Zero Copy Connector for ERP|10.0.9|2026-05-05|
|Manufacturing Repair Claim Management|1.3.3|2025-12-11|
|Financials Core|6.2.15|2026-10-08|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|sn-csm-custom-activity-tile|4.3.1|2026-03-12|
|User Experience Redirection|1.0.1|2026-03-12|
|Recommended Actions for OTSM|3.1.0|2026-03-12|
|@devsnc/sn-customer-information|25.2.0|2026-03-12|
|Customer Service Case Action Status|2.0.2|2026-06-16|
|ITSM Common Catalog Content|3.1.0|2026-07-09|
|sn-itom-ui-internal|27.1.1|2025-12-11|
|Enterprise Asset Management for Healthcare|2.0.0|2026-09-10|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|GRC: Risk Shared Common Components|23.0.5|2026-09-10|
|Impact Value Management - Security Operations|4.0.4|2026-10-08|
|GRC: Audit Management|22.0.1|2026-03-12|
|ServiceNow Otto for Third-Party Risk Management|23.1.1|2026-10-08|
|Notifications for Employee Center|2.2.0|2026-07-09|
|Financial Services Document Management|1.3.1|2022-02-03|
|Impact Value Management - IT Operations Management|4.0.3|2026-10-08|
|Impact Value Management - IT Asset Management|2.0.2|2026-10-08|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Catalog Conversational Coverage|6.2.1|2026-09-10|
|ServiceNow ITOM/OT SU Licensing|3.13.1|2026-07-09|
|Task activity timeline|25.4.0|2025-12-11|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|Impact Value Management - SAM|3.0.1|2025-12-11|
|Configure, Price an Quote for Technology Provider - Foundation|1.0.2|2026-04-09|
|360 degree relationship visualization|22.3.0|2026-06-16|
|Product Offering Recommendations|1.2.0|2025-12-11|
|Supplier Case Management|12.0.0|2026-09-10|
|CRM API Core|7.4.1|2026-09-10|
|File Explorer for Security Incident Response|1.3.0|2025-12-11|
|ServiceNow Otto for Opportunity Management|1.2.4|2026-10-08|
|Case Management for Invoice Operations|2.1.0|2026-09-10|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Skills Industry Data|2.2.0|2026-06-16|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Resource Management Workspace|5.11.3|2026-11-05|
|Human Resources: Service Portal|44.4.2|2026-11-05|
|Insurance claims|1.2.2|2026-03-12|
|Event Inquiry|1.4.0|2025-07-31|
|Commercial Lines Underwriting|2.5.0|2026-03-12|
|Performance Analytics Content Pack for FSO|1.12.1|2026-03-12|
|Group Life Underwriting|2.5.0|2026-03-12|
|Financial Services Credit Operations|3.7.0|2026-03-12|
|Financial Services Personal Loan Operations|3.6.0|2026-03-12|
|GRC Change Management Core|23.0.3|2026-09-10|
|Service Operations Workspace UI Components|27.0.5|2026-03-12|
|Sales and Order Management Mobile Common|29.1.2|2026-03-12|
|DocIntel Vision AI Agent|2.0.1|2026-06-16|
|Process Mining Content Pack for CSM|23.2.0|2025-07-31|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Business Continuity Management Foundation|2.1.3|2026-10-08|
|Hiring Core|5.4.1|2026-07-09|
|Content library portal|4.1.1|2026-07-09|
|Dispute Rules Content Pack for Nacha|1.0.0|2025-12-11|
|FSO Process Mining Content Pack|1.8.2|2025-07-31|
|Recommended Actions for ITSM|3.4.1|2026-08-07|
|Career Assessment|3.3.0|2026-06-16|
|DEX for Microsoft 365|4.3.0|2026-06-16|
|sn-app-par-coreui-migration-legacy-widget|4.0.3|2026-03-12|
|Impact Value Management - Enterprise Architecture|3.0.1|2026-10-08|
|Financial Services Business Loan Operations|3.6.0|2026-03-12|
|Individual Life Underwriting|2.5.0|2026-03-12|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Field Service Contractor Management|30.0.2|2026-03-12|
|FSO - Advanced|1.0.0|2026-04-09|
|AI Asset Management|6.3.4|2026-11-05|
|Intelligent Servicing for Fraud|2.6.0|2026-03-12|
|AI Authoring for Catalog Builder|8.0.3|2026-09-10|
|Workspace App Shell|29.1.1|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Decision Table Builder|29.1.6|2026-04-09|
|Service Operations Workspace Metric Explorer|27.0.0|2026-03-12|
|Whats New Framework Core|1.3.1|2026-03-12|
|Threat Intelligence Support Common|13.8.0|2026-09-10|
|Service Operations Workspace Alert Mngmt|27.0.2|2026-03-12|
|Financial Services Personal Deposit Operations|3.6.0|2026-03-12|
|Financial Services Document Management|1.3.1|2022-02-03|
|App Shell Utils|29.0.0|2026-03-12|
|DCNAM - Advanced|2.3.0|2026-09-10|
|ITAM Health Check application|3.0.5|2026-03-12|
|Field Service with Service Locations support|30.0.3|2026-03-12|
|Application Common Configuration|29.0.8|2026-03-12|
|ServiceNow Otto for Error Framework|1.2.0|2026-09-10|
|ITOM AIOPS Config Center|27.2.3|2026-03-12|
|Service Operations Workspace Alert Automation API|25.11.0|2026-03-12|
|Service Exchange Health|2.3.29|2026-08-07|
|Security Case Management common workspace components|2.1.3|2026-09-10|
|Service Operations Workspace Express List|27.0.8|2026-03-12|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Performance Analytics - Portal Analytics|29.1.1|2025-05-01|
|Conversational Studio|13.0.4|2026-10-08|
|Mobile Publishing|24.0.0|2025-12-11|
|@devsnc/sn-help-setup|29.0.0|2026-03-12|
|Performance Analytics - Content Engagement Analytics|30.0.4|2025-01-30|
|Sales Territory Management|2.0.0|2026-03-12|
|Workspace navigation and experience demo|27.1.1|2026-03-12|
|Mobile Card Builder|26.12.0|2025-07-31|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Record Related Items Connected|2.2.0|2025-12-11|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Hardware Asset Management for DaaS|12.1.1|2026-03-12|
|sn-timer|2.0.1|2026-03-12|
|Risk Assessments for Supplier Lifecycle Operations|8.0.1|2026-09-10|
|RSM - Advanced|1.1.1|2026-08-07|
|Usage Insights Funnel Core|6.4.2|2026-09-10|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Mobile SDK|2.2.0|2025-03-12|
|Automation Center|15.1.1|2026-08-07|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|Conversational Integration with LINE|2.0.7|2025-01-30|
|FRISS Spoke|1.1.1|2026-03-12|
|Conversational Analytics UI Builder Components|3.0.5|2025-05-01|
|CSM Extension for Proxy Contacts|2.0.0|2026-03-12|
|sn-ui-builder-templates|25.0.4|2024-02-01|
|sn-4q-bubble|23.2.3|2026-06-16|
|Service Exchange Base|2.3.29|2026-08-07|
|Strategic Portfolio Management - Advanced|1.3.2|2026-11-05|
|Financial Services Operations Integration with Jack Henry jXchange|1.2.0|2025-07-31|
|Search Configurations for mobile|29.0.7|2025-05-01|
|Enterprise Data Transform|1.0.3|2026-11-05|
|sn-component-account-hierarchy|29.0.7|2026-03-12|
|Document Templates|29.0.1|2026-07-09|
|Agency Support Model|4.0.1|2026-09-10|
|Product Catalog Management Portal|2.2.0|2025-12-11|
|Test Generation|4.0.11|2025-12-11|
|Order Management Portal|2.1.0|2025-07-31|
|Financial Services Document Management|1.3.1|2022-02-03|
|Field Service Management Virtual Conferencing Integration|30.0.0|2026-03-12|
|sn-component-workspace-shn|29.0.7|2026-03-12|
|Google Calendar Spoke|2.6.0|2025-09-10|
|Manager Hub|4.9.1|2026-06-16|
|Security Support Common|30.6.5|2026-09-10|
|Payment framework for conversational channels|1.1.0|2026-03-12|
|CSM Account Hierarchy|30.0.3|2026-03-12|
|Special Handling Instruction|26.0.3|2026-05-05|
|Resolution Shaper|29.0.10|2026-03-12|
|RPA Hub|18.1.2|2026-08-07|
|Common Service Delivery|15.0.0|2026-09-10|
|sn-component-workspace-shn|29.0.7|2026-03-12|
|GRC: Crisis Management|12.1.2|2026-10-08|
|Supplier Relationship and Performance Management|11.0.0|2026-09-10|
|Event Inquiry|1.4.0|2025-07-31|
|Financial Services Operations Integration with Guidewire|1.0.1|2024-05-09|
|Supplier Operations|8.0.0|2026-09-10|
|Supplier Payment Optimization|7.0.0|2026-09-10|
|Approvals Hub integration with Workday|2.0.1|2025-07-31|
|Service Catalog for mobile|29.0.7|2025-05-01|
|Enterprise Modeling Common|3.8.0|2026-06-16|
|Service Exchange for Consumers|2.3.29|2026-08-07|
|Search Configurations for mobile|29.0.7|2025-05-01|
|App AutoUpgrade Client|1.0.0|2026-07-09|
|ServiceNow Otto for Retail Service Management|1.6.0|2026-09-10|
|Azure Active Directory User Mapping|1.13.0|2026-07-09|
|Customer Request for Quote Data Model|1.0.0|2025-12-11|
|Now Assist for Prompt Assistance|6.1.5|2026-10-08|
|AI Agents for Retail Service Management|1.6.0|2026-09-10|
|Chat Summarization for Virtual Agent|1.12.10|2026-11-05|
|Health and Safety Contractor Management|5.3.1|2026-08-07|
|Usage Insights Request Manager|6.4.2|2026-09-10|
|sn-quick-filter-popover|24.3.1|2026-05-05|
|Health and Safety Risk Management|9.3.1|2026-08-07|
|Microsoft Azure OpenAI Generative AI Spoke|3.13.0|2026-10-08|
|Event Inquiry|1.4.0|2025-07-31|
|FSM Scheduling AI Agent Collection|2.0.4|2026-09-10|
|Workplace Case Management|1.28.8|2026-07-09|
|FSO - Prime|1.0.0|2026-04-09|
|Product Inventory Advanced|14.3.3|2026-09-10|
|Impact Value Management - HAM|3.0.1|2025-12-11|
|Data Context Engine|3.3.2|2026-06-16|
|Care Team Mobile|1.2.0|2026-03-12|
|Portfolio Planning|8.20.0|2026-11-05|
|ServiceNow Otto for Conversational Spokes|1.1.2|2026-08-07|
|ServiceNow Otto for Setup Core|5.1.1|2026-11-05|
|Workplace Lease Administration|1.8.5|2026-07-09|
|Technology Core|3.8.4|2026-06-16|
|Order Management Portal|2.1.0|2025-07-31|
|Usage Insights Commons|6.4.2|2026-09-10|
|Usage Insights Pages|6.4.2|2026-09-10|
|Usage Insights Query Builder|6.4.2|2026-09-10|
|Application Intake|29.2.1|2026-06-16|
|Asset Management for mobile|27.0.2|2025-07-31|
|Sustainable IT|21.1.0|2025-12-11|
|Quote Management Application|9.1.0|2025-12-11|
|Obligation Management|1.5.5|2025-12-11|
|Mastercard Spoke|4.0.1|2025-12-11|
|Diagram Builder|30.0.0|2026-05-05|
|Sales Forecasting|2.0.1|2025-12-11|
|Financial Services Operations Integration with Socure|1.2.0|2026-03-12|
|Product Catalog Management Portal|2.2.0|2025-12-11|

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/release-notes/available-versions.md)

