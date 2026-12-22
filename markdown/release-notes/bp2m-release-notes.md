---
title: Brazil Patch 2m
description: The Brazil Patch 2m release contains important problem fixes and updates to compatible ServiceNow Store applications.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/release-notes/bp2m-release-notes.html
release: brazil
topic_type: reference
last_updated: "2026-11-20"
reading_time_minutes: 223
breadcrumb: [Patches and hotfixes]
---

# Brazil Patch 2m

The Brazil Patch 2m release contains important problem fixes and updates to compatible ServiceNow Store applications.

-   **Brazil Patch 2m was released on November 20, 2026.**
    -   Build date: 11-18-2026\_1514
    -   Build tag: glide-brazil-08-25-2026\_\_patch2m-11-05-2026

## Monthly "m" releases

Monthly "m" releases are now available for your ServiceNow AI Platform® instances. These releases, which are identified by an "m" in the release name, contain everything from the base family patches, the latest version of all AI applications, and those apps' supporting non-AI application dependencies.

For a downloadable, sortable version of the fixed problems in the Brazil Patch 2 release, click [here](https://downloads.docs.servicenow.com/enus/brazil/rn/patches/PRBs-B02.00.xlsx).

Brazil Patch 2 includes 348 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-bp2.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Brazil Patch 2m includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Brazil Patch 2m, refer to [KB3234986](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3234986).

## Changes in Brazil Patch 2

-   **[Available system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/r_AvailableSystemProperties.md)**

    Used to enhance cross-scope access controls for the**getRefRecord\(\)** JavaScript API method to ensure authorization rules are followed consistently when retrieving information from other another application scope via the JavaScript method **getRefRecord\(\)**

    glide.sys.fencing.restricted\_caller\_access.invalidation\_mode: Controls how the system invalidates Restricted Caller Access records when a source code record, such as a script include, in a cross-scope access table is committed in an update set. For more information about RCA privileges, see [Restricted caller access privilege settings](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/restricted-caller-access-privilege.md)

-   **[High-churn field detection](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/high-churn-field-detection-ais.md)**

    Some indexed source fields change so frequently that repeatedly reindexing them adds load to AI Search without adding search value. AI Search automatically identifies these high-churn fields and lets an admin decide whether to continue indexing them or to exclude them from the index going forward.

-   **[List of AI Search Datasource Churn Audit fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/churn-audit-fields-ais.md)**

    Field descriptions for the AI Search Datasource Churn Audit table, which lists fields that AI Search has flagged as high-churn.

-   **[Review high-churn field audit results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/review-churn-audit-results-ais.md)**

    Review fields that AI Search flagged as high-churn and decide whether to keep indexing them or exclude them from the index.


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

MID Server

 PRB2012665

 [KB2953193](https://hi.service-now.com/kb_view.do?sysparm_article=KB2953193)

</td><td>

MID Server upgrades fail because the MID.max.extract .file.size property default is too low

</td><td>

The MID Server property MID.max.extract .file.size property default of 500MB is too low for MID Server upgrades. Upgrades fail at the download/extract stage with the following errors, after the MID-core zip file has been successfully downloaded: '...Exceeds the maximum size \(500000000\). Unable to download package The size of uncompressed files is too big or too many entries in the zip file'. This fails before the MID Server is shut down, avoiding outages, but causes repeated failed upgrades, and the risks of running with an instance vs MID Server incompatibility, that generally has been known to break some features and cause data loss.

</td><td>

Refer to the listed KB article for details.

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

Service Catalog

 PRB2089751

 [KB3159281](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159281)

</td><td>

Catalog client scripts and UI policies are blocked on requested item \(RITM\)/sc\_task forms for users who can read the record

</td><td>

The resolver throws 'User doesn't have access to the item' and returns no catalog client scripts / UI policies, so none execute on the RITM/sc\_task form, even though the user can fully read the record. Users expect catalog client scripts and UI policies load and execute for any user who has read access to the RITM / sc\_task record. The catalog item User-Criteria entitlement \(canView\) should only gate the catalog ordering context \(sc\_cat\_item / sc\_cart\_item\), not fulfillment records.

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

Access Analysis Instrumentation API

 PRB2139535

</td><td>

The core sn\_acl\_ai\_agents 1.0.4 depends on sn\_genai\_platform 13.x, which installs the AI app stack and causes ~375 zboot errors

</td><td>

The BP2m zboot has 375 error lines, while previous releases have 19 to 22 errors.

</td><td>

1.  Run the BP2m \(brazil-patch2m\) zboot / DB-dump build \(run on 2026-11-08\).
2.  Ensure the localhost log 'sn\_acl\_ai\_agents 1.0.4' is loaded as CORE \(BP2m-LocalHost\_logs.txt lines 876759-878242\) and registers a dependency on sn\_genai\_platform:13.0.0.
3.  Ensure sn\_genai\_platform 13.2.0 is auto-installed with its AI dependency tree. In this scenario, there are ~120 extra AI apps compared to previous releases.

 Observe that the zboot error file has ~375 error lines.

</td></tr><tr><td>

Activity Stream

 PRB2073311

</td><td>

Build backend graphQL endpoint for List Activity

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Activity Stream

 PRB2073313

</td><td>

Provide supplemental data for returned records on the new back-end for list activity

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Activity Stream

 PRB2080954

</td><td>

The statement 'on behalf of AI' incorrectly displays 'AI' and not the user

</td><td>

This was introduced when Audit &amp; Logging changed the attribution model for AI-generated changes. The AuditGroup **Who** field was changed to reflect the identity of the AI agent making a change when generating history sets.

</td><td>

 

</td></tr><tr><td>

Advanced Work Assignment

 PRB2070097

</td><td>

AWA document re-evaluation job queries archive table \(ar\_incident\) directly by sys\_id

</td><td>

Some awa\_work\_item records have document\_table = 'ar\_incident' \(the archive table\), so the job ends up running the same live-table-style, filtered, batched query directly against the archive table.

</td><td>

1.  Query awa\_work\_item where document\_table = 'ar\_incident' — records exist.
2.  Let the daily 'AWA - Trigger Document Re-evaluation For Queued/Pending Accept Work Items' job run \(or trigger it manually\).

 Observe that it queries ar\_incident directly for those work items' sys\_ids, with the channel's business conditions \(assigned\_to IS NULL, state IN \(...\)\).

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2121332

</td><td>

Update the Karuna-glide managed app version in base instance apps

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2087032

</td><td>

Incorporate new fields in AIS logging following the changes in AIS backend with new feature explain methods

</td><td>

After an Australia patch upgrade, search doesn't work from the Service Portal page.

</td><td>

 

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2095865

</td><td>

AIS deleteSingleRecord's unconditional attachment deleteByQuery blocks the event processor, causing queue backlog and auto-shutoff

</td><td>

AIS indexing was auto-paused because the update event queue backlog grew past 1M due to Ingest​Service.​delete​Single​Record stalling the AIS event processor. During this pause window, updated cases and records were not searchable until the backlog drained and indexing resumed.

</td><td>

1.  Open an instance with AIS/glide-ais.
2.  Configure a datasource/table pair where AIS responds slowly to deleteByQuery \(for example, a very large index or 100M+ docs\) or is intermittently unavailable.

Observe that it triggers the exponential-backoff retry path.

3.  Trigger a sustained burst of record deletes on that table via a retention/cleanup policy's bulk delete, or a scripted bulk delete through the normal GlideRecord delete path, so business rules/listeners fire normally.

 Observe that each deleted record produces one AIS delete event. The AIS event processor calls Ingest​Service.​delete​Single​Record once per event, which unconditionally calls delete​Attachment​Documents​By​Query to Internal​Content​Ingestion​Api.​delete​By​Query.​ This runs synchronously and blocks the event-processing thread on the AIS network call \(and on retry backoff sleeps\) - even when the deleted records have no attachments at all. If AIS is slow/unavailable long enough, the queueShouldNotBeWritable\(\) safeguard disables the update event queue \(glide.​ais.​update\_​event\_​queue\_​writable=​false\)​.​ Any record changes during the paused window aren't reflected in Global Search until the queue is manually re-enabled and the backlog drains.

</td></tr><tr><td>

AI Search \(Glide\)

 PRB2096049

 [KB3226033](https://hi.service-now.com/kb_view.do?sysparm_article=KB3226033)

</td><td>

An upgrade caused the instance to log a missing column error during the upgrade due to a missing **Active** column in the ts\_configuration table

</td><td>

It seems this column is being added by the upgrade itself but it's not clear why the nodes expect it before it's being added. An instance can become unavailable in the upgrade process. An emergency schema correction was implemented by adding the missing **Active** column to the ts\_configuration table. Once the schema was corrected, the upgrade process resumed and completed successfully.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

AI Search UX

 PRB1988057

 [KB3220629](https://hi.service-now.com/kb_view.do?sysparm_article=KB3220629)

</td><td>

Hyperlinks in synthesized responses don't open in a new tab

</td><td>

When the user attempts to open a hyperlink from the synthesized result, it fails to open.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

AI Search UX

 PRB2083562

</td><td>

Support right-click behavior for Service Portal search results

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Analytics Data API

 PRB2085507

</td><td>

The FilterParser class and getFieldsFromFilter method aren't exposed

</td><td>

FilterParser class and getFieldsFromFilter should be callable from GlideScript scope. FilterParser \(repo: glide/glide\) should be exposed as a glide Scriptable. Report conditions aren't taken into account on the scan when scanning if a report passes RVACLs.

</td><td>

 

</td></tr><tr><td>

Application Install Engine

 PRB2084237

</td><td>

Support install engine to read the SNAPSHOT version from package.json for the app store path

</td><td>

The installation fails with the following error because the install engine is not able to resolve SNAPSHOT version from store: '\*\*\* ERROR \*\*\* Unable to find the dependency plugin sn\_ai\_csm\_fdn:2.1.3-SNAPSHOT for sn\_ai\_csm\_advanced \*\*\* WARNING \*\*\* Unable to resolve dependency sn\_ai\_csm\_fdn:2.1.3-SNAPSHOT for sn\_ai\_csm\_advanced as dependency is unavailable'.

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

Application Install Engine

 PRB2101357

</td><td>

The PPL Batch installation doesn't report upgrade failures properly and doesn't upgrade dependencies properly

</td><td>

The batch installation reports a success even though the dependency wasn't upgraded.

</td><td>

1.  Open an Australia instance.
2.  Install a sys\_suite\_config.
3.  Upgrade an app in the suite to a higher version with dependencies also on a higher version than current.

 Observe that the dependency is not an upgrade and the user sees the following log: 'PluginFilter registrar says plugin sn\_itsm\_va is already at that version, assigned version : 9.3.2.'.

</td></tr><tr><td>

Application Rationalization

 PRB2082114

</td><td>

Artifact​Related​Entity​Table​Choices Script Include needs client\_callable=true for tableChoicesScript to work in Enterprise Architecture \(EA\) Workspace

</td><td>

The 'Entity' drop-down list shows all tables instead of the filtered list.

</td><td>

1.  Open the EA Workspace.
2.  Navigate to **Portfolio** &gt; **Architectural Artifacts**.
3.  Open any existing artifact or create a new URL type artifact.
4.  Open the 'Related Entities' related list.
5.  Select **New**.
6.  Select the **Entity** drop-down list.

Observe that all tables are shown \(25+ tables\) instead of the filtered list.


 Expected behavior: Only 6 tables should be shown \(Business Application, Business Capability, Business Process, Digital Integration, Digital Interface, TRM Product\)

 Actual behavior: All tables are shown.

</td></tr><tr><td>

Attachments

 PRB2103278

</td><td>

Fix the uploader visibility and expose the avatar, upload timestamp, and access fields via GraphQL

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

Cache

 PRB2076313

</td><td>

Query caching metric adjustment

</td><td>

 

</td><td>

Open 'xmlstats.​do?​include=​query\_​cache&amp;​query\_​pool\_​details=​true'.​

 Observe that it is not segregating the data as per platform and custom metadata.

</td></tr><tr><td>

Cache

 PRB2108823

</td><td>

Disable by default and make it as an opt-in feature in Ambient Query Caching

</td><td>

 

</td><td>

1.  Update the glide.query\_cache.enabled to be false by default.
2.  Check the instance to ensure that the QC is disabled by default.
3.  Enable the property.

 Observe if the QC is enabled after the change.

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2072634

</td><td>

HR cases no longer **Apply** fields set from a template when created from the 'Create New Case'/'Case Creation' page

</td><td>

Starting in the Australia release, when users have an HR template that sets the state to 'Ready' or any other state, the case still gets created with the state of 'Draft'.

</td><td>

1.  Navigate to the 'Create New Case' module.
2.  Select any user.
3.  Select **HR Service** where the template is set to the state to 'Ready'.
4.  Select the **Create Case** button.

 Expected behavior: The HR case is created in 'Ready' state.

 Actual behavior: The HR case is created in 'Draft' state.

</td></tr><tr><td>

Case and Knowledge Management for HR Service Delivery

 PRB2089112

</td><td>

RCA is not visible after the plugin installation

</td><td>

The expected RCA record is not created or loaded on the instance after the plugin installation.

</td><td>

1.  Install the sn\_hr\_core and sn\_hr\_ia plugins on an instance.
2.  Allow the plugin installation and any associated post-installation jobs to complete successfully.
3.  Verify the scope-to-scope RCA configured to migrate records from the sn\_hr\_ia source scope to the sn\_hr\_core target scope.

 Expected behavior: The scope-to-scope RCA should be automatically loaded during plugin installation, and the corresponding RCA record should be present on the instance after the installation is complete.

 Actual behavior: The scope-to-scope RCA migration is not executed as expected, and the required RCA record is missing from the instance after the installation of the sn\_hr\_core and sn\_hr\_ia plugins.

</td></tr><tr><td>

Change Management

 PRB2079977

</td><td>

Dynamic CI Groups fail to populate Affected CI records due to an issue in the Australia Dynamic CI Group unpack processing path

</td><td>

Dynamic CI Groups are not being unpacked into the expected Affected CI records during Change Request processing. The unpack process completes, however, the resulting Affected CI records are not created as expected due to an issue in the Australia processing path. Affected CI records are not generated from Dynamic CI Groups, preventing downstream Change Management functionality that relies on Affected CI population from functioning as expected. This impacts processes that depend on Dynamic CI Group members being automatically added during Change Request processing.

</td><td>

1.  Create or open a Change Request.
2.  Add a Dynamic CI Group as the Configuration Item or Affected CI.
3.  Save or submit the Change Request.
4.  Allow the Dynamic CI Group unpack process to execute.

Observe that the Dynamic CI Group processing completes successfully.

5.  Review the Affected CI related list.

 Expected behavior: All applicable CI members associated with the Dynamic CI Group are unpacked and populated into the Affected CI related list.

 Actual behavior: Affected CI records associated with the Dynamic CI Group are not populated.

</td></tr><tr><td>

Change Management

 PRB2093236

</td><td>

DF Advisor auto-activation causes regressive behavior for Inc, Chg, Prb and Req

</td><td>

The 'com.​snc.​task.​principal\_​class\_​filter' property should be empty or it should contain the same value as it did prior to upgrading.

</td><td>

1.  Open an instance.
2.  Navigate to sys\_properties.do?sys\_id= 1f2f01ce878010100e3dd61e36cb0b63 \(com.snc.task. principal\_class\_filter\).

 Observe the property. On a zbooted instance, or an upgraded instance with 0 principal CI classes set up prior to upgrading, the property must be empty. On an upgraded instance with at least one principal CI class set up prior to upgrading, the property should contain the same value as it did prior to upgrading. The expectation is that this is the IPCR tables.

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

CMDB Identification and Reconciliation

 PRB2086544

</td><td>

Reading an encrypted field results in an error when IRE is invoked through scoped API from application scope

</td><td>

 

</td><td>

1.  **Use** field encryption and encrypt an identifier.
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

Edge proxy schedule upgrades fail on Brazil

</td><td>

Edge proxy doesn't upgrade and the upgrade status is stuck in 'Running'. The upgrade schedule record shows status running/failed. The failure reason is 'Failed on signature verification for distribution file'.

</td><td>

1.  Request a TD instance on AP5 JDK 17 or AP6 JDK 21 with Edge proxy configuration.
2.  Log in as a user with elevated privileges.
3.  Authenticate Edge proxy on the node instance.
4.  Request an upgrade on the TD instance using **Run Upgrade on Existing Instance from Artifacts**.
5.  Select **AP5 or AP6 Instance requested**.
6.  Log in to the Edge instance as a user with elevated privileges.
7.  Navigate to **Edge Encryption Configuration** &gt; **Proxies** &gt; **All**.
8.  Open 'Encryption Proxy Record'.
9.  Select the**Schedule Proxy** button.
10. Schedule the proxy by providing a date and time.
11. Submit.

 Expected behavior: Schedule proxy upgrades to the latest version.

 Actual behavior: Edge proxy doesn't upgrade and the upgrade status is stuck in 'Running'.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2086799

</td><td>

Retirement definition and staleness configurations

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Contract Management

 PRB2024233

 [KB3151968](https://hi.service-now.com/kb_view.do?sysparm_article=KB3151968)

</td><td>

After installing the Service Management Core plugin, users lose the ability to view fields for ast\_contract

</td><td>

After the Service Management Core plugin is installed, users without the contract\_manager role \(such as those with the snc\_internal or sam\_user roles\) can't see several fields on the ast\_contract table, including 'Description', 'Number', **Short Description**, 'Vendor', and additional fields. The new field‑level read ACLs created by the plugin require the contract\_manager role, which overrides the existing table‑level ACLs and removes read permission for those users. Affected users can't view contract information that was previously accessible. Similarly, on an instance with the SAMS plugin, contract managers can't read the contract fields due to field-level ACLs introduced by the SAMS plugin.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Contract Management

 PRB2053611

</td><td>

In i18n: Contract Management, 'Yes/No' are hardcoded

</td><td>

After changing the language to a non-English language and selecting **Cancel Contract**, 'Yes/No' appear hardcoded.

</td><td>

1.  Open ast\_contract.list.
2.  Choose an Active record.
3.  Change the language to any non-English language.
4.  Select **Cancel Contract**.

 Observe that 'Yes/No' are hardcoded.

</td></tr><tr><td>

Contracts Core

 PRB2101746

</td><td>

The Contract documents and **Amendment** field changes related lists are broken

</td><td>

 

</td><td>

1.  Impersonate as a contract fulfiller user.
2.  Create a CMR.
3.  Navigate to the Contract Documents related list.
4.  Observe that it says 'Can't display the list'.
5.  Sign the contract.
6.  Create the AST contract.
7.  Open the contract.
8.  Navigate to **Amendment field changes**.

 Notice that this list is broken.

</td></tr><tr><td>

Core Business Suite for Workplace Services

 PRB2096283

</td><td>

WSD Visitor Management inadvertent true-up version bump

</td><td>

The WSD version is CBS dependency version v2.1.1 when it should be the same as WSD v1.19.0.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Data Scale

 PRB1999432

</td><td>

The message 'Swarm64CapabilityCheck capability is not supported on Glide' shouldn't be logged and should be removed/stopped

</td><td>

It shouldn't be logged as an error. It should be logged as info, which is normal and valid. It's not an error. It's a note recorded during startup and completely expected when connecting to a non-RaptorDB database. However, if this is Oracle DB, the message is unnecessary. This message should not be logged at all.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Data Scale

 PRB2089608

</td><td>

DB connection exhaustion is observed

</td><td>

This happens due to JVM Lock contention between the DatafabricEngineSweeper job and Workload​Identification.​get​Workload​From​Scope.​

</td><td>

1.  Upgrade all app nodes \(over 20 of them\) to Brazil.
2.  Trigger the upgrade job to start DB schema changes.

 Observe that the nodes become unresponsive.

</td></tr><tr><td>

Database Persistence - Data Scale

 PRB2126688

</td><td>

Passing MetaAttributes is causing Concurrent​Modification​Exception in Postgres JDBCdriver. Disable the feature on the Glide side

</td><td>

The error is happening all over Brazil installations.

</td><td>

 

</td></tr><tr><td>

Database Persistence - Graph

 PRB2064975

</td><td>

The sub graph time increased ~200ms

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Database Persistence - WDF

 PRB2076449

 [KB3152921](https://hi.service-now.com/kb_view.do?sysparm_article=KB3152921)

</td><td>

A node can't start if there's a **Formula** field on sys\_user

</td><td>

The instance node will fail to restart if there is a formula‑calculated field on the User \[sys\_user\] table. When the issue occurs, the node does not restart and logs a stack overflow error. The failure occurs during the platform's schema loading phase, preventing the instance from coming online and impacting all users.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Decision Table \(Family\)

 PRB2037235

</td><td>

High response timings for the 'Save Price Adjustment' transaction

</td><td>

 

</td><td>

1.  Log in to the application.
2.  Create an Opportunity.
3.  Add line items.
4.  Initiate a manual Price Adjustment.
5.  **Save** it.

 Observe the response timing.

</td></tr><tr><td>

Developer Sandboxes

 PRB2065864

</td><td>

The DSB Pool Balancer is over queuing during the upgrade

</td><td>

 

</td><td>

Upgrade the instance.

 Observe that after the upgrade, sys dsb pool records are in the 'Queued' state.

</td></tr><tr><td>

Developer Sandboxes

 PRB2098871

 [KB3227181](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227181)

</td><td>

Enabling the sandbox plugin with default controller=2 on the plugin installation will potentially handicap instances with less than 2 nodes

</td><td>

In this issue only two nodes are in rotation for the base instance URL instead of five.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

DirectSQL

 PRB2077040

</td><td>

SQL API JDBC queries are returning the sys\_id as 'null' for some records

</td><td>

A majority of the sys\_ids will be 'null' even though all records should return the sys\_id value.

</td><td>

1.  Provide the test user read access to the target table through a table-level ACL. For example, sys\_choice \(create new ACL for table read\).
2.  Query the table using the V2 JDBC endpoint, or even v1.
3.  Inspect the returned records and the **sys\_id** field.

 Expected behavior: All records should return the corresponding sys\_id value.

 Actual behavior: One a few records will have the sys\_id, and the majority of the sys\_id will be set to 'null'.

</td></tr><tr><td>

DirectSQL

 PRB2098984

</td><td>

The query rewrite adds the PK column to SELECT but not to GROUP BY, so GROUP BY queries fail in Trino

</td><td>

After adding primary keys to the tables and disabling privileged mode, Pyramid Analytics queries that use GROUP BY to select distinct values fail.

</td><td>

1.  Use a table with a primary key defined \(sid, primary='true'\) and privileged mode disabled.
2.  Run the query through DirectSQL from Pyramid Analytics: SELECT issue\_type FROM servicenow.sn\_dna\_cdi\_soo\_df\_dl\_gold\_da\_case\_issue\_type\_d GROUP BY issue\_type.

 Observe that the query fails with: 'xsndnacdisoodfdlgolda15u100.'sid' must be an aggregate expression or appear in GROUP BY clause Expected: the query returns the distinct issue\_type values.

</td></tr><tr><td>

Document Intelligence Unified Backend

 PRB2073063

</td><td>

Unbounded 300 DPI page render in MLService​Util.​extract​Data​From​PDF exhausts node heap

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

If any user inherits or contains the sn\_docintel.viewer and platform\_ml\_di.viewer roles, it would inherit the snc\_read\_only role. This would refuse the user to CREATE/WRITE ops on any table, which is likely restricting the user to complete READ/VIEW mode on the instance.

</td><td>

 

</td></tr><tr><td>

Email Notifications

 PRB2054721

</td><td>

Notification bell behavior changed after an upgrade from Yokohama to Australia

</td><td>

Previously, when a new notification appeared, it would disappear after a while and no other notifications would be shown. After the upgrade, when a second notification appears and disappears, the first unread notification is displayed again.

</td><td>

 

</td></tr><tr><td>

Email Notifications

 PRB2081390

</td><td>

Email Open Tracking stopped working

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Employee Relations Case Management

 PRB2093397

</td><td>

The HRBP ER Case Assignment Schedule job does not run

</td><td>

After creating an ER case for a user, the ER case does not get assigned the HRBP ER Schedule job isn't triggered.

</td><td>

1.  Install HRBP and ER.
2.  Enable auto-assignment for an ER service.
3.  Set up scope rules.
4.  Create an ER case from that service for a user that fits the scope.

 Notice that the ER case is never assigned, and the HRBP ER Schedule job trigger doesn't exist.

</td></tr><tr><td>

Employee Taxonomy Framework

 PRB2107508

</td><td>

Add multi-Instance JWT minting API in the Content Taxonomy

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

Event Management

 PRB2084219

</td><td>

Excessive processing time observed for Service Analytics alert grouping job

</td><td>

The Service Analytics scheduled job 'Service Analytics group alerts using RCA/Alert Aggregation' experiences performance degradation, taking 11+ minutes to process only 2,145 alerts with 513 groups.

</td><td>

 

</td></tr><tr><td>

Field Encryption Starter

 PRB2078372

</td><td>

A cross scope error occurs when selecting the **+** sign on Service Operations Workspace \(SOW\) to create a new incident

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Flow Engine

 PRB2081205

 [KB3228806](https://hi.service-now.com/kb_view.do?sysparm_article=KB3228806)

</td><td>

Restarting non-global flows fails with 'Flow object for 'scope\_sys\_id.flow\_name does not exist'

</td><td>

A flow built directly in the Global scope restarts as expected, it is specifically flows in a real \(non-Global\) scoped app that fail.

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
3.  Create a parent flow with a ForEach loop \(iterate over any list of 10+ items\).
4.  Inside the loop, call the subflow.
5.  Wait for the completion to '= true'.
6.  Publish it.
7.  Run the parent flow with SQL tracing enabled.

 Expected behavior: Sys\_flow\_subflow\_plan queried once and subsequent iterations use cache.

 Actual behavior: Sys\_flow\_subflow\_plan queried once per iteration with number of identical queries for the amount of iterations.

</td></tr><tr><td>

Flows \(Family Channel\)

 PRB2095468

</td><td>

Fixing the double quote escaping logic in the Call Now Assist Skill step

</td><td>

 

</td><td>

 

</td></tr><tr><td>

GlideAggregate API

 PRB2090884

</td><td>

For non-admin callers, a regression results in the **Aggregate/Stats API** field validation conflating 'field doesn't exist' with 'field exists but read-ACL denies it'

</td><td>

When a non-admin caller queries the Aggregate/Stats API \(/api/now/stats/\{table\}\) using sysparm\_min\_fields, sysparm\_max\_fields, sysparm\_avg\_fields, or sysparm\_sum\_fields, the API incorrectly rejects fields the caller is not allowed to read as if those fields did not exist. Any non-admin identity that has a field-level ACL restriction on one of the fields it requests receives a hard failure instead of the expected ACL behavior.

</td><td>

1.  Pick any table \('T'\) with a field \('F'\) that has a field-level read ACL restricting a non-admin role.
2.  As the non-admin identity, get /​api/​now/​table/​T?​sysparm\_​fields=​F,​sys\_​id&amp;​sysparm\_​limit=​1 and confirm F is absent or blanked in the response.
3.  As the same non-admin identity, call: GET /​api/​now/​stats/​T?​sysparm\_​max\_​fields=​F.​

 Expected behavior: Either a normal aggregate result with F omitted/blank, or a proper ACL-style denial.

 Actual behavior: HTTP 400, 'Invalid sysparm\_max\_fields parameter' occurs, reported identically to what a user would see for a field name that doesn't exist on T at all.

</td></tr><tr><td>

HR Integrations

 PRB2081919

</td><td>

hr-​scoped-​sp-​ux-​test.​RCAPrivileges​IT is failing due to an RCA issue in the IntegrationPushTodoHelperSNC script include

</td><td>

This issue was observed in Brazil.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2074969

</td><td>

HR Core ships record-read ACLs on 'sysapproval\_approver' but no field ACLs, blanking every field for approvers

</td><td>

The HR Core record ACL evaluates and passes, but the 'Global' field wildcard 'sysapproval\_approver.\*' is not evaluated. The result is false because the granting scope \(HR Core\) has no field ACL for the engine to evaluate.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2086829

</td><td>

AI Search RAGRetrievalAPI can't access the HR Case description field for non-admin users during retrieval, even when those users can read the field directly

</td><td>

AI Search's RAGRetrievalAPI can't access the HR Case description field for any user who lacks the admin role. The affected users have legitimate read access to the underlying \[sn\_hr\_core\_case\] records and can read the description field directly, yet RAGRetrievalAPI behaves as though the field is inaccessible for these users — and returns the wrong cases as a result. It appears the description is fully excluded from the retrieval. Because the wrong cases are returned, the description content is not considered during the semantic search that selects candidate records. This points to a field-level access-evaluation gap in the retrieval path: for non-admin callers, RAGRetrievalAPI fails to resolve the caller's actual read permission on the description field and treats it as inaccessible, so the field is neither searched over nor returned. Admin callers, whose access resolves correctly, receive correct results — which is why the behavior is gated on the admin role rather than on real read permissions.

</td><td>

 

</td></tr><tr><td>

Instance Data Replication \(IDR\)

 PRB2082113

</td><td>

When the producer replication set is deactivated, the consumer replication **Active** flag is not set to false

</td><td>

 

</td><td>

1.  Have active producer and consumer replication set.
2.  Deactivate the producer.

Observe the consumer XML.


 Expected behavior:**Active** should be 'false'.

 Actual behavior:**Active** is 'true'.

</td></tr><tr><td>

Integration Hub

 PRB2086800

</td><td>

True-up for Workflow Data Fabric credits

</td><td>

This is a product update.

</td><td>

 

</td></tr><tr><td>

ISA Equipment Model

 PRB2108745

</td><td>

Brazil compatibility fix for OT main bundle

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Knowledge Management

 PRB2063214

</td><td>

Tables in the generated KB article are displayed with bold borders, which differs from the source document formatting

</td><td>

This logic comes from the Word to HTML conversion from the KM API.

</td><td>

1.  Navigate to **Policy and Compliance** &gt; **Compliance Workspace**.
2.  Create a new policy record \(or use an existing draft policy\).
3.  Populate the required policy fields.
4.  Assign yourself as the policy owner.
5.  Enable the policy for knowledge publication \(if applicable in the environment\).
6.  Create a .docx file that includes a table.
7.  Upload the file using the **Import Policy Text** button.
8.  Verify that the document content is imported into the policy text section.
9.  Save and update the policy record.
10. Move the policy through the life cycle: **Draft** &gt; **Review** &gt; **Awaiting Approval** &gt; **Approved**.
11. Publish the policy by selecting **Publish**.
12. Confirm the policy transitions to the 'Published' state.
13. Verify whether a corresponding Knowledge Article is automatically generated in kb\_knowledge and linked to the policy record.

 Observe that the generated Knowledge Article may incorrectly display tables with bold borders.

</td></tr><tr><td>

Knowledge Management

 PRB2070212

</td><td>

Second-level bullet points render as filled black circles instead of the expected empty/hollow circle

</td><td>

The bullet style for second-level items is incorrect. The logic comes from the Word to HTML conversion from the KM API.

</td><td>

1.  Navigate to **Policy and Compliance** &gt; **Compliance Workspace**.
2.  Create a policy record \(or use an existing draft policy\).
3.  Populate the required policy fields.
4.  Assign yourself as the policy owner.
5.  Enable the policy for knowledge publication \(if applicable in the environment\).
6.  Create a .docx file that includes a bulleted list with two levels.
7.  Upload the file using the **Import Policy Text** button.
8.  Verify that the document content is imported into the policy text section.
9.  Save and update the policy record.
10. Move the policy through the life cycle: **Draft** &gt; **Review** &gt; **Awaiting Approval** &gt; **Approved**.
11. Publish the policy by selecting **Publish**.
12. Confirm the policy transitions to the 'Published' state.
13. Verify whether a corresponding Knowledge Article is automatically generated in kb\_knowledge and linked to the policy record.

 Observe that the generated Knowledge Article may render second-level bullet points as filled black circles.

</td></tr><tr><td>

Knowledge Management

 PRB2083677

</td><td>

Embedded videos added through 'Insert/Edit Media' are removed from Knowledge Base \(KB\) articles and do not render in Service Operations Workspace \(SOW\)

</td><td>

Embedded videos do not appear in KB articles Service Operations Workspace even after pasting the embed code from the video in the Insert/Edit Media modal in the editor.

</td><td>

1.  Open Service Operations Workspace.
2.  Open the list menu.
3.  Navigate to **Knowledge** &gt; **All published articles** &gt; **New**.

Observe that the new kb\_knowledge Edit form opens in SOW.

4.  Fill in all the mandatory fields.
5.  In the article body, use the editor.
6.  Select **Insert/Edit Media**.

Observe that the Insert/Edit Media modal opens.

7.  Select the **Embed** tab.
8.  Paste the embed code from the video.
9.  Select **Save**.
10. Save the knowledge record.
11. View the article by selecting **View Article**.

 Notice that the embedded view does not show in SOW.

</td></tr><tr><td>

Knowledge Management

 PRB2085202

</td><td>

A page scroll bar isn't seen for long markdown articles, as in the case of HTML

</td><td>

The issue doesn't appear in Workspace.

</td><td>

1.  Log in to an instance.
2.  Create a markdown type article.
3.  Open the article.
4.  Navigate to the related list.
5.  Translate the article.

Observe that this opens kb\_create\_translations.do.

6.  Check the page scroll.

 Expected behavior: The content on both side should be scrollable.

 Actual behavior: The content isn't scrollable.

</td></tr><tr><td>

Knowledge Management

 PRB2090439

</td><td>

Due to Generative AI Controller \(GAIC\) layer issue, multi-KB generation is broken and Mosaic migration should be rolled back

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Knowledge Management

 PRB2100264

</td><td>

sn\_genai\_platform true-up install failure due to sn\_generative\_ai dependency version mismatch in base instance apps

</td><td>

When attempting to install the trued-up version of the sn\_genai\_platform app, the installation fails. Going into the Application Manager's activity log shows: sn\_generative\_ai needs to be procured from store 15.1.1. The version trued up \[sn\_generative\_ai\] in oob-apps differs from the app versions \[sn\_generative\_ai\] on other instances. The dependency links don't match between oob-apps and the trued-up app records. The dependency-version true-up was missed and only the app record itself got trued-up to a version that doesn't match its declared dependency.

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

Lifecycle Events

 PRB2091568

</td><td>

Include RCAs for the AIUX journey

</td><td>

 

</td><td>

 

</td></tr><tr><td>

List Administration

 PRB2083488

</td><td>

The RITM 'Previous/Next' record navigation fails and the record count becomes incorrect

</td><td>

The 'Previous Record/Next Record' arrows in the ITIL form do not successfully navigate to another record.

</td><td>

 

</td></tr><tr><td>

List Administration

 PRB2104857

</td><td>

**Global Delete** UI actions aren't uptaking the latest changes

</td><td>

'\[Glide\] Support base instance delete action' was fixed as part of the UI16 parity effort for UI26. These changes migrate the delete-confirm UI page into a core-ui widget, which required changes to the UI action files on Glide. After the Glide changes made it in, remote instances were not picking up the fix \(regardless of mod count increases\) and therefore causing the new delete widget to fail. Upon investigation, the UI actions that got updated on Glide had duplicate files with the same sys\_id and global scope on app-cmdb. The duplicate files from CMDB get installed after Glide as plugins, so mod counts were ignored and Glide changes overridden. For these changes to get picked up, two requirements must be met on the new fix: 1. CMDB deletes the duplicate files that are overriding the changes on Glide and 2. The files need to get a mod count increase so the instances are able to install the new version.

</td><td>

 

</td></tr><tr><td>

MID Server

 PRB2099254

 [KB3228411](https://hi.service-now.com/kb_view.do?sysparm_article=KB3228411)

</td><td>

MID Servers are marked as 'Down' on instances with Language Packs enabled on Brazil

</td><td>

After an instance is upgraded to the Brazil release, MID Server\(s\) may be incorrectly marked as 'Down' even when they are available. This issue affects Brazil instances where a non-English Language Pack is enabled and the instance's default language is set to a non-English language in the glide.sys.language system property. It may cause the MID Server dependent functions, including integrations, imports, Discovery, and event/metric ingestion, to fail because no MID Server is considered available.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Mobile Platform

 PRB2090163

</td><td>

Unable to reach MobileAIUXUtils from scoped context

</td><td>

When calling SNC.​Mobile​AIUXUtils.​set​Experience​Switch​Enabled from a scoped context, it is not accessible.

</td><td>

Call SNC.​Mobile​AIUXUtils.​set​Experience​Switch​Enabled from a scoped context.

 Expected behavior: The sys\_properties record is created and set to true or false based on the values passed in.

 Actual behavior: The function isn't available and no property is created.

</td></tr><tr><td>

Mobile Platform

 PRB2093548

</td><td>

The Voice Launcher is not included in the Mobile user client

</td><td>

The configured **Prominent action** button may not appear.

</td><td>

1.  Configure a **Prominent action** button to use the voice launcher feature.
2.  Open the Mobile client.
3.  Look for the **Prominent action** button.

 Expected behavior: The**Prominent action** button should be available and start a voice session.

 Actual behavior: The voice configuration in the user client is not returned, and the**Prominent action** button may not appear. If it does appear, it won't work.

</td></tr><tr><td>

Mobile Platform

 PRB2098428

</td><td>

Disabling 'Check ACL on Parameter Field' in the URL silently drops the URL button parameter in the V2 path

</td><td>

The field value does not get substituted in the URL.

</td><td>

1.  Create a **Mobile URL** button \(context = Record\) whose URL template references that field on a table.
2.  Explicitly add the button attribute 'check\_​acl\_​on\_​url\_​parameter\_​field = false'.
3.  Request the record's mobile document via the V2/separated-metadata endpoint.
4.  Look at the button's rendered URL/parameters.

 Expected behavior: The field value is substituted into the URL.

 Actual behavior: The field value is not substituted into the URL.

</td></tr><tr><td>

Mobile Platform

 PRB2098626

</td><td>

Intercepting a form screen using the universal link does not work properly

</td><td>

 

</td><td>

1.  Send or simulate a universal link request sent to a mobile device for a specific mobile form screen with a specific sys\_id.
2.  Ensure the user has access to the table and the record.

 Notice the incorrect record for the table, which the user has access to, is opened, no matter the sys\_id.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2086962

</td><td>

MMS prompt verbosity configuration should be enabled for AI Search requests to MMS

</td><td>

Enable MMS prompt verbosity configuration for AI Search requests to MMS.

</td><td>

1.  Enable MMS on the instance.
2.  Attach a document \(with embedded images\) to a record with index\_mms\_attachments enabled.
3.  Trigger indexing.
4.  Inspect the sys\_mm\_result.

Observe that config.verbosity is 'medium'.

5.  Set glide.​platform\_​mm\_​service.​verbosity to high.
6.  Re-index the same document.
7.  Inspect sys\_mm\_result.

 Observe that config.verbosity is 'high'.

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2091483

</td><td>

The Multimodal Captioning skill not visible in Now Assist Admin

</td><td>

When attempting to deactivate skills, the platform displays the following error: 'Error occurred while deactivating skill. Please contact administrator.' Remaining skills not visible and identifiable in the Now Assist Skills section, even though the Now summary reports active skills.

</td><td>

 

</td></tr><tr><td>

Multimodal Service \(Family Channel\)

 PRB2092679

</td><td>

The KB MMS Job gets recreated without reading from stored results

</td><td>

Checking out a KB article sends its unchanged attachments to MMS again. Checking it out copies the attachments onto the new version as new sys\_attachment rows, and the MMS upload rule treats each copy as a new upload.

</td><td>

Move the KB to the states **Publish** &gt; **Checkout** &gt; **Publish**.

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

Next Experience Unified Navigation

 PRB2057599

</td><td>

Navigation from the **Action** button doesn't work

</td><td>

No navigation occurs or the expected page doesn't load.

</td><td>

1.  Open the application or web page containing the **Action** button.
2.  Select the action button intended to trigger navigation.

 Observe that no navigation occurs or the expected page doesn't load.

</td></tr><tr><td>

Next Experience Unified Navigation

 PRB2087666

 [KB3159370](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159370)

</td><td>

The **AI Workflow** button opens a blanket panel on the core-ui form

</td><td>

The button is expected to display the AI activities/steps performed as part of the Resolution Plan Generation use case.

</td><td>

Refer to the listed KB article for details.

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

Due to an issue in which the protected resource metadata for the MCP includes the resource path in the authorization server URL, there's an issuer mismatch in which Glide is the authorization server. Further, Glide does not advertise any metadata at the base metadata path /​well-​known/​oauth-​authorization-​server/​​.​

</td><td>

 

</td></tr><tr><td>

OAuth

 PRB2095958

</td><td>

Whenever someone experiences node switch and the first request their browser makes is $uxapp.do, they can't use EmployeeWorks until they log out

</td><td>

 

</td><td>

 

</td></tr><tr><td>

OneExtend

 PRB2121845

</td><td>

When an agent calls a skill, then calls another skill, the sub components don't get triggered

</td><td>

When the agent calls a skill, calls another skill, then calls a script, the script call \(or any other component\) doesn't happen. When triggering the parent skill from skill kit, it works.

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2058906

</td><td>

The last viewed dashboard doesn't open when going to /​now/​platform-​analytics-​workspace/​dashboards

</td><td>

Last viewed dashboard not opening when going to /​now/​platform-​analytics-​workspace/​dashboards.​

</td><td>

 

</td></tr><tr><td>

Platform Analytics Dashboard API

 PRB2072270

</td><td>

Widgets, Permissions, and Canvas are created in the incorrect scope when a shared non-admin user edits a dashboard originally created in an application scope and leads to deletion

</td><td>

 

</td><td>

1.  Open an instance from the latest Zurich patch as an admin.
2.  Change the application scope to 'Knowledge Overview'.
3.  Duplicate the dashboard 'Knowledge Management Overview'.
4.  Validate that records created in all dashboard tables have the application scope set to 'Knowledge Overview'.
5.  Share the duplicated dashboard to the knowledge\_admin role with edit access.
6.  Switch back to the global scope.
7.  Create a user knowledge.admin with role knowledge\_admin.
8.  Impersonate as user knowledge.admin.
9.  Open the duplicated dashboard in **Edit** mode.
10. Add a single score widget to any of the existing tabs at the bottom of the tab.
11. Save the dashboard.

 Expected behavior: The new par\_dashboard\_widget entry should have the application scope as 'Knowledge Overview'.

 Actual behavior: The new par\_dashboard\_widget entry has the application scope as 'Global'.

</td></tr><tr><td>

Platform Analytics Dashboard

 PRB2072165

</td><td>

The 'Dashboard' tab in the workspace is not persisting the filters when switching to another tab

</td><td>

The filters are not applied after switching to another tab, even though they should persist and not be reset automatically when switching back to the tab.

</td><td>

1.  Open a dashboard.
2.  Switch to the tab 'Portfolio TCO'.
3.  Apply any filters.
4.  Choose a drill-down or refresh the page.

 Expected behavior: The applied filters should persist and should not be reset automatically when switching back to the original dashboard tab.

 Actual behavior: Filters are not applied anymore.

</td></tr><tr><td>

Platform Analytics Filters

 PRB2071614

</td><td>

The UI Builder filter throws an error if the user does not have the pa\_viewer role

</td><td>

The user can see the filter list populated with the indicator breakdown only with the pa\_viewer role.

</td><td>

1.  Create a UI Builder 'Experience' page with the filter component.
2.  Add an indicator for the datasource property.
3.  Create a user without assigning the pa-viewer role.
4.  Impersonate that user.
5.  Open the 'Experience' page in preview mode.

 Expected behavior: The user should see the filter list populated with indicator breakdown.

 Actual behavior: It is showing an error message, 'Error occurred while loading filter data'.

</td></tr><tr><td>

Platform Analytics Libraries

 PRB2084791

</td><td>

The Core UI creation flow should not be possible for fully migrated users or for users past Xanadu

</td><td>

Once an element is created, it cannot be found in the libraries because Core UI tables are not queried. The flow should not be possible in fully migrated instances past Xanadu.

</td><td>

1.  Set up a new TD on Australia or Brazil.
2.  Manually create the Core UI creation properties:
    -   com.​snc.​par.​coreui.​dashboard\_​create.​enabled = true
    -   com.​snc.​par.​coreui.​report\_​create.​enabled = true
3.  Create new dashboard.

 Notice the Core UI flow is present while 'v\_table' is false.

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

 PRB2066861

</td><td>

The time series widget with the widget indicator filtered by 'Choice' is migrated as a compatibility mode widget

</td><td>

 

</td><td>

1.  Create a time series PA widget on the indicator, 'Number of open incidents'.
2.  Configure a widget indicator for the widget indicator, 'Number of open incidents'.
3.  Set the breakdown priority on the element as '1 - Critical'.
4.  Add the PA widget to a core UI dashboard.
5.  Migrate the dashboard.

 Expected behavior: The widget is migrated as a data visualization since this configuration is supported. This only happens to the**Choice** field but doesn't happen to **Reference** field \(such as 'assignment group'\).

 Actual behavior: The widget is migrated as a compatibility mode widget.

</td></tr><tr><td>

Platform Analytics Migration API

 PRB2081175

</td><td>

Setting glide.​par.​coreui.​migration.​new\_​coreui\_​artifacts\_​created to 'true' causes PAR dashboard deletion during re-migration

</td><td>

Dashboards that were migrated successfully are deleted when re-running the migration.

</td><td>

1.  Create a Core UI dashboard \(pa\_dashboards\).
2.  Open the Migration Center and run the content migration.
3.  After the migration is complete, activate all migrated content.
4.  Open System Properties.
5.  Set glide.​par.​coreui.​migration.​new\_​coreui\_​artifacts\_​created to 'true'.
6.  Return to the Migration Center.
7.  Re-run the content migration.

 Expected behavior: Re-running the migration should not delete dashboards that have already been successfully migrated.

 Actual behavior: The previously migrated Core UI dashboard is deleted during re-migration.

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

 Expected behavior: The title of first activity \(record generator\) is translated to English.

 Actual behavior: The title of first activity \(record generator\) isn't translated.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2075258

</td><td>

Concurrent​Modification​Exception comes when two concurrent playbook executions are created

</td><td>

When two records are created together for playbook execution, it tries to race for the creation of activity contexts, resulting in one of the playbook execution records to error out.

</td><td>

1.  Create new playbook with a trigger on the record creation.
2.  Attempt to create two records simultaneously using JSON API or Scriptable API 3.

 Expected behavior: Both playbooks should run normally.

 Actual behavior: One of the playbook execution records will error out.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2077447

</td><td>

Nested playbook does not auto-advance to its next stage after the first stage completes when the session is impersonating a specific user

</td><td>

No activities are loaded when stage 2 is selected.

</td><td>

1.  Create a parent playbook with at least 2 stages:
    1.  Stage 1: a regular activity \(for example, an Instructional activity\).
    2.  Stage 2: a 'Launch Nested Playbook' activity that launches a child playbook.
2.  Impersonate a user.
3.  Trigger the parent playbook against a target record \(for example, an Incident\).
4.  Complete Stage 1 of the parent playbook.

Notice that the first stage is marked complete, but the second stage does not become focused automatically.

5.  Select stage 2.

 Observe that no activities are loaded.

</td></tr><tr><td>

Playbooks \(Family Channel\)

 PRB2096921

</td><td>

The Playbook fails to load 'Error fetching playbook' for playbooks with 'After specific stages' once a Playbook Experience record generator has previewed them, and a NullPointerExeception \(NPE\) occurs in isOnIdealPath

</td><td>

The NullPointerException shows 'Cannot invoke ''Activity.​is​Lane​Start​Activity\(\)​'' because 'activity' is null.' The PlaybookContextQuery catches it as 'Error fetching playbook', and the whole playbook response is empty, including the intake. This issue is found in Brazil instances, but works as expected in Australia because isOnIdealPath is not in that build.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Process Mining

 PRB2082020

</td><td>

When a project created in Zurich is copied to Australia, criteria between steps are not copied

</td><td>

Criteria between steps is not migrated along.

</td><td>

1.  On a Zurich instance, create a project with at least one rule based finding that has a Constraint in it \(Step 1 to Step 2 between 1 and 6 days\)
2.  Migrate instance to Australia

 Observe that Criteria between steps is not migrated along.

</td></tr><tr><td>

Process Mining Workspace

 PRB2056538

</td><td>

The breakdown filter values display a grouped activity label after refreshing the page

</td><td>

When a project has a field configured as both the Activity Definition and a breakdown, and the 'Group values into a single activity step' option is enabled. The breakdown filter values in the scheduled task panel's applied-filters section initially render correctly. After a full page refresh, the labels are replaced by the grouped activity name, such as 'Category changed' for every selected value.

</td><td>

1.  Configure the project with a field as the 'Activity Definition'.
2.  Enable the 'Group values into a single activity' step.
3.  Configure the same field as a breakdown.
4.  Apply a breakdown filter on that field with at least two values.
5.  Inspect the scheduled task panel and the 'Applied filters' section.

Observe that the label is correct, For example, 'Category: Database, Network, Software'.

6.  Refresh the page fully.
7.  Inspect the same section again.

 Expected behavior: The applied filter section continues to show the correct breakdown value labels after refresh, such as 'Category: Database, Network, Software'.

 Actual behavior: Each selected value is replaced by the grouped activity label. For example, 'Category: Category changed, Category changed, Category changed'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2068401

</td><td>

A RCA fails on a child entity for all MDM projects

</td><td>

 

</td><td>

1.  Create any pair of MDM projects for the incident and problem entities, or the incident and SLA task entities.
2.  Select any eligible activity in the child entity.
3.  Run 'Key contributors RCA' from the 'Investigate' section.

 Observe that the RCA scheduled task fails for the selection. Note for the same entity without MDM setup, the RCA task is working correctly.

</td></tr><tr><td>

Process Mining Workspace

 PRB2069087

</td><td>

Update the Usage Metric Definition Id and guardrail changes for Meter Based

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2073844

</td><td>

Breakdown percentages in the 'Opportunity Details' page is relative to full project, not finding scope

</td><td>

Hovering over breakdowns should put percentages over finding scope.

</td><td>

1.  Open a finding on the improvement opportunity details page with breakdowns.
2.  Hover over a breakdown value.

 Observe that the tooltip breakdown percentages are relative to the project scope, not finding scope.

</td></tr><tr><td>

Process Mining Workspace

 PRB2079553

</td><td>

Mining fails with an error when a filter condition is applied on a reference-field breakdown \(Assigned to / Assignment group\)

</td><td>

Mining fails with the error message: 'GlideRecord.setTableName - empty table name \(sys\_​script.​74b7dfaf6bd101104e6fe1188e44afb3.​script;​ line 9\)'.

</td><td>

1.  Navigate to the 'Set Objectives' page and start creating a new project.
2.  Set the table as 'Incident'.
3.  Navigate to the 'Scope Your Analysis' page.
4.  Add any activity definition.
5.  Navigate to the 'Breakdowns' page and add a reference field as a breakdown — either Assigned to or Assignment group.
6.  Open the breakdown and add a filter condition on this breakdown \(for example, Active is true, Active is false, or Name contains &lt;value&gt;\).
7.  Navigate to the 'Review and Mine' page and select **Mine**.

 Expected behavior: Mining should complete successfully with the filter condition applied on the reference-field breakdown.

 Actual behavior: Mining fails with following error message, 'GlideRecord.setTableName - empty table name \(sys\_​script.​74b7dfaf6bd101104e6fe1188e44afb3.​script;​ line 9\)'.

</td></tr><tr><td>

Process Mining Workspace

 PRB2086671

</td><td>

Project created in Zurich, migrated to Australia, criteria between steps are not migrated

</td><td>

On a Zurich instance, when a project is created with at least one rule based finding that has a constraint in it, and it is then migrated to Australia, criteria between steps is not migrated along.

</td><td>

 

</td></tr><tr><td>

Process Mining Workspace

 PRB2091109

</td><td>

The **Finding Condition** field drop-down list allows journal-type fields, causing the save to fail with the generic message 'Finding Condition save failed'

</td><td>

When configuring a rule-based finding definition's start/end condition \(sn​Promin​Rule​Based​Findings​Connected &gt; saveFindingDefs\), the condition builder's field drop-down list lets the user select journal-type fields on the target table \(for example, comments on sn\_customerservice\_case\). However, promin\_finding\_def\_condition doesn't support journal fields as condition fields. Promin​Allowed​Columns.​\_​get​Internal​Types\(\)​ only allows choice, string, boolean, integer, reference, workflow, and glide\_date\_time for promin\_finding\_def\_condition \(unlike promin\_activity\_def, which explicitly allow lists journal\_input\). The 'Business Rule Validate' allowed fields are selected on promin\_finding\_def\_condition. The insert for a journal field is correctly aborted, but the failure only surfaces to the user as a generic success: false / 'Finding Condition save failed' from saveFindingDefs. There's no indication of why or which field is invalid.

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

Process Mining allows sub-production instances to sample mine.A user can get in touch with Process Mining using the evaluation projects, and when the user needs some unique analysis, they can have the option to clone to sub-prod with audit log data included to accommodate those scenarios in the sales cycle. Lately sub-production instances that were labeled as **Open** are closed. An open instance doesn't check for licenses, where a closed instance does. Many sub-production instances are now blocked.

</td><td>

1.  Navigate to a sub-prod instance that is closed.
2.  Try to sample mine.

 Observe that the mining fails.

</td></tr><tr><td>

Process Mining Workspace

 PRB2096791

</td><td>

'Launch Process Mining' appears for all non-task related tables on workspaces

</td><td>

The **Launch Process Mining** button appears on the workspace list when it should only appear for task extended tables.

</td><td>

 

</td></tr><tr><td>

Project Management

 PRB2074908

</td><td>

The Planned End Date and Duration do not revert after moving and reverting the planned start date

</td><td>

After changing and reverting the Planned Start Date on a project, the Planned End Date and Planned Duration do not recalculate to their original values. The issue stems from the project constraint date not updating, causing child tasks and rollup dates to remain pinned.

</td><td>

1.  Open a BPI Dev instance.
2.  Create a new project.
3.  Import the MSP file.
4.  Verify the initial values:
    -   Planned Start Date: 06/02/2026 08:00:00
    -   Planned End Date: 10/05/2026 12:00:00
    -   Planned Duration: 86 Days 4 Hours
5.  Use the 'Move project' function to change the Planned Start Date to 06/08/2026 08:00.

Observe that the Planned End Date becomes 10/12/2026 13:00 and the Planned Duration becomes 90 Days 4 Hours.

6.  Use the 'Move project' function again to revert the Planned Start Date to 06/02/2026 08:00.

 Expected behavior: The Planned End Date returns to 10/05/2026 12:00 and Planned Duration returns to 86 Days 4 Hours.

 Actual behavior: The Planned End Date remains 10/12/2026 13:00 and Planned Duration shows 94 Days 4 Hours.

</td></tr><tr><td>

Pub/Sub

 PRB2094920

</td><td>

ProcessedMessageTracker \(N2N/PubSub dedup map\) grows unbounded and OOMs app nodes

</td><td>

It has been observed that com.​glide.​pubsub.​dedup.​Processed​Message​Tracker \(a singleton ConcurrentHashMap&lt;String, Long&gt; used to dedupe cache-flush messages arriving via both the N2N fast-push path and the sys\_cache\_flush DB-polling path\) is growing unbounded, driving app nodes to 'java.lang.OutOfMemoryError: GC overhead limit exceeded'. After heap dump analysis, the map \(fProcessedMessages\) retained 1.94 GB / 47% of the total heap on an affected node. This has caused OOMs on distinct production instances, consistent with slow unbounded growth after upgrade. Three distinct gaps contribute to this: There is no guard when Samwaad/N2N is not initialized or disabled; cleanup is gated by a hardcoded, non-exhaustive node-type allow-list instead of actual role/participation; there is no upper bound on the map's size.

</td><td>

 

</td></tr><tr><td>

Record Watcher

 PRB2083306

</td><td>

Support for public usable APIs on Filter.checkRecord\(\) for Decision Table performance

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Reporting

 PRB2067688

</td><td>

Reports shared with a user with the snc\_internal role aren't loading

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Reporting

 PRB2089532

</td><td>

Read-only report viewer link isn't visible

</td><td>

When sharing in report designer, the read-only report viewer link isn't visible.

</td><td>

 

</td></tr><tr><td>

Request Management

 PRB2089828

</td><td>

The stage history is not displayed for a Requested Item when the related request is canceled using the **Cancel Request** UI action

</td><td>

The user should see the full, expandable stage history but only the non-expandable line 'Request canceled' appears.

</td><td>

1.  Log in to the instance as admin or as any user who can order and approve catalog items.
2.  Order a catalog item that requires approval and has a multi-stage fulfillment process.
3.  Approve the request via Approvals or sysapproval\_approver.
4.  Wait/allow the RITM to progress into a later stage, such as 'Fulfillment'.
5.  Open the Request \(sc\_request\) form in Classic UI.
6.  Select the **Cancel Request** UI action.
7.  Confirm the cancellation.

Observe that the Request and Request Item are now 'Closed canceled'.

8.  Navigate to the **Employee Center**.
9.  Open the 'Request Summary' page for the canceled request, or the 'My Request' page for the canceled RITM.

Observe the 'Stage' column/section for the requested item.


 Expected behavior: The stage tracker should show the full, expandable stage history — the same multi-stage list shown before cancellation \(Waiting for Approval, Fulfillment, Awaiting Delivery, Configuration, Delivery, Completed\) — with an expand/collapse toggle available, so the user can see exactly which stages were completed and which stage was active when the request was canceled.

 Actual behavior: Only a single, non-expandable line reading 'Request canceled' is displayed. There is no expand/collapse toggle and no way to view the underlying stage history, and the user cannot tell which stages were completed or which stage was active at the time of cancellation.

</td></tr><tr><td>

Restricted Caller Access \(RCA\)

 PRB2109946

 [KB3229093](https://hi.service-now.com/kb_view.do?sysparm_article=KB3229093)

</td><td>

Update set artifacts imported to Brazil instances are assigned random scopes instead of global

</td><td>

This issue may cause records/artifacts imported via Update Sets to be assigned to the wrong application scope. This occurs when the previous update set applied to an instance on Brazil included Restricted Caller Access \(RCA\) Source Types.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Security Incident Response Workspace

 PRB2069672

</td><td>

Most dashboards are not loading and displayed a 'Page not found' message

</td><td>

This issue occurred after upgrading to the Brazil release.

</td><td>

1.  Open the instance.
2.  Navigate to the Security Incident Response Workspace.
3.  Select the left side dashboard menu item.
4.  Attempt to select a dashboard.

 Observe the 'Page not found' message.

</td></tr><tr><td>

Server-side scripts

 PRB2093303

</td><td>

KittyScript should check the function provenance on a call target

</td><td>

 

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

Service Catalog

 PRB1977691

</td><td>

The search box in the 'SC categories' page is not honoring the dark theme in Service Operations Workspace \(SOW\)

</td><td>

The dark theme is not honored and the search box and text fields appear with a white background. The text the user enters in these fields appears in white, making the text not visible.

</td><td>

1.  Open SOW.
2.  Open any new incident.
3.  Trigger the **Create request** UI action.
4.  Observe that the 'Catalog categories' page is displayed.
5.  Try to search any item name in the search box.

 Expected behavior: The search box is shown with a black background and in white text.

 Actual behavior: The search box is shown with a white background. As a result, user-entered text is not visible.

 Scenario 2:

 Search for the catalog item named 'Standard Laptop'

 Expected behavior: All text input fields are shown in a black background.

 Actual behavior:**Text** fields are shown in a white background, which is not expected.

</td></tr><tr><td>

Service Catalog

 PRB2089751

 [KB3159281](https://hi.service-now.com/kb_view.do?sysparm_article=KB3159281)

</td><td>

Catalog client scripts and UI policies are blocked on requested item \(RITM\)/sc\_task forms for users who can read the record

</td><td>

The resolver throws 'User doesn't have access to the item' and returns no catalog client scripts / UI policies, so none execute on the RITM/sc\_task form, even though the user can fully read the record. Users expect catalog client scripts and UI policies load and execute for any user who has read access to the RITM / sc\_task record. The catalog item User-Criteria entitlement \(canView\) should only gate the catalog ordering context \(sc\_cat\_item / sc\_cart\_item\), not fulfillment records.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Service Catalog Variables

 PRB2072938

</td><td>

The 'Lists and Platform Analytics' visualization shows encrypted responses for record producer variables

</td><td>

The variables in the incident list view should show decrypted values. The issue occurs because the form and the list view retrieve the variable's value in two different ways.

</td><td>

1.  Create an encrypted field configuration on the question\_answer table and **Value** field.
2.  Define a module access policy based on the crypto module of type 'Role'.
3.  Set the target role as snc\_internal and the result as track.
4.  Create a record producer on the incident with one variable.
5.  Create an incident via the record producer.
6.  Add the record producer variable to the incident list view.
7.  Load incident.list.

 Expected behavior: The variables in the list view show decrypted values.

 Actual behavior: The variables in the list view show encrypted values.

</td></tr><tr><td>

Service Portal Core Widgets

 PRB2082183

</td><td>

The **Send** button in the search bar is enabled even when the cursor is pointed outside search bar with no text in it

</td><td>

The **Send** button inside the 'Typeahead search' widget in the Employee Center homepage remains enabled after the search text is cleared and the mouse pointer is moved outside of the **Search** field.

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2070851

</td><td>

The sp-tinymce-editor fails to render on the ESC portal, and ais-ux-bundle corrupts global tinymce object after sp\_min.jsx load

</td><td>

The TinyMCE rich-text editor \(sp-tinymce-editor\) does not render on any ESC portal page that uses it. The 'Add notes' label appears but the editor area is blank. This issue affects WSD Reservation Details \(Add Notes\) and ESC KB Article View \(Add Comment\).

</td><td>

 

</td></tr><tr><td>

Service Portal

 PRB2075083

</td><td>

The ESC portal AI Search placeholder text customization is no longer honored after an Australia upgrade

</td><td>

After upgrading to Australia, the custom placeholder text configured for the ESC Portal search experience is no longer displayed. Instead, the platform displays the new base instance placeholder text \('Ask AI for help or search'\), causing user-configured branding and messaging to be ignored.

</td><td>

1.  Configure a custom placeholder value for AI Search.
2.  Upgrade to Australia.
3.  Open the ESC Portal search experience.

 Expected behavior: The search component continues to honor the configured placeholder values and associated sys\_ui\_message overrides after the upgrade. User customizations are reflected in the UI.

 Actual behavior: The modified placeholder text isn't shown. The base instance placeholder text is displayed instead.

</td></tr><tr><td>

Session Management

 PRB2087070

</td><td>

'glide.gig.client.endpoints' in the deny list causes a 'skipped error' during upgrade and prevents base instance sys properties from being installed

</td><td>

During cloning, if the source instance has glide.gig.client.endpoints sys properties set, and the destination \(target\) does not, this sys property may be copied from source to target. This configuration is instance specified and should not be cloned.

</td><td>

Upgrade Australia.

 Observe the skipped error in the upgrade history.

</td></tr><tr><td>

Software Asset Management

 PRB2100419

</td><td>

The app sn\_audit\_response fails to upgrade to true-up version 2.0.6 due to a scope ID mismatch

</td><td>

2.0.6 declares a dependency on a scope called sn\_audit\_workspace. That scope can't be resolved on this instance because the Audit Workspace app is registered under the scope sn\_audit\_ws. The whole app load aborted, and sn\_audit\_response stayed on 2.0.1.

</td><td>

 

</td></tr><tr><td>

Software Asset Reconciliation

 PRB2071332

</td><td>

A performance issue in which the dedup Job times out after approximately 5 hours

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Software Lifecycles

 PRB2002670

</td><td>

The 'Software Lifecycle Report' job fails when a child product in 'Software Product Parent-Child Relationships' isn't installed

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Stream Connect Core

 PRB2052842

</td><td>

Gen AI logs are not visible for AI Control Tower \(AICT\) executions

</td><td>

The Gen AI logs related to the DARE execution capability had conversations with successful execution tasks, indicating there were LLM calls for the DARE agent.

</td><td>

1.  Open AICT.
2.  Look at the conversation IDs.

 Observe that the Gen AI logs related to the DARE execution capability are not visible.

</td></tr><tr><td>

Stream Connect Core

 PRB2081573

</td><td>

MessageRetryJob never retries undelivered messages whose sc\_topic\_alias resolves to a Hermes topic \(V3 Hermes-via-alias\)

</td><td>

MessageRetryJob.execute\(\) is supposed to retry both Direct Kafka messages and Hermes \(V3, via topic alias\) messages per its own inline comment, 'Try all direct kafka messages and V3 Hermes messages'. It only builds two queries against sys\_undelivered\_messages: sc\_topic\_alias IN \(the set of Direct-Kafka-backed alias sys\_ids returned by SCTopic​Repository.​get​Direct​Kafka​Cluster​Map\(\)​\)​ and sc\_topic\_alias ISEMPTY \(older V2 Hermes messages with no alias at all\).

</td><td>

1.  Create a Stream Connect producer/flow that sends via a sc\_topic\_alias, whose underlying topic is Hermes-backed \(such as SCHermesTopic, not in sys\_kafka\_direct\_topic\).
2.  Force a delivery failure so a row lands in sys\_undelivered\_messages with sc\_topic\_alias populated pointing at that Hermes-backed alias.
3.  Let MessageRetryJob run \(scheduled job in glide-ih-kafka\).

Observe that for execute\(\) \(MessageRetryJob.java:70-82\), the row value sc\_topic\_alias is not in the Direct-Kafka-only set returned by SCTopic​Repository.​get​Direct​Kafka​Cluster​Map\(\)​ \(SCTopic​Repository.​java:​135-​148\)​,​ and sc\_topic\_alias is not empty either, so the row matches neither of the two queries built in execute\(\).


 Observe that the row is never passed into retryMessagesForACluster\(\) and is never resent or removed. It remains in sys\_undelivered\_messages indefinitely across every job run.

</td></tr><tr><td>

System Events

 PRB2080045

 [KB3221356](https://hi.service-now.com/kb_view.do?sysparm_article=KB3221356)

</td><td>

Post-clone event-processing cleanup scripts \(201-204\) fail to run when a user script ahead of them errors out

</td><td>

The post-clone cleanup scripts Delete Processing Framework Triggers \(201\), Deduplicate Queues Post Clone \(202\), Deduplicate Queue Params Post Clone \(203\), and Re Provision Queues Post Clone \(204\) are failing to run. This occurs when a cleanup script at a lower order value errors during the clone. Since the clone cleanup runner stops entirely on the first failure, scripts 201-204 never execute. Event queues are left unprovisioned, backing up hundreds of thousands of events until the missing scripts are run manually via emergency change.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

System Events

 PRB2087104

</td><td>

An uncached sysevent\_queue contributes to a huge volume of periodic queries against the sysevent\_queque table for flow\_engine, auto\_chat\_queue, platform\_analytics\_export queues

</td><td>

This was noticed in Automated Query Caching. Queries are cached against the sysevent\_queue table for the following queues: flow\_engine, auto\_chat\_queue, platform\_analytics\_export queues. They seem to run at a very high volume and frequency.

</td><td>

 

</td></tr><tr><td>

System Events

 PRB2089685

</td><td>

Flow events created with a future TimeStamp are picked up and become stuck in the in-memory queue for processing

</td><td>

This issue causes the in-memory queue to be full, and does not allow other events to be processed.

</td><td>

Create a future event with a targeted node with 'p0'.

 Observe that the event is picked up by the in-memory queue without checking for the **process\_on** field, resulting in the event being picked up and shown in the sys\_nowmq\_node\_stats table. All low priority events are not picked up as high priority events \(p0\), and none of the events are processed.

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

 PRB2054220

</td><td>

Use DMLActionBatcher instead of StatementBatcher to process batched records on import sets

</td><td>

This is a product update.

</td><td>

 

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

ThreadPoolProvider defines three tuning properties for the gateway fixed thread pool: glide.​gateway\_​fixed\_​thread\_​pool.​core\_​size,​ .max\_size, and .queue\_depth. The first two \(fixedCorePoolSize and fixedMaxPoolSize\) override GlideProperty.notify\(\) and call reconcileGatewayFixedPool\(\) on every change, so editing them resizes the live GATEWAY\_FIXED\_THREAD\_POOL immediately. FixedQueueDepthLimit \(backing .queue\_depth\) has no notify\(\) override at all, so a change to this property is never propagated anywhere. The value is read exactly once, at static init, to build the pool's queue. GatewayFixedThreadPool stores it in a private final int fQueueDepthLimit and passes it directly into new Linked​Blocking​Queue&lt;&gt;​\(queue​Depth​Limit\)​.​ Neither the field nor the queue's own capacity can change after construction; GatewayFixedThreadPool exposes no setter for it, and LinkedBlockingQueue has no capacity-change API. GATEWAY\_FIXED\_THREAD\_POOL is public static final and is never recreated, so no live code path re-reads this property short of a full node restart.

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

Transaction Management

 PRB2097102

</td><td>

Disable loanable semaphores by default in Brazil

</td><td>

 

</td><td>

 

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

The db.client.operation.duration metric emit can call into scripting layer from DBI

</td><td>

The issue can occasionally cause increased memory usage or processing thread hangs.

</td><td>

Flush the cache \(preferably the scope provider cache and System Include Scripts cache\).

 Observe that any methods going through DBI close and call into scripting layer.

</td></tr><tr><td>

User Criteria for Service Catalog

 PRB2087796

</td><td>

Scripted user criteria might return stale results via AI Search and aren't cached durably for the Moveworks Search API

</td><td>

 

</td><td>

 

</td></tr><tr><td>

UX Framework

 PRB1973486

</td><td>

Alert for sys\_user\_presence.user access

</td><td>

An error occurs when the user selects the Contact card icon under 'Record Information'.

</td><td>

1.  As a non-admin user, open any interaction or incident in Service Operations Workspace.
2.  Select the **Contact card** icon under 'Record Information'.
3.  Refresh the page.

 Expected behavior: No error occurs.

 Actual behavior: An error alert appears.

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
5.  Select on the **New** action.
6.  Select the interceptor and try creating the new article.
7.  Return to the list view and select the **New** action again.

 Observe that the second time interceptor page is not loading and is blank.

</td></tr><tr><td>

UX Framework

 PRB2061413

</td><td>

Memory leak in builder tabs \(Table Builder, Playbook\)

</td><td>

Opening builder tabs \(Table Builder, Playbook, Flow Designer\) in ServiceNow Studio \(Glider SNS\) and closing them does not reclaim heap memory in the Australia family. Memory after tab close + GC remains at peak level and never returns to baseline. The same steps on the Zurich family produce no leak — memory returns to baseline cleanly.

</td><td>

 

</td></tr><tr><td>

Virtual Agent Designer Legacy

 PRB2066912

</td><td>

The 'Corrective action' AI agent is not working on track/bnowassist DC instance

</td><td>

 

</td><td>

1.  Under the Virtual Topic Designer, search for the topic 'Corrective action creator'.
2.  Open it.
3.  Select the **Test** button

 Observe that it will trigger under the topic.

</td></tr><tr><td>

Virtual Agent

 PRB2051719

</td><td>

Executing the topic from \_na\_max\_wait\_time\_ fails with an exception when transferred chat times out

</td><td>

An error message occurs and an exception appears in the logs.

</td><td>

1.  In Enhanced Chat, transfer to a live agent.
2.  As another agent user, accept the chat.
3.  Transfer the chat to another queue using the /tq quick action.
4.  Do not accept the chat and allow max wait time topic to trigger.
5.  When prompted, select the topic.

 Expected behavior: The topic executes successfully.

 Actual behavior: The message, 'I'm having technical issues and won't be able to continue this conversation' is shown and an exception is in the logs.

</td></tr><tr><td>

Virtual Agent

 PRB2057885

</td><td>

Feedback icons don't show in AI Agent chat messages

</td><td>

When the user hovers over the message bubble, the 'Thumbs Up' and **Thumbs Down** buttons aren't present.

</td><td>

1.  Configure an AI Agent which uses show\_output\_to\_user tool as the first tool.
2.  Run the agent in playground or NAP.
3.  Hover over the message bubble.

 Observe that the **Thumbs Up** and **Thumbs Down** buttons aren't present.

</td></tr><tr><td>

Virtual Agent

 PRB2063992

</td><td>

The user is unable to add a portal to the Conversational AI Assistant

</td><td>

When the user attempts to add the ESC portal to domain one, it is successful. However, when the user attempts to set up the assistant to domain two with Service Portal, it fails and the portal is not set. Errors don't occur in the UI, but when it goes to the next step 'Branding', it fails saying the portal is not set. Errors occur in the logs.

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2073250

</td><td>

A conversation from another domain doesn't work if the user default domain doesn't have access to the current session domain

</td><td>

Whenever there is a hybrid queue into play, the worker impersonates the user and updates the session, but doesn't touch the domain. When impersonated normally, the domain will be the default domain for the user. This might no have access to the conversation because its started in a different domain. When data that is not accessible like in the conversation, the flow fails.

</td><td>

1.  Enable domain separation.
2.  Update any field on a user record.

Observe that once it is updated, the default domain to the user moves to TOP/Default unless specified.

3.  Switch the domain to a different domain \(some sibling domain or a parent domain\).
4.  Start the conversation.

 Observe the responses would not be received for any query.

</td></tr><tr><td>

Virtual Agent

 PRB2076609

</td><td>

The 'Timeout conversations' job fails to close conversations on cross domains

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2078683

</td><td>

The Topic execution is not working if the Nextwave user is in the TOP/Default scope

</td><td>

 

</td><td>

1.  Enable domain separation.
2.  Check the Nextwave service user domain.
3.  Make any update on the user if needed so that the domain gets changed to TOP/Default.
4.  Start a conversation and run a topic.

 Observe that it fails.

</td></tr><tr><td>

Virtual Agent

 PRB2079671

</td><td>

The 'Expire Guest Session Identifier' scheduled job deactivates sys\_cs\_consumer records after the user either manually links or auto-link their Teams account to ServiceNow

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Virtual Agent

 PRB2087473

</td><td>

Bring the tone/persona sys-prop at the assistant level and append the agent\_persona instruction to it

</td><td>

If the configuration attribute isn't 'agent persona', the system appends the agent persona to the prompt if it exists. If the attribute is 'agent persona', it uses the persona or a static fallback if empty.

</td><td>

1.  Bring the sys-prop 'sn\_​nowassist\_​va.​assistant\_​personalization' to the Now Assist deployment configurationtable.
2.  Make the setting available at the assistant level.
3.  Append the **Agent\_persona** field in the Now Assist deployment configurationtable to tone/persona prompt.

 Observe that, when the configurationattribute isn't 'agent persona', the system appends the agent persona to the prompt if it exists. If the attribute is 'agent persona', it uses the persona or a static fallback if empty.

</td></tr><tr><td>

Virtual Agent

 PRB2091209

</td><td>

The Nextwave feature flag is not invalidated on insert/update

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

 PRB2092748

</td><td>

Live agent availability doesn't work once the user selects the **Cancel** button

</td><td>

It shows that no agents are available, even after the user selects the **Cancel** button and the live agent availability should resume.

</td><td>

1.  Start a chat as requestor from the /esc portal.
2.  Have an agent online from another browser.
3.  Connect to a live agent.
4.  Select the **Cancel** button and do not accept the workitem.
5.  Try connecting to the agent again.

 Expected behavior: The live agent transfer should stop just for that interaction when**Cancel** is selected and the live agent availability should start resuming after.

 Actual behavior: Notice that even when the agent is available, it shows that no agents are available. This happens for all the new conversations.

</td></tr><tr><td>

Virtual Agent

 PRB2094745

</td><td>

There's an ArrayIndexOutOfBoundsException in Agent​Tool​M2​MCache.​get​Cache​Value when cache key parts are all empty

</td><td>

AgentToolM2MCache. getCacheValue\(String key\) \(AgentToolM2MCache.java:32-33\) throws 'java.​lang.​Array​Index​Out​Of​Bounds​Exception:​ Index 0 out of bounds for length 0' when key.split\(DELIMITER\) is called on a key composed entirely of delimiter sequences. String.split\(\) strips all trailing empty strings from its result by default. If every field \(sysId, name, agentId, language\) passed into getCacheKey\(...\) is blank, the resulting key contains only delimiter text, and split\(DELIMITER\) collapses to a zero-length array. The subsequent keyParts\[0\] access on line 33 then throws the error.

</td><td>

1.  On an instance with an assistant configured for NextWave/premium chat, add a survey fallback.
2.  Save.
3.  Blank out the survey.
4.  Save.

This creates a record in the sys\_cs\_context\_profile\_tool table with an empty tool column.

5.  Navigate to **Configured Assistant**.
6.  Try to start a conversation.
7.  Expected behavior: The conversation starts correctly
8.  Actual behavior: Handshake fails with an ArrayIndexOutOfBounds exception.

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

 Expected behavior: The text file should open.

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

Ci-chat-components doesn't post a message to the parent window on session-call failure, breaking the documented SSO redirect

</td><td>

Users can embed the Portable VA web-client iframe in the external OpenText front end with SSO. The documented integration has the parent page listen for a message event and redirect to SSO when it receives type SESSION\_CREATED with authenticated false. However, when the session call fails \(401\), the client doesn't post that message \(or any message\) to the parent, so the redirect never fires and the embed loops.

</td><td>

1.  Embed the Portable VA web client iframe in an external page \(OpenText\), using the documented SSO integration that listens for a postMessage and redirects to SSO on type SESSION\_CREATED with authenticated false.
2.  Load it in a context where the session / Consumer Account call returns 401 \(no established session\).

 Observe that the client shows the middle-panel error inside the iframe but posts nothing to the parent window. SESSION\_CREATED \(authenticated false\) never fires, the parent's SSO redirect never runs, and the embed loops.

</td></tr><tr><td>

Virtual Agent Web Client

 PRB2092886

</td><td>

NLU Chat is unusable at 400% zoom

</td><td>

 

</td><td>

1.  Navigate to any standard chat implementation.
2.  Set the browser to 400%.
3.  Select the chat launcher to open the chat.

 Expected behavior: Users should be able to see messages.

 Actual behavior: The chat is unusable because the launcher takes up half the screen, then in the popover the header and input eat the other half.

</td></tr><tr><td>

Vulnerability Response

 PRB2069210

</td><td>

Invalid ACLs in the Exception Management configuration in Configuration Compliance

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Window Manager

 PRB2090196

</td><td>

The closed window still consumes mouse selects after unpinning Otto, which blocks the Polaris contextual menu pin

</td><td>

After opening and closing \(specifically pinning/unpinning\) Otto, its window element remains mounted in the DOM at full size and intercepts selects over whatever page content is underneath it. Its DOM element remains at full size with pointer-events overridden by inner content, instead of collapsing to a 0-size box like the legacy window manager does. This prevents the user from pinning other contextual menus via Polaris in that region of the screen.

</td><td>

1.  Open a Brazil instance.
2.  Open Otto \(Now Assist chat\).
3.  Pin Otto by docking it via a contextual menu/Polaris pin action.
4.  Unpin Otto so that it closes.
5.  With Otto now closed, try to select/pin a different contextual menu in the area of the screen where Otto's \(now invisible\) window used to be.

 Observe that the select is swallowed, and pinning other contextual menus is not possible because the closed Otto window is still consuming mouse selects.

</td></tr><tr><td>

Work Order Management

 PRB2075229

</td><td>

External agents are not able to access wm\_task records after the new query\_range ACL

</td><td>

An error is thrown and the tasks are not appearing.

</td><td>

1.  Open a TD instance.
2.  Impersonate the user 'test.agent1'.
3.  Navigate to **FSMCP**.
4.  Navigate to **My Lists** &gt; **My Tasks** &gt; **Today's Tasks**.

 Expected behavior: Today's tasks \(expected\_start on today\) should be displayed in the list.

 Actual behavior: An error is thrown, 'Part of the query on wm\_task has been ignored because of insufficient access for 'query\_range' operation on wm\_task.expected\_start'. The tasks are also not shown as expected.

</td></tr><tr><td>

Workplace Visitor Management

 PRB2099708

</td><td>

The visitor is using the wrong version in a Brazil base instance

</td><td>

The visitor version has to be 1.19.20 in Brazil, now it is installing v2.

</td><td>

 

</td></tr></tbody>
</table>## Fixes included in Brazil Patch 2

These prior versions contain PRB fixes that are also included with Brazil Patch 2. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Brazil Patch 1 Hotfix 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-1-hf-1.md)
-   [Brazil Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-patch-1.md)
-   [Brazil security and notable fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-security-notables.md)
-   [All other Brazil fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/brazil-all-other-fixes.md)

## Store app versions included in Brazil Patch 2m

<table id="table_amm_mpr_glc"><thead><tr><th>

App name

</th><th>

Version number

</th><th>

Release notes

</th></tr></thead><tbody><tr><td>

@devsnc/behavior-uibtk-media

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/behavior-uibtk-supporting-records

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-caching

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-commons

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-macroponent

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-screen

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-undo-redo

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-uxvalue

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/library-uibtk-ux-value-resolver

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-actionable-list-item

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-builder-in-builder

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-client-state-config-panel

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-conditional-renderer

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-content-tree-picker

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-create-page

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-data-navigator

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-diff-renderer

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-domain-picker

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-draggable-dialog

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-draggable-list

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-editor-header

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-element-context-menu

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-element-navigator

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-element-properties-configuration-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-events-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-experience-assistant

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-extension-point-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-features-catalog-modal

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-form-factor-controls

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-formula-builder

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-icon

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-instance-config-editor

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-is-hidden-property-input

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-json-navigator

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-loader

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-mcp-event-definitions-config-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-mcp-props-config-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-menu-elements

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-minimized-dialogs-dropdown

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-modal

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-param-row

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-placeholder

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-preset-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-props-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-replace-component

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-scope-picker

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-script-config-panel

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-shelf-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-site-map

</td><td>

30.1.1

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-stage-preview

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-stage-scale-controls

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-style-pane

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-style-provider

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-style-select

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-tabs

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-test-values-editor

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-text-link

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-toolbox

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-transaction-alert

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/sn-uibtk-viewport-config-panel

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/uibtk-api

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@devsnc/uibtk-uxf-assets

</td><td>

30.1.3

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@servicenow/sn-ai-engagement-experience

</td><td>

3.8.0

</td><td>

New LUX in-product experience components to support inline variant with improved visual designs.

 -   Resolved auto-refresh issues for sn-agentic-status-card.
-   Resolved issue with AI specialist test component showing an endlessly loading spinner.
-   Rendering issues with LUX components.

</td></tr><tr><td>

@servicenow/sn-builder-core

</td><td>

30.1.12

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@servicenow/sn-component-builder

</td><td>

30.1.12

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@servicenow/sn-controller-builder

</td><td>

30.1.12

</td><td>

UI Builder toolkit plugin for internal use.

</td></tr><tr><td>

@servicenow/sn-preset-builder

</td><td>

30.1.12

</td><td>

UI Builder toolkit plugin for internal use.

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

AI Admin Hub

</td><td>

11.1.3

</td><td>

 

</td></tr><tr><td>

AI Agent Advisor

</td><td>

1.5.1

</td><td>

Security fixes.

</td></tr><tr><td>

AI Agents for AIOps

</td><td>

1.16.1

</td><td>

-   Fixed: Fix REST endpoint ai\_insights/trigger when working in autonomous mode.
-   Cmn\_department record installed by AI Agents for AIOps plugin should be removed.
-   Avoid SRE execution when alert is closed by the AI Specialist.
-   Fix parsing issues in KB skill responses as JSON.
-   During manual assignment to ai worker, unneeded check for 'handle unassigned' is happening.
-   Workflow status marked as error in em\_gai and AI insights lost when autonomous summarization JSON has invalid escape sequences.
-   Run Service Analysis fails on alert\_id input causing 'No record found' error \(4% rate on customer instance\).

 Support Gemma model for AI Search.

</td></tr><tr><td>

AI Agents for CSM - Complaint Case

</td><td>

1.5.2

</td><td>

Fixed: Defect fix to address the cross scope issues.

</td></tr><tr><td>

AI Agents for CSM - Major Issue Management

</td><td>

1.0.0

</td><td>

New: Introduces AI-driven similarity search and case correlation to automatically identify related cases, associate them with major cases, or propose new major case candidates.

</td></tr><tr><td>

AI Agents for Enterprise

</td><td>

1.1.1

</td><td>

Generic LLM model prefixes have been replaced with specific model names for improved clarity and performance: Gemini Flash 3.5 \(formerly gemini\_small\), Claude Haiku 4.5 \(formerly claude\_small\), and GPT 5.4 mini \(formerly gpt\_small\).

</td></tr><tr><td>

AI agents for SLO

</td><td>

2.4.0

</td><td>

-   Fixed 400 errors in the ITOM MCP Server CMDB tools.
-   Fixed an issue where the Reliability domain AI agent didn't always return results from the SLO gap AI agent.

</td></tr><tr><td>

AI Analytics

</td><td>

5.5.2

</td><td>

Fixed: defects.

</td></tr><tr><td>

AI Asset Management

</td><td>

6.3.4

</td><td>

-   Domain separation for lifecycle work items - Users now see only lifecycle requests and tasks within their current domain and child domains in Activity Center and Home views.
-   Onboarding Playbook with dynamic, risk-based execution - Streamline lifecycle task management with intelligent playbook-driven onboarding.

 What's fixed.

 -   Rejection comments now display correctly on AI Systems when an asset is rejected.
-   Status updates during asset rejection are now consistent-rejected change and offboarding requests automatically set to 'Canceled' state.

</td></tr><tr><td>

AI Control Tower

</td><td>

7.1.9

</td><td>

Inventory and Discovery.

 -   Connectors: Trace Collector discovers Tools. Hyperscaler connectors install automatically. Anthropic discovers Agents via Beta APIs and supports MID servers. GCP imports Gemini Enterprise App Agents with clearer errors. Microsoft adds attributes and tag-based discovery. Databricks adds Domain Separation. GitHub discovers organizations, repositories, and Copilot agents, with scheduled imports and Cloud and Enterprise support.
-   AI Gateway: Client based access policies in AI Gateway to limit each MCP client to specific tools on an MCP server.

 GCP Beta API usage UX updated.

 -   AI Discovery Agentic Client support and staging domain fallback.
-   Anthropic false success on Test Connection; LangGraph duplicates and standalone run usage; several GCP issues.

 Govern.

 AI Policy Framework v1.2: AI agent containment \(kill switch\) using policy-based automation.

 -   Playbook and lifecycle fixes in AI Risk and Compliance, and AI Risk and Asset Management.
-   Rejection comments display; rejected requests set to 'Cancelled.'.

 Secure.

 -   In Settings, the Security tab has been restructured into these sub-tabs: Overview, Runtime, Post-runtime, and Security insights. These sub-tabs correspond to metrics they configure, except Security insights. Security insights shows the status of the AICT Security Analyzer agent.
-   In Settings, in the Runtime sub-tab, the link to configure data patterns changed to go to Anonymization policies in Data Privacy.
-   In Settings, in the Post-runtime and Security insights sub-tabs, the user is asked to consent to consumption of assists when enabling settings.
-   In the Post-runtime tab, when you select Configure, you are now redirected to Settings to update your configuration instead of to a side panel.
-   AICT correctness detection is renamed to Correctness detection.
-   The Contained agents list is renamed Agent containment list and you can now filter the list by agent.
-   In Settings, the Data privacy tab shows anonymization disabled for a data pattern. \( PRB2104868 \).
-   Post-runtime tab heatmap is missing hover details and has an empty Provider column. \( PRB2097211 \).
-   In the Post-runtime tab, correctness detection events show JSON in the Description column instead of readable justification text. \( PRB2098772 \).
-   Agent map shows risk and owner data from the wrong instance's agent. \( PRB2094174 \).
-   Overview page load time regressed. \( PRB2093094 \).
-   Managed-asset filtering disabled when an instance doesn't have governed assets, causing all assets to be analyzed. \( PRB2100466 \).

 Monitor.

 -   Direct trace access for usage mismatches.
-   Severity-based grouping of score drops.
-   Agent activity chart filters by top or bottom five metrics.
-   Metric scores and LLM judge reasoning on Session details.
-   Input and output toggle in trace details.
-   Arc traces evaluated at asset level for Agentic Client assets; Tools discovery and evaluation added.
-   Reduced insight noise; widget customization across AICT pages.
-   Redundant session scores removed; Privileged Access Detector shows 0% in red.
-   Custom date selection and duplicate insights.

 Measure.

 -   Functional and non-functional IT defects.
-   Creator metrics for managed and unmanaged AI systems.

 Foundations.

 AINPX UI: AI Gateway access management, runtime security configuration, a Security Insights tab, connector upgrades, and LLM-based deduplication.

 -   EA for AICT domain separation on AI Portfolio widgets.
-   AWH: correct Tool Groups count, MCP sync job errors, and catalog population on new instances.
-   Otto: manufacturer, vendor, and owned\_by details resolve correctly.

 Full details: https://www.servicenow.com/docs/r/release-notes/ai-control-tower-rn.html.

</td></tr><tr><td>

AI Control Tower Core

</td><td>

9.1.2

</td><td>

See AI Control Tower main store listing for the complete release notes. This app is a dependency of the overall AI Control Tower product.

</td></tr><tr><td>

AI Control Tower - Evaluations

</td><td>

4.2.3

</td><td>

-   Direct trace access for AI agent usage mismatches. Users can now go directly to traces where a mismatch was detected between AI agent usage and declared purpose, instead of opening the parent asset record.
-   Severity-based grouping of AI agent quality and safety score drops. A new recommendation groups related score drops across multiple assets by severity level, displaying them on a single card.
-   Expanded agentic AI performance monitoring options. The Monitor agent activity chart now supports filtering by top five lowest or highest performing metrics, or viewing performance for a specific metric.
-   Detailed metric scores and LLM judge reasoning in session details. Users can view a list of lowest scoring metrics and the LLM judge's reasoning in Quality and Safety score cards on the Session details page.
-   Toggle between input and output in trace details. Users can now switch between input and output views when examining trace details.
-   Redundant session scores and aggregate scores have been removed; details are now available inside the scores boxes.
-   The Privileged Access Detector score now displays as 0% in red, reflecting the correct status.
-   Custom date selection issues in the inventory monitor page have been addressed.
-   Discovery issues affecting Agentic Client type assets have been resolved.
-   Duplicate insights have been eliminated.

</td></tr><tr><td>

AI Control Tower for Enterprise AI Foundation

</td><td>

1.9.7

</td><td>

Inventory and Discovery.

 -   Shadow AI: Details on detected AI services, guidance for unknown users and devices, end-user input, an option to hide the UI, and a department block.
-   Connectors: Trace Collector discovers Tools. Hyperscaler connectors install automatically. Anthropic discovers Agents via Beta APIs and supports MID servers. GCP imports Gemini Enterprise App Agents with clearer errors. Microsoft adds attributes and tag-based discovery. Databricks adds Domain Separation. GitHub discovers organizations, repositories, and Copilot agents, with scheduled imports and Cloud and Enterprise support.
-   Shadow AI lifetime aggregations limited to 3 years.
-   GCP Beta API usage UX updated.Shadow AI UI performance and registry filtering.
-   AI Discovery Agentic Client support and staging domain fallback.
-   Anthropic false success on Test Connection; LangGraph duplicates and standalone run usage; several GCP issues.

 Govern.

 -   AI and amp; Data Marketplace: Business users choose from approved use cases and models.
-   AI Policy Framework v1.2: MVP release with kill switch.
-   Playbook and lifecycle fixes in AI Risk and Compliance, and AI Risk and Asset Management.
-   Rejection comments display; rejected requests set to 'Cancelled.'.

 Secure.

 -   AI Security Operator role: Deactivate and reinstate agents without full AI Steward access.
-   AWH for AI Control Tower: Client-Based Access Control \(CBAC\).
-   Top recommendations ranks agents by critical security events.
-   Action required on upgrade: Base Traceloop Warehouse connection removed. Recreate it and its credential if you use Traceloop-based metrics. Sampling and max-skill-call defaults reset.
-   Security tab split into Overview, Runtime, Post-runtime, and Security insights.
-   Renames: 'Correctness detection' and 'Agent containment list.'.
-   Consent required for Post-runtime and Security insights settings.
-   Top recommendations ranks agents by critical security events.
-   Action required on upgrade: Base Traceloop Warehouse connection removed. Recreate it and its credential if you use Traceloop-based metrics. Sampling and max-skill-call defaults reset.
-   Security tab split into Overview, Runtime, Post-runtime, and Security insights.
-   Renames: 'Correctness detection' and 'Agent containment list.'.
-   Consent required for Post-runtime and Security insights settings.
-   Top recommendations ranks agents by critical security events.
-   Action required on upgrade: Base Traceloop Warehouse connection removed. Recreate it and its credential if you use Traceloop-based metrics. Sampling and max-skill-call defaults reset.
-   Security tab split into Overview, Runtime, Post-runtime, and Security insights.
-   Renames: 'Correctness detection' and 'Agent containment list.'.
-   Consent required for Post-runtime and Security insights settings.
-   Four customer-reported bugs, including silent AWS Bedrock block/unblock failures.
-   Multiple fixes across anonymization, heatmaps, agent maps, Overview load time, and CBAC policy names.

 Monitor.

 -   Direct trace access for usage mismatches.
-   Severity-based grouping of score drops.
-   Agent activity chart filters by top or bottom five metrics.
-   Metric scores and LLM judge reasoning on session details.
-   Input and output toggle in trace details.
-   Arc traces evaluated at asset level for Agentic Client assets; Tools discovery and evaluation added.
-   Reduced insight noise; widget customization across AICT pages.
-   Redundant session scores removed; Privileged Access Detector shows 0% in red.
-   Custom date selection and duplicate insights.

 Measure.

 -   Functional and non-functional IT defects.
-   Creator metrics for managed and unmanaged AI systems.

 Foundations.

 AINPX UI: AI Gateway access management, runtime security configuration, a Security Insights tab, connector upgrades, and LLM-based deduplication.

 -   EA for AICT domain separation on AI Portfolio widgets.
-   AWH: correct Tool Groups count, MCP sync job errors, and catalog population on new instances.
-   Otto: manufacturer, vendor, and owned\_by details resolve correctly.

 Full details: https://www.servicenow.com/docs/r/release-notes/ai-control-tower-rn.html.

</td></tr><tr><td>

AI Control Tower for ServiceNow Otto

</td><td>

7.1.2

</td><td>

See AI Control Tower main store listing for the complete release notes. This app is a dependency of the overall AI Control Tower product.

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

AI Data Kit

</td><td>

9.1.6

</td><td>

-   Analyst users no longer see the Save changes button on Active dataset records. Previously, selecting it refreshed the page and showed an error.
-   Text fields in the Edit Records window for datasets are now editable. Previously, all text fields were read-only.

</td></tr><tr><td>

AI Discovery

</td><td>

2.11.2

</td><td>

-   Trace Collector can now discover Tools from incoming traces.
-   Bugs fixed in this release: Agentic Client is now supported by AiDiscoveryAssetManager.
-   Staging domain resolution will now correctly fall back to the session domain when no source group is set, instead of failing when the session domain is global or null.

</td></tr><tr><td>

AI Experience Framework Components

</td><td>

1.6.0

</td><td>

Key features.

 -   Knowledge show KB number before author name.
-   Move copy button to the same line as top actions.
-   Anchor links to sections within a Knowledge article are not redirecting to the specific section.
-   'Article Not Found' error when opening classic UI KB article link in side panel.
-   KB article page: KB article doesn't open in EmployeeWorks app.
-   Catalog item enhancements: show copy button on the same line as top actions.
-   Design updates on Order Guide page for mobile.
-   Order Guide page scrolls horizontally.

</td></tr><tr><td>

AI Experience Framework Components for Setup Hub

</td><td>

1.6.0

</td><td>

Key features.

 -   Source code support for Setup Hub widgets.
-   Fixed the Moveworks Admin Config UI for Headstart save errors.

</td></tr><tr><td>

AI Help Framework

</td><td>

2.0.7

</td><td>

-   Changed: Added fixedVariantInitialLineCount recommended property in AI Native Help backend.
-   Fixed: Field visibility and mandatory validation issues.

</td></tr><tr><td>

AI Insight Engine

</td><td>

4.2.1

</td><td>

AI Insights Framework Outcomes is now translatable column.

</td></tr><tr><td>

AI Metric Engine

</td><td>

2.3.1

</td><td>

Build related changes that does not affect features.

</td></tr><tr><td>

AI Native Experience for AI Control Tower - ServicenowAI

</td><td>

4.0.6

</td><td>

AI Control Tower adds new capabilities across discovery, governance, security, monitoring, and measurement of AI usage.

 Inventory and Discovery.

 Shadow AI Discovery:

 -   Details about the AI service detected, including models used, users, departments, devices, and event data.
-   Guidance on unknown users/devices.
-   End-user input surfaced for AI services detected via ACC.
-   Ability to turn off this UI for data protection.
-   Block capability for departments using an AI service detected via ACC.

 Lifetime aggregations are limited to 3 years.

 Govern.

 AI and amp; Data Marketplace : Streamline the request process for business users by allowing them to select from already approved use cases and models, reducing friction and complexity in submitting requests.

 Secure.

 AI Security Operator role - lets teams delegate agent containment \(deactivate/reinstate\) without granting full AI Steward access.

 -   Smarter Overview recommendations - 'Top Recommendations' now ranks agents by critical security events \(with agent name, event count, threat categories\) instead of mixing in the raw events list; Overview and Post-runtime event lists are now consistent with each other.
-   Four customer-reported bugs Fixed: stale tabs after navigation, 'View source record' misrouting to raw trace data, a hidden Security and Privacy tab in the legacy UI, and silent AWS Bedrock block/unblock failures.
-   Action required on upgrade: the base Traceloop Warehouse connection is Removed: customers using Traceloop-based external AI metrics must recreate the connection and credential; sampling-rate/max-skill-call defaults also reset \(existing Detection-enabled settings are untouched\).

 Monitor.

 -   Arc dependency - Discover and Evaluate Arc traces at Asset Level for assets categorized as 'Agentic Client'.
-   Tools discovery and evaluation.
-   UI design enhancements for metric line graph and amp; session details page.
-   Arc-Mosaic dependency to support InstanceInfoAPI.
-   TL insights enhancements \(Group insights to reduce the noise\).
-   Update EvalPurposeUsage\(Mismatch\) insight to redirect to trace-level view.
-   Add aggregated metric insight \(with categorize data\) with severity-level grouping.
-   Widget customization capability support across ALL AICT pages.

 Measure.

 -   Sub-vendor AI costs: Set a rate for a specific service from an integrated vendor, such as an agent platform. The sub-vendor rate takes precedence over the vendor rate. The vendor rate applies to any usage that doesn't have a sub-vendor rate.
-   Subscription AI costs: Record per-seat subscription costs for integrated and non-integrated vendors. Specify the number of licensed seats, the cost per seat, and the contract dates. Optionally, add a one-time setup fee and distribute it over a set number of months so that it's included in the estimated monthly cost.

 Assign costs to specific services from integrated vendors.

 Include per-seat subscription costs in AI cost tracking.

 For full details, see AI Control Tower release notes.

</td></tr><tr><td>

AIOps AI Specialist

</td><td>

3.0.0

</td><td>

This is the first generally available release of AIOps AI Specialist.

 -   Autonomous alert triage and prioritization for Event Management alerts and alert groups.
-   AI-driven investigation with probable-cause summaries and recommended actions.
-   Automatic alert closure, with separate admin controls for noise-based and investigation-driven closure.
-   Decision rationale and supporting evidence recorded for each action.
-   Integration with Service Operations Workspace.
-   Admin configuration for autonomy levels, scope, and guardrails.

 Known limitations:

 Only one AIOps AI Specialist is supported per instance.

</td></tr><tr><td>

AI Policy Framework

</td><td>

2.0.12

</td><td>

New MVP release of AI Control Tower's Policy Framework and kill switch.

</td></tr><tr><td>

AI Risk and Asset Management for ServiceNow AI

</td><td>

1.7.1

</td><td>

-   Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists, were not working as expected.
-   Rejection comments now display correctly on AI Systems when an asset is rejected.
-   Status updates during asset rejection are now consistent-rejected change and offboarding requests are automatically set to the 'Cancelled' state.

</td></tr><tr><td>

AI Risk and Compliance Integration with Control Tower

</td><td>

23.2.1

</td><td>

Fixed: Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists were not working as expected.

</td></tr><tr><td>

AI Risk and Compliance Management

</td><td>

23.2.1

</td><td>

Fixed: Playbook and lifecycle experiences, including query conditions on the lifecycle tab and decision-table lists were not working as expected.

</td></tr><tr><td>

AI Security and Privacy

</td><td>

6.3.3

</td><td>

See AI Control Tower main store listing for the complete release notes. This app is a dependency of the overall AI Control Tower product.

 -   In Settings, the Security tab has been restructured into these sub-tabs: Overview, Runtime, Post-runtime, and Security insights. These sub-tabs correspond to metrics they configure, except Security insights. Security insights shows the status of the AICT Security Analyzer agent.
-   In Settings, in the Runtime sub-tab, the link to configure data patterns changed to go to Anonymization policies in Data Privacy.
-   In Settings, in the Post-runtime and Security insights sub-tabs, the user is asked to consent to consumption of assists when enabling settings.
-   In the Post-runtime tab, when you select Configure, you are now redirected to Settings to update your configuration instead of to a side panel.
-   AICT correctness detection is renamed to Correctness detection.
-   The Contained agents list is renamed Agent containment list and you can now filter the list by agent.
-   In Settings, the Data privacy tab shows anonymization disabled for a data pattern. \( PRB2104868 \).
-   In the Post-runtime tab, the heatmap is missing hover details and the event list has an empty Provider column. \( PRB2097211 \).
-   In the Post-runtime tab, correctness detection events show JSON in the Description column instead of readable justification text. \( PRB2098772 \).
-   Agent map shows risk and owner data from the wrong instance's agent. \( PRB2094174 \).
-   Overview page load time regressed. \( PRB2093094 \).
-   Managed-asset filtering disabled when an instance doesn't have governed assets, causing all assets to be analyzed. \( PRB2100466 \).

</td></tr><tr><td>

AI Service Graph Connector for Amazon

</td><td>

2.3.4

</td><td>

Improved error messaging.

 -   Performance and scale.
-   SageMaker model cards and model tags are imported again. A previous update had caused these calls to fail with a 'configuration problem in the connector' error.

</td></tr><tr><td>

AI Service Graph Connector for Google

</td><td>

1.5.2

</td><td>

-   Implement user-friendly functional error messaging across GCP SGC data source APIs.
-   Import Gemini Enterprise App Agents.
-   Import Gemini Enterprise App Agents Usage.
-   Import the following additional attributes Platform Name information.
-   Owner / Created by - critical for classification and accountability.
-   Project / Resource ID.
-   Identity / Access information.
-   Original Creation Date.

 Add UX changes for Beta API usage for Gemini Enterprise App.

 -   The connector creates a Consumes::Consumed by relationship between AI Function CIs instead of Depends on::Used by. PRB2086636.
-   Staging table inserts are processed sequentially, causing slow performance when discovering large numbers of Vertex AI assets. PRB2075641.
-   The Gemini Enterprise discovery pipeline creates AI Function-to-Model relationships using the Consumes::Consumed by relationship type instead of Depends on::Used by. PRB2089225.
-   If a single AI asset fails to insert during discovery, the remaining assets in the same discovery run aren't processed. PRB2089224.
-   The Test IAM Permission action doesn't work correctly for connections configured with the JSON key file upload method. PRB2090569.
-   Test Connection fails with an unhandled error, instead of returning a clear error message, when run against an invalid or missing connection. PRB2089222.
-   If a data source template has a missing or deleted data source reference, provisioning stops and the remaining templates aren't provisioned. PRB2089221.

</td></tr><tr><td>

AI Service Graph Connector for Microsoft

</td><td>

3.3.1

</td><td>

-   Discovery of additional Attributes.
-   Tag based discovery.

</td></tr><tr><td>

AI SGC Discovery

</td><td>

2.2.0

</td><td>

AI Discovery plugin installs Hyperscalar connectors automatically. When the AI Discovery plugin is enabled, Hyperscalar connectors are provisioned without manual setup, streamlining integration for customers.

</td></tr><tr><td>

AI Skill Kit

</td><td>

10.2.1

</td><td>

Fixes and Enhancements.

</td></tr><tr><td>

AI Specialists for HR Service Delivery

</td><td>

1.1.1

</td><td>

Fixed: Backend defect fixes, AI agents' prompts refinement, and other minor enhancements.

</td></tr><tr><td>

AI Trace Collector

</td><td>

3.2.2

</td><td>

-   New: Support for hosted agent for New Foundry: We now support Prompt agent \(default\), Hosted agent and External agent \(limited OTEL based only\).
-   Support OAuth integration for New Foundry: We switched New Foundry connector from using AppId and API Key to OAuth credentials to simplify credential management and also because API keys have been deprecated by Microsoft from March 2026. New foundry connector page will now have App Insights OAuth credential, ML Services credential, and an optional resource Id.
-   Resolve Read Quota Exceed issue for GCP Cloud Trace: AI Control Tower now provides improved handling of GCP Cloud Trace read-quota limits. When GCP temporarily throttles trace retrieval because a read quota is exceeded, the Trace Collector uses bounded retry and backoff behavior to improve collection resiliency rather than immediately failing the collection.

 Bugs and defects.

</td></tr><tr><td>

AI Troubleshooting

</td><td>

4.1.7

</td><td>

-   Troubleshoot setup issues for Now Assist in Virtual Agent, AI Search, and Now Assist skills in the Now Assist Admin console.
-   Set up proactive error monitoring to automate checks for execution errors and alert when acceptable threshold is crossed.
-   View actionable list of identified underlying issues for quick problem resolution.

</td></tr><tr><td>

Alert Assist

</td><td>

3.16.3

</td><td>

-   Fixed: Response token limit for skills should be increased from 1000 to 2000.
-   Disable Autonomous Correlation skill running by default.
-   Alert resolution table \(sn\_em\_ai\_alert\_resolution\) - not all alerts correctly flagged as processed by AI.
-   Run Service Analysis subflow is on a wrong priority.
-   A security fix was implemented.

</td></tr><tr><td>

Analytics toolkit

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

app-ai-metric-ui

</td><td>

2.3.1

</td><td>

Build related changes that does not affect features.

</td></tr><tr><td>

Assist Order Management AI Agent

</td><td>

2.1.7

</td><td>

This release contains minor defect fixes.

</td></tr><tr><td>

AWH for AI Control Tower

</td><td>

4.0.4

</td><td>

Client-Based Access Control \(CBAC\) lets administrators manage access by client.

 -   Allowed tools with an empty list no longer return incorrect results in the API.
-   CBAC policy names are now unique across servers.
-   Access Management on DC instances now shows the correct Tool Groups count from the start.
-   The 'Sync MCP Server Registry' job no longer reports 'complete\_with\_errors' for intentionally skipped emoji records.
-   The MCP server catalog is no longer empty on new instances until the first weekly sync.

</td></tr><tr><td>

Chat Summarization for Virtual Agent

</td><td>

1.12.10

</td><td>

Chat summarization responses now display up to 1000 tokens, resolving previous truncation issues for longer outputs.

</td></tr><tr><td>

Cloud Cost Management Advanced

</td><td>

1.1.1

</td><td>

This patch release contains fixes to replace generic model aliases with concrete model identifiers, Genai platform plugin version refresh to 13.2.0, SN AI platform advanced version to 3.2.0 and Otto for CCM version to 1.1.1.

</td></tr><tr><td>

CMDB MCP Server

</td><td>

2.1.0

</td><td>

NewThe Get CI Topology and Get Impacted Items tools use the V2 Impact Analysis agent.

 ChangedGet CI Topology takes a change request or incident number in the task\_number parameter instead of a CI sys\_id in ci\_sys\_id. Update MCP clients to pass task\_number. Get Impacted Items continues to take change\_request\_number.

</td></tr><tr><td>

Content Understanding

</td><td>

7.3.1

</td><td>

-   Document QnA tasks no longer fail when an answer is empty or null. The system now completes the task and records the explanation, ensuring extracted values are written even when answers are missing.
-   Caching for large multipage documents that are partially processed.
-   OCR results retrieval for large documents \( and gt;5MB\).

</td></tr><tr><td>

Contracts Core

</td><td>

3.4.3

</td><td>

 

</td></tr><tr><td>

Conversational Integration with Slack

</td><td>

6.1.6

</td><td>

Fixed: Removed the legacy sidebar from the iframe workspace and the related discuss UI action.Added the granular feedback for positive feedback in the VA Slack integrationFew Defect around citation links, a missing warning message, and a non-functional catalog picker in Slack.

</td></tr><tr><td>

Core Business Suite Advanced for Workplace Services

</td><td>

3.3.5

</td><td>

Resolved defects related to upgrading the WSD application version in Core Business Suite \(CBS\).

</td></tr><tr><td>

Core Business Suite Prime for Workplace Services

</td><td>

3.3.5

</td><td>

Resolved defects related to upgrading the WSD application version in Core Business Suite \(CBS\).

</td></tr><tr><td>

CSM - Advanced

</td><td>

2.2.3

</td><td>

CLAUDE.md file changes \(INTERNAL\).

</td></tr><tr><td>

CSM - Foundation

</td><td>

2.2.3

</td><td>

CLAUDE.md file changes \(INTERNAL\).

</td></tr><tr><td>

CSM - Prime

</td><td>

2.2.3

</td><td>

SysCode change \(INTERNAL\).

</td></tr><tr><td>

Customer Service Management AI agent collection

</td><td>

9.0.2

</td><td>

-   Similar historical case search: Fixed the similar historical case search for the CRM AI Specialist, so it finds and returns similar past cases correctly.
-   Duplicate detection: Enhanced duplicate detection for the CRM AI Specialist. A confirmed duplicate now uses a single duplicate\_detected outcome across the worker state mapping, response template choices, CRM Case AI Agent instructions and the Post Activity Note action. The case closes and the run finishes instead of ending in Awaiting Info.
-   Duplicate detection now runs before sentiment in assess\_case. A duplicate skips sentiment, intent and field prediction. An escalation skips only field prediction.
-   Duplicates are handled in both execution modes. Autopilot posts the customer note and closes the case. Copilot keeps the case closed instead of routing it back to New and reassigning it.
-   The agent no longer waits for a customer reply after a duplicate note, so it doesn't run the follow-up step on a closed case.
-   Dashboard analytics record duplicate\_detected as the closed state.
-   The fetch\_activity\_note\_template and Save Activity Notes tools list the exact allowed states \(solution\_proposed, awaiting\_info, reassign, duplicate\_detected\). The agent now posts the correct customer note for a duplicate instead of the solution-proposed one.
-   Records now resolve correctly when record numbers are duplicated across tables.
-   The Triage cases wrap-up can now update work notes by record number.

</td></tr><tr><td>

Data Grid UI Component

</td><td>

26.0.15

</td><td>

-   Resolved an issue where the group-by label was missing from the Grouped by header.
-   Resolved an issue where Agent Workspace failed to load with sn-datagrid version 25.1.1 or later because of a null translation message in the column expand and collapse aria-label.
-   Resolved horizontal scrolling issues that occurred after using Autofit all columns in the data grid.

 Fixed \(accessibility\):.

 -   Resolved keyboard focus behavior issues by adding accessibility customization options to the data grid component.
-   Resolved a WCAG 1.3.1 accessibility violation in the sn-datagrid component caused by invalid child elements and the aria-busy loader.
-   Resolved an issue where icons did not meet the WCAG 2.2 AA minimum target size requirement \(Success Criterion 2.5.8\).
-   Resolved an issue where keyboard focus landed on the entire table instead of individual cells.

</td></tr><tr><td>

Employee Center

</td><td>

44.4.3

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

Employee Profile

</td><td>

14.3.3

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

Employee Slate \(built for Now Assist\)

</td><td>

1.6.2

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

Enterprise Data Transform

</td><td>

1.0.3

</td><td>

Changed: Subscription review record from ServiceNow Enterprise Asset Management \(com.sn\_eam\) to ServiceNow Otto for Enterprise Asset Management \(com.sn\_eam\_now\_assist\).

</td></tr><tr><td>

Field Service Management AI agent collection

</td><td>

4.2.1

</td><td>

-   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.
-   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.
-   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

FSM - Advanced

</td><td>

2.2.1

</td><td>

-   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.
-   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.
-   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

FSM - Foundation

</td><td>

2.2.1

</td><td>

-   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.
-   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.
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

Goal Framework

</td><td>

4.17.0

</td><td>

-   Align goals and targets to fiscal periods to match your organization's goal and OKR processes.
-   Select a fiscal or Gregorian calendar for goals using a global system property.
-   Check-in frequencies follow the selected fiscal or Gregorian calendar.

</td></tr><tr><td>

Goal Framework for SPM

</td><td>

2.13.0

</td><td>

-   Align goals and targets to fiscal periods to match your organization's goal and OKR processes.
-   Select a fiscal or Gregorian calendar for goals using a global system property.
-   Check-in frequencies follow the selected fiscal or Gregorian calendar.

</td></tr><tr><td>

Google Gemini Spoke

</td><td>

1.6.3

</td><td>

Additional headers in Google Gemini Spoke OEM actions are now sent correctly. This resolves issues where requests failed due to missing headers.

</td></tr><tr><td>

HR Service Delivery Implementation Agents

</td><td>

2.1.1

</td><td>

New: Translation Updates.

</td></tr><tr><td>

Human Resources: Service Portal

</td><td>

44.4.2

</td><td>

Updated to support the latest version of the dependent apps.

</td></tr><tr><td>

Industrial Core

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Industrial Process Manager

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Industrial Workspace Common

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Insights Clustering Utils

</td><td>

3.5.1

</td><td>

Security fixes.

</td></tr><tr><td>

Intelligent Approvals

</td><td>

3.2.2

</td><td>

New: Added support for the latest model \(3.5\) of Google Gemini.

</td></tr><tr><td>

ISA Equipment Model

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

IT Discovery for OT Networks

</td><td>

3.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

ITOM - Prime

</td><td>

1.2.6

</td><td>

New: AIOps AI Specialist - AIOps Specialist is an AI Worker that takes over the first line of alert operations in ServiceNow Event Management. It triages incoming alerts, investigates probable cause using your CMDB, topology, and operational context, and closes noise so your operators can focus on the incidents that need a human.

</td></tr><tr><td>

IT Service Management AI agent collection

</td><td>

12.1.0

</td><td>

Changed\* Gemini 3.5 Flash and Claude Sonnet 4.6 for Engagement skills \* The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. \* The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default. \* The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.Fixed\* Create incident AI agent in Virtual Agent \* The agent now shows a closing message after the user confirms that the issue is resolved.\* Investigate and resolve incidents \* The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.' \* Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.\* Find catalog item AI agent \* The agent now generates a response in AI Agent Studio.\* Incident classification and triage \* The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only. \* The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.\* Post incident report \* Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.\* Change outage assistant AI agent \* The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy. \* When a date is ambiguous, the agent now asks the user to confirm the day and month.\* Suggest configuration items for a change request workflow \* The Configuration Item Suggestion no longer shows and lt;br / and gt; tags.\* Flow Designer \* The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.Removed\* None.

</td></tr><tr><td>

ITSM - Advanced

</td><td>

2.4.3

</td><td>

Changed\* Gemini 3.5 Flash and Claude Sonnet 4.6 model updates \* Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite. \* Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default. \* The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default. \* The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.Fixed\* Create incident AI agent in Virtual Agent \* The agent now shows a closing message after the user confirms that the issue is resolved.\* Investigate and resolve incidents \* The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.' \* Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.\* Find catalog item AI agent \* The agent now generates a response in AI Agent Studio.\* Incident classification and triage \* The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only. \* The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.\* Post incident report \* Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.\* Change outage assistant AI agent \* The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy. \* When a date is ambiguous, the agent now asks the user to confirm the day and month.\* Suggest configuration items for a change request workflow \* The Configuration Item Suggestion no longer shows and lt;br / and gt; tags.\* Flow Designer \* The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.\* Resolve modal in Service Operations Workspace \* Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.\* AI Search Assist for incident record producers \* AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used. \* It now uses the search profile configured for the record producer when one is set.\* Translation fixes addedRemoved\* None.

</td></tr><tr><td>

ITSM Autonomous Workforce

</td><td>

1.3.1

</td><td>

-   Service Desk Managers get a Rate trend chart on the AI Specialist Performance dashboard plotting the durable auto-resolve and coverage rates over time, with each day's incidents a click away.
-   Service Desk Managers get a four-step funnel on the Overview tab, from incidents assigned to eligible groups to incidents durably resolved, with drill-down and cards explaining each rate.
-   Service Desk Managers get a chart of what the service desk did with cross-group reassignment recommendations: adopted, overridden, or awaiting a decision.
-   AI Admins can set the portal that knowledge and catalog links open for requesters, while Service Desk Agents keep platform links in work notes.
-   Requesters see the catalog item variables the AI Specialist submitted in the Solution Proposed comment.
-   Requesters are asked fewer catalog questions, because the AI Specialist fills variables from the incident and the caller's details and shows what it already captured.
-   Requesters receive catalog follow-up questions composed from instruction-mode templates, with the fixed template as a fallback.
-   Service Desk Agents see a knowledge article in Attached Knowledge only once the incident it resolved is closed.
-   Service Desk Managers can apply the Assignment Group and AI Specialist filters together on the All incident outcomes chart.
-   Service Desk Managers on non-English instances see the Catalog tab, funnel, cross-group outcomes, and catalog indicators in their own language, in up to 24 locales.
-   Access control gaps let users or prompt-injected tool calls read records beyond their permissions through the Catalog Agent and the AI Specialist's tools, and let generative AI steps run without checking the triggering user's access.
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
-   Access control gaps let users or prompt-injected tool calls read records beyond their permissions through the Catalog Agent and the AI Specialist's tools, and let generative AI steps run without checking the triggering user's access.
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
-   The Routing journey count cards are gone from the Detailed view, replaced by the Overview funnel.
-   The unused Research depth setting is gone.
-   The Pre resolution condition setting is gone, and incidents are no longer checked against it.

</td></tr><tr><td>

ITSM - Foundation

</td><td>

2.4.3

</td><td>

Changed\* Gemini 3.5 Flash and Claude Sonnet 4.6 model updates \* Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite. \* Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default. \* The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default. \* The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.Fixed\* Create incident AI agent in Virtual Agent \* The agent now shows a closing message after the user confirms that the issue is resolved.\* Investigate and resolve incidents \* The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.' \* Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.\* Find catalog item AI agent \* The agent now generates a response in AI Agent Studio.\* Incident classification and triage \* The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only. \* The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.\* Post incident report \* Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.\* Change outage assistant AI agent \* The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy. \* When a date is ambiguous, the agent now asks the user to confirm the day and month.\* Suggest configuration items for a change request workflow \* The Configuration Item Suggestion no longer shows and lt;br / and gt; tags.\* Flow Designer \* The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.\* Resolve modal in Service Operations Workspace \* Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.\* AI Search Assist for incident record producers \* AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used. \* It now uses the search profile configured for the record producer when one is set.\* Translation fixes addedRemoved\* None.

</td></tr><tr><td>

ITSM L1 AI Specialist

</td><td>

1.3.1

</td><td>

-   Service Desk Managers get a Rate trend chart on the AI Specialist Performance dashboard plotting the durable auto-resolve and coverage rates over time, with each day's incidents a click away.
-   Service Desk Managers get a four-step funnel on the Overview tab, from incidents assigned to eligible groups to incidents durably resolved, with drill-down and cards explaining each rate.
-   Service Desk Managers get a chart of what the service desk did with cross-group reassignment recommendations: adopted, overridden, or awaiting a decision.
-   AI Admins can set the portal that knowledge and catalog links open for requesters, while Service Desk Agents keep platform links in work notes.
-   Requesters see the catalog item variables the AI Specialist submitted in the Solution Proposed comment.
-   Requesters are asked fewer catalog questions, because the AI Specialist fills variables from the incident and the caller's details and shows what it already captured.
-   Requesters receive catalog follow-up questions composed from instruction-mode templates, with the fixed template as a fallback.
-   Service Desk Agents see a knowledge article in Attached Knowledge only once the incident it resolved is closed.
-   Service Desk Managers can apply the Assignment Group and AI Specialist filters together on the All incident outcomes chart.
-   Service Desk Managers on non-English instances see the Catalog tab, funnel, cross-group outcomes, and catalog indicators in their own language, in up to 24 locales.
-   Access control gaps let users or prompt-injected tool calls read records beyond their permissions through the Catalog Agent and the AI Specialist's tools, and let generative AI steps run without checking the triggering user's access.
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
-   The Routing journey count cards are gone from the Detailed view, replaced by the Overview funnel.
-   The unused Research depth setting is gone.
-   The Pre resolution condition setting is gone, and incidents are no longer checked against it.

</td></tr><tr><td>

ITSM MCP Server

</td><td>

3.3.4

</td><td>

Changed: Version upgrades of dependent apps.

</td></tr><tr><td>

ITSM - Prime

</td><td>

2.4.3

</td><td>

Changed\* Gemini 3.5 Flash and Claude Sonnet 4.6 model updates \* Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite. \* Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default. \* The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default. \* The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.Fixed\* Create incident AI agent in Virtual Agent \* The agent now shows a closing message after the user confirms that the issue is resolved.\* Investigate and resolve incidents \* The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.' \* Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.\* Find catalog item AI agent \* The agent now generates a response in AI Agent Studio.\* Incident classification and triage \* The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only. \* The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.\* Post incident report \* Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.\* Change outage assistant AI agent \* The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy. \* When a date is ambiguous, the agent now asks the user to confirm the day and month.\* Suggest configuration items for a change request workflow \* The Configuration Item Suggestion no longer shows and lt;br / and gt; tags.\* Flow Designer \* The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.\* Resolve modal in Service Operations Workspace \* Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.\* AI Search Assist for incident record producers \* AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used. \* It now uses the search profile configured for the record producer when one is set.\* Translation fixes addedRemoved\* None.

</td></tr><tr><td>

Knowledge Center

</td><td>

32.8.4

</td><td>

--- AI Generated Release Notes ---.

 -   Excessive audit records generated by Knowledge Center scan results have been resolved. The system now prevents unnecessary creation of millions of audit and audit delete records.
-   Duplicate Knowledge base entries in the Knowledge Center health list screen have been eliminated. The Knowledge Bases table now displays only unique records and accurately reflects health scores.
-   List editing for Knowledge articles in Knowledge Center is now disabled. Users can no longer modify article lists directly, ensuring data integrity.
-   Health scores on the homepage now display correctly for instances where the advanced plugin is not installed. The aggregation logic is guarded to prevent missing results.

</td></tr><tr><td>

Knowledge Graph

</td><td>

8.4.2

</td><td>

No code changes.

</td></tr><tr><td>

Licensing Engine

</td><td>

6.6.1

</td><td>

Security fix.

</td></tr><tr><td>

Model Context Protocol Server

</td><td>

1.9.5

</td><td>

Improved.

 Breadcrumb navigation, page headings, and field labels on the Create an App and Create Tool pages are now clearly visible in Coral Dark mode.

 Interface strings are more fully localizable: the 'On' label is now disambiguated for translation, and list titles such as 'Servers' are no longer hardcoded.

 Required fields are now indicated in the Add a reference dialog when creating an app.

 Users who hold only the broad MCP user role can no longer create or edit tool definitions. This remains restricted to the tools administrator role.

 The Now Assist admin user role is no longer included in the MCP viewer role.

 Duplicate servers are no longer added to a tool, and duplicate tools to a server, when the records belong to different scopes.

 The Add Roles and Add tool to server dropdowns are no longer active when the current scope differs from the scope of the tool record.

 The Enable/Disable toggle in the list view is no longer intermittently unclickable.

</td></tr><tr><td>

observ-ai-agents-app

</td><td>

6.4.2

</td><td>

-   Prevented cross-service data from appearing in Datadog agent results.
-   Improved reliability of the Dynatrace MCP tools for Kubernetes events and vulnerabilities.

</td></tr><tr><td>

Omnichannel Callback

</td><td>

2.1.1

</td><td>

Fixed: Added the missing translation for the alert message.

</td></tr><tr><td>

Omni-Experience Standard Feature Set

</td><td>

9.2.0

</td><td>

New: Added support for Sidebar in Lux.

</td></tr><tr><td>

Operational Technology Change Management

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Operational Technology Hardware Vulnerability Assessment

</td><td>

4.2.1

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Operational Technology Health

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Operational Technology Incident Management

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Operational Technology Manager

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Operational Technology Vulnerability Response

</td><td>

31.0.2

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

Platform AI Agents and Skills

</td><td>

14.2.5

</td><td>

This release includes internal updates. No customer facing release notes included.

</td></tr><tr><td>

Platform Analytics

</td><td>

9.1.2

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) lost due to refresh-on-return behavior.

</td></tr><tr><td>

Portfolio Planning

</td><td>

8.20.0

</td><td>

-   The Record History tab is now hidden on the substate and WIP limits table forms.
-   Users with the sn\_align\_core.apw\_admin role can now edit and manage demand experiences.
-   Resolved an issue where resources in demands were not displayed based on the user's resource role.
-   Resolved an issue where the demand record page failed to load when users without the demand user role opened a demand with a playbook.

</td></tr><tr><td>

Portfolio Planning Core

</td><td>

5.14.0

</td><td>

-   Added common data models for substates and work-in-progress \(WIP\) limits that Enterprise Agile Planning \(EAP\) and Collaborative Work Management \(CWM\) can share. The following tables were added: sn\_align\_core\_story\_substate.
-   Sn\_align\_core\_story\_kanban\_wip\_limit.

</td></tr><tr><td>

Process Mining

</td><td>

30.7.6

</td><td>

'Launch Process Mining' button in workspaces: The 'Launch Process Mining' button no longer appears on tables that are not task-related. It now shows only where process mining can be used, which reduces clutter and avoids confusion.

 -   Root cause analysis on child entities: We fixed an issue that caused root cause analysis \(RCA\) to fail on child entities in multi-dimensional mining \(MDM\) projects. RCA now completes successfully for child entities.
-   Breakdown percentages on filtered models: We fixed an issue that caused breakdown percentages to display incorrectly when a filter was applied to a model. Percentages now reflect the filtered data accurately.
-   Breakdown filter values after page refresh: We fixed an issue where breakdown filter values showed the grouped activity label after you refreshed the page. Filter values now display correctly after a refresh.
-   Time constraints in rule-based findings: We fixed an issue where time constraints in rule-based findings were not carried over correctly when an instance was upgraded. Your existing findings now keep their time constraints after an upgrade.
-   Mining projects with filtered reference fields: We fixed an issue that caused mining to fail when a project was created with a filter condition on a reference field breakdown. These projects now mine successfully.
-   Access control enforcement in APIs: We now enforce access control lists \(ACLs\) in the Stats API and the GraphQL API. Users can only retrieve data they are permitted to see, which aligns API access with the permissions you have already configured. If any of your integrations rely on these APIs, check that the accounts they use have the required access.

</td></tr><tr><td>

Process Mining Workspace Components

</td><td>

30.5.4

</td><td>

Fix for.

 -   Support for AI Native SKU.
-   Sample mining can be trigged from sub-prod instances which are marked as Closed.

</td></tr><tr><td>

Project Workspace

</td><td>

7.7.4

</td><td>

Fixed: A few workspace defects are fixed as part of this release.

</td></tr><tr><td>

Quote Management Data Model

</td><td>

12.0.4

</td><td>

and bull; Integration Guided Setup and bull; Quote AI Agent and bull; Configuration AI Agent A2A and bull; Renewal pricing for ramped quote lines and bull; Context rules: rules engine enhancements and bull; Dynamic BOM rules authoring enhancements and bull; Translations for CPQ Admin and bull; AI context upload for CPQ Admin and bull; AI context upload for sales persona.

</td></tr><tr><td>

ReleaseOps

</td><td>

2.5.1

</td><td>

-   Commit failures during the Assessment phase are now handled correctly. Previously, the Deployment Request was left deferred at release time. \(PRB2000711\).
-   Communication between ReleaseOps instances no longer fails when mTLS is not enabled on the customer instance. \(PRB2098782\).
-   Instances upgraded to ReleaseOps 2.2.1 \(AS3.Jul\) before the platform reached Australia Patch 4, or to 1.4.0 \(ZS4.Aug\) before Zurich Patch 11, can now use sync messaging. Previously, they could not. \(PRB2095457\).
-   Added missing access control checks on the Stats API and GraphQL Aggregate API calls. \(PRB2095371\).

</td></tr><tr><td>

Resource Management Workspace

</td><td>

5.11.3

</td><td>

-   The allocation summary modal displayed for child user assignments is showing doubled value for parent assignment.
-   Tooltip transaltions for 'Primary action', 'More actions'.

</td></tr><tr><td>

Service Graph Connector for Microsoft Excel

</td><td>

5.0.0

</td><td>

Fixed: Fixed Brazil version compatibility \( PRB2107414 \).

</td></tr><tr><td>

ServiceNow AI Lens

</td><td>

8.2.1

</td><td>

-   Changed: Performance related to form load and authentication improved.
-   The Lens installer download link changed and it now includes the ServiceNow-AI-Lens subfolder.

</td></tr><tr><td>

ServiceNow AI Lens Core

</td><td>

8.2.1

</td><td>

-   Changed: Performance related to form load and authentication improved.
-   The Lens installer download link changed and it now includes the ServiceNow-AI-Lens subfolder.

</td></tr><tr><td>

ServiceNow Arc

</td><td>

1.1.2

</td><td>

-   Windows support.
-   Allow admins to set pre-configured MCP.
-   Granular user controls of M365 scopes.

</td></tr><tr><td>

ServiceNow EmployeeWorks Web App Base

</td><td>

2.5.3

</td><td>

View tasks, requests, and topics from all connected ServiceNow instance in EmployeeWorks.

 See tasks and requests from connected instances in one place. and bull; Browse topics from connected instances with admin settings for handling topic collisions.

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

ServiceNow Otto Conversational Data Collection

</td><td>

10.2.41

</td><td>

PRB2029691 resolved dynamic choice lists not loading properly.

</td></tr><tr><td>

ServiceNow Otto for AI Control Tower

</td><td>

26.0.2

</td><td>

1. Manufacturer/provider details should be resolved from Model Reference; vendor details should be resolved separately, with no synonym overlap between 'vendor' and 'provider'.

 2. Owned\_by details should be resolved from the correct owned\_by field on the asset, with no synonym overlap between 'managed\_by' and 'owned\_by'.

</td></tr><tr><td>

ServiceNow Otto for Cloud Cost Management

</td><td>

1.1.1

</td><td>

This patch release contains fixes to replace generic model aliases with concrete model identifiers and Genai platform plugin version refresh to 13.2.0.

</td></tr><tr><td>

ServiceNow Otto for CSM Complaint Case

</td><td>

2.3.3

</td><td>

No net new features delivered.

</td></tr><tr><td>

ServiceNow Otto for CSM Major Issue Management

</td><td>

1.3.1

</td><td>

 

</td></tr><tr><td>

ServiceNow Otto for Customer Service Management \(CSM\)

</td><td>

17.0.1

</td><td>

No new story or defect development. This release only applies dependency version bumps \(INTERNAL\).

</td></tr><tr><td>

ServiceNow Otto for Digital End-user Experience \(DEX\)

</td><td>

5.3.0

</td><td>

The DEX remediation trigger AI agent now receives the device operating system. Supported remedial actions run on end-user devices instead of being blocked.

</td></tr><tr><td>

ServiceNow Otto for Document Voice

</td><td>

2.0.13

</td><td>

Improved the voice interaction flow.

</td></tr><tr><td>

ServiceNow Otto for Field Service Management

</td><td>

11.2.1

</td><td>

-   FSM AI Native features now support GEMA model as ServiceNow-hosted option. All FSM AI skills and agents have been updated to support the GEMA model, replacing deprecated April and GPT OSS models. Guardian moderation integrations have been validated for compatibility.
-   FSM AI feature gating now supports mixed-SKU customer entitlements. Customers with Pro Plus or Enterprise Plus for FSM retain access to Prime-level AI features even if they hold lower-tier SKUs for other products. Subscription records have been updated to reflect correct product family mappings.
-   FSM AI subscription records updated for Pro Plus / Foundation mixed-SKU mapping. Product Family fields have been populated on all relevant subscription records, ensuring accurate entitlement resolution for mixed-SKU customers.
-   FSM AI Native skills migrated from deprecated April and GPT OSS models to GEMA. All skills previously targeting April or GPT OSS now default to GEMA or other supported models, ensuring continued functionality.
-   Sidebar Summarization \(FSM\) asset subscription record has been removed. The asset subscription record for Sidebar Summarization is no longer available, and associated variable sets are not gated behind FSM Advanced.
-   Now LLM LTS Generic provider configs for Work Order Task Summarization have been deprecated. All dormant configurations referencing deprecated LTS models have been deactivated, with no functional gap introduced.

</td></tr><tr><td>

ServiceNow Otto for IT Operations Management \(ITOM\)

</td><td>

2.10.0

</td><td>

Added the AIOps AI Specialist, now generally available. The specialist triages alerts, investigates probable cause using your CMDB, topology, and operational context, and closes noisy alerts so operators can focus on issues requiring human attention.

</td></tr><tr><td>

ServiceNow Otto for IT Service Management \(ITSM\)

</td><td>

18.1.0

</td><td>

Changed\* Gemini 3.5 Flash and Claude Sonnet 4.6 model updates \* Incident summarization \(New, In progress, Resolved, and Closed\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Record resolution \(resolution notes generation\) now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous alias-based configurations are kept at lower priority. \* Request, requested item, and catalog task summarization now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* Change summarization and change risk explanation now use Gemini 3.5 Flash and Claude Sonnet 4.6 instead of the previous small-model aliases. \* The Change risk assessment Assessment Answers Generator Gemini configuration now uses Gemini 3.5 Flash instead of Gemini 2.5 Flash Lite. \* Release notes generation now uses Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous configurations are kept but are no longer the default. \* The Classify consent and Simplify description skills now use Gemini 3.5 Flash and Claude Sonnet 4.6 by default. The previous Gemini and Claude configurations for these skills are kept but are now inactive and no longer the default. \* The Engagement Message Composer skill now uses Gemini 3.5 Flash and Claude Sonnet 4.6 instead of its previous Gemini and Claude models.Fixed\* Create incident AI agent in Virtual Agent \* The agent now shows a closing message after the user confirms that the issue is resolved.\* Investigate and resolve incidents \* The Get relevant knowledge articles tool now returns knowledge article results on instances where the knowledge semantic index configuration differs from the default names. Previously it returned 'No information found.' \* Investigate and recommend incident agents no longer fail with 'Error while finding catalog items' when other plugins, such as Intelligent Approval, add more records.\* Find catalog item AI agent \* The agent now generates a response in AI Agent Studio.\* Incident classification and triage \* The Categorize ITSM incident AI agent no longer displays the caller's CI. It now covers category and subcategory only. \* The Get Incident and relevant major incidents and problems tool now uses the single \[RA-ITSM\] AI Search Profile when it retrieves similar incidents.\* Post incident report \* Line breaks in the Post Incident Report sections are now preserved when they are written to the incident Overview field.\* Change outage assistant AI agent \* The agent now converts dates entered in the user's date format to ISO 8601 before passing them to its tools. Previously the Validate planned start and end date and Create outage tools returned errors for users with a date format such as MM-dd-yyyy. \* When a date is ambiguous, the agent now asks the user to confirm the day and month.\* Suggest configuration items for a change request workflow \* The Configuration Item Suggestion no longer shows and lt;br / and gt; tags.\* Flow Designer \* The application no longer deletes a global Flow Designer complex object. Previously flows could start failing after the application was installed.\* Resolve modal in Service Operations Workspace \* Hyperlinks pasted into Additional comments when resolving an incident are now kept as clickable links.\* AI Search Assist for incident record producers \* AI Search Assist now returns a no-response result when it produces no answer, so the AI Search fallback results are used. \* It now uses the search profile configured for the record producer when one is set.\* Translation fixes addedRemoved\* None.

</td></tr><tr><td>

ServiceNow Otto for Knowledge Management

</td><td>

32.8.5

</td><td>

--- AI Generated Release Notes ---.

 The 'Mark as Resolved' action in the 'All Knowledge Gaps' section of the Knowledge Center now functions as expected. Users can reliably resolve knowledge gaps, and descriptive labels for selected groups have been corrected.

</td></tr><tr><td>

ServiceNow Otto for Lux Builder

</td><td>

1.0.14

</td><td>

Initial release.

 - Create and update widgets through ServiceNow Otto, powered by a new agent orchestrator that makes the experience truly conversational.

</td></tr><tr><td>

ServiceNow Otto for OT Service Management

</td><td>

3.1.6

</td><td>

Fixed: Updated metadata.

</td></tr><tr><td>

ServiceNow Otto for Platform

</td><td>

13.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Advanced

</td><td>

3.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Foundation

</td><td>

3.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Platform Prime

</td><td>

3.2.0

</td><td>

Application captures updated plugin/app dependencies.

</td></tr><tr><td>

ServiceNow Otto for Setup

</td><td>

6.1.1

</td><td>

Premium chat is the enhanced Otto chat experience that coordinates AI agents and skills behind the scenes to complete multi-step tasks.

 -   ServiceNow Otto for Setup now runs exclusively on Premium chat. Hierarchical Agents have been disabled, along with the related Hierarchical Agents infrastructure and conversion artifacts.
-   ServiceNow Otto for Setup requires Premium chat. Customers who don't have Premium chat enabled see a banner prompting them to turn it on, with a Go to settings button that links directly to the settings page.

</td></tr><tr><td>

ServiceNow Otto for Setup Core

</td><td>

5.1.1

</td><td>

Premium chat is the enhanced Otto chat experience that coordinates AI agents and skills behind the scenes to complete multi-step tasks.

 -   ServiceNow Otto for Setup now runs exclusively on Premium chat. Hierarchical Agents have been disabled, along with the related Hierarchical Agents infrastructure and conversion artifacts.
-   ServiceNow Otto for Setup requires Premium chat. Customers who don't have Premium chat enabled see a banner prompting them to turn it on, with a Go to settings button that links directly to the settings page.

</td></tr><tr><td>

ServiceNow Otto for Software Asset Management \(SAM\)

</td><td>

13.0.0

</td><td>

Publisher and product normalization during entitlement import is now more accurate. AI automatically searches and reviews potential matches from the SAM Content Library to resolve normalization errors quickly, reducing manual reconciliation work.

</td></tr><tr><td>

ServiceNow Otto for Sourcing and Procurement Operations \(SPO\)

</td><td>

11.0.2

</td><td>

Changed: SPO MCP Server tools now carry standard MCP tool annotations \(read-only and destructive hints\), and the execute-task-action tool supports idempotency.

</td></tr><tr><td>

ServiceNow Otto for Strategic Portfolio Management

</td><td>

9.13.0

</td><td>

-   The Target Generation skill now supports fiscal calendar periods. Generated targets include only the check-in frequencies supported by the active calendar. Unsupported or empty values are replaced with the calendar's default frequency.
-   Target forms, AI target generation, Goal Insights, actual value automation, and check-in history now support fiscal calendars: Target forms offer only the check-in frequencies that are valid for the active calendar, with defaults based on the calendar type. The available frequencies update automatically when target dates change.
-   Goal Insights and actual value automation correctly handle fiscal period history and boundaries, including time zone edges.
-   Check-in history records use generated fiscal periods, and imports accept Period as a check-in frequency.

</td></tr><tr><td>

ServiceNow Otto for Telecommunications Service Management

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent

</td><td>

24.0.4

</td><td>

-   New: Admins can now configure advanced voice assistant behaviors through a unified user interface. Admins can enable or disable user interruption management, utterance labeling, transfer deflection, conversation cache, threat detection, dynamic voice pacing, agent matching, and live transfer safeguards directly in the admin interface. Each feature includes editable prompts and settings for granular control.
-   Admins can now enhance the Language and Voice admin page with improved layout and controls. The updated page covers all relevant states, supports auto-populated welcome messages when a secondary language exists, and exposes a dropdown for adding secondary languages. The 'What is a welcome message?' section is now presented as an accordion.
-   Admins can now adjust bot pacing \(TTS response speed\) in advanced settings. The response speed slider allows selection from slower to faster, with values stored for each assistant.
-   Admins can now link to UI16 condition setup for Promoted Items from the Assistant edit flow. A direct link enables admins to add conditions for Promoted Items, automatically adjusting their order based on defined criteria.
-   Admins can now pull persona customization data for audit purposes. Instance analyzer exports assistant persona and default persona values for all customer instances in a structured format.
-   Admins can now enable voice mode in Chat UI across all assistant deployments. A new configuration option allows the voice mode button to be shown for all assistants.
-   Admins can now test DTMF input in the Testing UI. During active voice mode test calls, a keypad icon opens a popup with a standard 12-key layout. Keypad input is sent as tones and displayed in the test transcript, supporting both single and multi-language scenarios.
-   Admins can now add omni agents alongside voice agents in the add voice agents modal and landing page. The interface supports adding both agent types for expanded coverage.

 Changed

 -   Admins experience improved user interface for Language and Voice page configuration. The welcome message auto-populates in English when a secondary language is present, the opening message and language input selection sections are updated, and the '+Add language' button is replaced by a dropdown.
-   Testing UI transcript bubbles have updated styling. Bubble padding is reduced, bubble size is wider, colors match the latest requester experience, and timestamp size is decreased for improved readability.
-   Testing UI now alerts when no AI agents are linked and moves the 'Switch to voice mode' banner to a tooltip. The interface provides clearer feedback and guidance during testing.
-   Admin Test UI now sends authentication tokens via request headers. This change improves authentication reliability during testing.

 Fixed:

 -   Positive feedback header for Virtual Agent now matches the preview shown in Assistant Designer.
-   Conversation history is now correctly flushed before applying sensitivity filters, ensuring accurate filtering and transcript management.

</td></tr><tr><td>

ServiceNow Otto for Virtual Agent Configurations

</td><td>

19.0.4

</td><td>

Fixed: Defect fixes.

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

Setup Hub

</td><td>

4.1.1

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

Setup Hub Common

</td><td>

6.1.2

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

Setup Hub Config

</td><td>

6.1.1

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

Setup Hub Content

</td><td>

6.1.1

</td><td>

No new features or updates were released in November.

</td></tr><tr><td>

sn-app-analytics-center

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-analytics-workflow-kpi

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-analytics-workflow-source

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-kpi-details

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-chart-drilldown-configuration

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-component-builder

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-config-panel

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-config-panel-section-message

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-create-dashboard-modal

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-create-indicator-modal

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-dashboard-categories

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-data-visualization-wrapper

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-divider

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-dynamic-renderer

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-export-email-composer

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-export-modal

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-info-content

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-info-panel

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-insights-panel

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-library-recommendation-widgets

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-saved-data-visualization

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-scheduled-export

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-share-dialog

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-components-share-info

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-app-par-nacm-component

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-dashboard

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-dashboards-view

</td><td>

30.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-nlq-analytics

</td><td>

30.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-nlq-query-input

</td><td>

30.2.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

sn-viz-designer

</td><td>

9.1.1

</td><td>

-   Additional filter condition in 'Group by' filter broken in bar chart visuals.
-   Technical dashboard state \(filters and other preferences\) is lost due to refresh-on-return behavior.

</td></tr><tr><td>

Software Asset Management

</td><td>

5.1.3

</td><td>

This release includes the following:

 Adds groundwork for the AI reclamation specialist capability.

 Resolves domain separation defects.

 Fixes Microsoft Per-Server license calculations for retired or install-less cluster VMs.

</td></tr><tr><td>

Software Asset Management AI Advanced

</td><td>

2.8.0

</td><td>

Publisher and product normalization during entitlement import is now more accurate. AI automatically searches and reviews potential matches from the SAM Content Library to resolve normalization errors quickly, reducing manual reconciliation work.

</td></tr><tr><td>

Software Asset Management AI Prime

</td><td>

2.8.0

</td><td>

Publisher and product normalization during entitlement import is now more accurate. AI automatically searches and reviews potential matches from the SAM Content Library to resolve normalization errors quickly, reducing manual reconciliation work.

</td></tr><tr><td>

SPM Planning Attributes Core

</td><td>

1.19.2

</td><td>

Added translations for message in Project Checklist tab in Project workspace.

</td></tr><tr><td>

SPO - Foundation

</td><td>

2.0.2

</td><td>

Changed: SPO MCP Server tools now carry standard MCP tool annotations \(read-only and destructive hints\), and the execute-task-action tool supports idempotency.

</td></tr><tr><td>

SPO - Prime

</td><td>

2.0.2

</td><td>

Changed: SPO MCP Server tools now carry standard MCP tool annotations \(read-only and destructive hints\), and the execute-task-action tool supports idempotency.

</td></tr><tr><td>

Strategic Planning

</td><td>

4.20.0

</td><td>

-   Enterprise Agile Planning: Set work-in-progress \(WIP\) limits for each story state to control team workload.
-   View the story count for each state on boards, with a warning when a state reaches its WIP limit.
-   Optionally block stories from moving into a state that has reached its WIP limit.
-   Define custom substates for teams. Agile release train \(ART\) rollups continue to work with custom substates.
-   Combine Scrum and Kanban teams within a single ART.
-   Select only valid check-in frequencies for the fiscal calendar when adding or editing a target. The frequency defaults to the most granular option other than Weekly, and a message explains why a save is blocked.
-   View goal and target grid columns based on fiscal periods. Stale targets are locked, display no values, and cannot be edited.
-   Receive check-in reminders 5 days in advance for targets with a Period check-in frequency. This lead time is set in both the default configuration and the out-of-the-box system property. On instances with a customized property, add period to the property value to enable these reminders.
-   The applicable date range and time scales for fiscal planning are calculated each time a target is submitted. The Quarterly time scale is not available for 13-period fiscal calendars.

</td></tr><tr><td>

Strategic Portfolio Management - Advanced

</td><td>

1.3.2

</td><td>

Added AI Native SKU support for SPM Advanced, enabling access to AI-powered Strategic Portfolio Management features.

</td></tr><tr><td>

Strategic Portfolio Management - Prime

</td><td>

1.2.3

</td><td>

Added AI Native SKU support for SPM Prime, enabling access to AI-powered features, workflows, and automation.

</td></tr><tr><td>

Subscription Management v2

</td><td>

6.6.1

</td><td>

Security fix.

</td></tr><tr><td>

Telecommunications Advanced

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

Telecommunications Foundation

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

Telecommunications Prime

</td><td>

2.5.2

</td><td>

No major changes, defect fixes and performance improvements.

</td></tr><tr><td>

Third-party Risk Management Prime

</td><td>

23.1.0

</td><td>

-   Changed: Updated AI model configuration to support Gemma 4 26B A4B for issue recommendation and summarization skills.
-   Updated skill configuration prompts for TPRM issue summarization with Now LLM Generic model.
-   Updated AI asset subscription records to support Mixed AI Native SKU licensing.

</td></tr><tr><td>

UI Builder

</td><td>

30.1.12

</td><td>

This patch release contains fixes for the issues listed below.

 -   Updated prompt text in list visualization.
-   Route loading pulls full page records for every screen, causing out-of-memory errors.
-   Security and access control updates.

</td></tr><tr><td>

Value dashboard for AI Control Tower

</td><td>

8.0.1

</td><td>

-   Fixes functional and non functional IT defects in this release.
-   Support creator metrics data for both managed and unmanaged ai system with the support of include in dashboard flag.

</td></tr><tr><td>

Value Engine

</td><td>

8.0.1

</td><td>

Fixes functional and non functional IT defects in this release.

 Support creator metrics data for both managed and unmanaged ai system with the support of include in dashboard flag.

</td></tr><tr><td>

Virtual Agent API

</td><td>

4.4.4

</td><td>

Fixed: Added isClickable and linkHref to carousel options for non-conversational catalog items in the synthesized response to make them clickable.

</td></tr><tr><td>

Workplace Visitor Management

</td><td>

1.19.23

</td><td>

Fixed: Resolved issue where Kiosk host look up would not return results if Visitor Identity was not installed.

</td></tr></tbody>
</table><table id="table_twd_3dr_glc"><tbody><tr><td>

App name

</td><td>

Version

</td><td>

Last updated

</td></tr><tr><td>

@devsnc/behavior-form-intent-translator

</td><td>

29.0.9

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/behavior-list-intent-translator

</td><td>

29.0.9

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/behavior-ui-interaction

</td><td>

30.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

@devsnc/sn-customer-activity

</td><td>

30.5.1

</td><td>

2026-07-09

</td></tr><tr><td>

@devsnc/sn-customer-information

</td><td>

25.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/sn-customer-information

</td><td>

25.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/sn-customer-information

</td><td>

25.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/sn-customer-information

</td><td>

25.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/sn-devops-pipeline

</td><td>

21.0.5

</td><td>

2022-08-04

</td></tr><tr><td>

@devsnc/sn-feedback

</td><td>

2.0.0

</td><td>

2025-12-11

</td></tr><tr><td>

@devsnc/sn-help-setup

</td><td>

30.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

@devsnc/sn-interaction-builder

</td><td>

30.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

@devsnc/sn-list-selector

</td><td>

26.1.3

</td><td>

2026-03-12

</td></tr><tr><td>

@devsnc/sn-par-calendar-connected

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@devsnc/sn-ui-interaction-modals

</td><td>

30.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

@devsnc/sn-vtb

</td><td>

26.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

@now-par-components/macroponent-provider

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-additional-group-by

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-breakdown-relation

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-breakdowns

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-chart-size

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-color-selector

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-colors

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-data-sources

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-date-input

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-dot-walk

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-draggable-list

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-duration-format

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-filter-per-metric

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-group-by

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-highlight-field

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-metricbase

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-metrics

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-number-format

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-pillar

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-popover

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-ranges

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-refresh-frequency

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-scorecard-aggregates

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-scorecard-metrics

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-toggle

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-trend-by

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-visualization-controls-section

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-visualization-header

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@now-par-components/sn-par-widget-header

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-score

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-bar

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-boxplot

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-dial

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-gauge

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-navigator

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-pie

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-sparkline

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/now-vis-timeseries

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

@servicenow/sn-enhanced-content-editor

</td><td>

33.1.6

</td><td>

2026-10-08

</td></tr><tr><td>

360 degree relationship visualization

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

ACC Admin Workspace

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Access Analysis AI Agents

</td><td>

1.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Access Analyzer

</td><td>

6.2.1

</td><td>

2026-07-09

</td></tr><tr><td>

Access Management Automation

</td><td>

2.1.0

</td><td>

2023-12-07

</td></tr><tr><td>

Access Management Flow Wizards

</td><td>

1.0.1

</td><td>

2021-09-16

</td></tr><tr><td>

Accounts Payable Invoice Processing

</td><td>

13.2.7

</td><td>

2026-09-10

</td></tr><tr><td>

Accounts Payable Operations integration with Document Intelligence

</td><td>

13.2.5

</td><td>

2026-09-10

</td></tr><tr><td>

Accounts Payable Operations Integration with SAP

</td><td>

3.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Accounts Payables Operations integration with Ariba

</td><td>

0.2.0

</td><td>

2025-12-11

</td></tr><tr><td>

Accounts Payables Operations Integration with Coupa

</td><td>

1.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Accounts Payables Operations integration with Oracle

</td><td>

2.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

ACL Assessment for Reports

</td><td>

3.1.2

</td><td>

2025-01-30

</td></tr><tr><td>

Action Status Automation

</td><td>

2.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Activity Timer

</td><td>

2.0.3

</td><td>

2026-06-16

</td></tr><tr><td>

Activity Timer Reporting

</td><td>

26.2.7

</td><td>

2026-05-05

</td></tr><tr><td>

Admin Center

</td><td>

6.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Admin Experience for Hardware Asset Management

</td><td>

1.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Admin Experience Framework

</td><td>

5.3.0

</td><td>

2026-03-12

</td></tr><tr><td>

Admin Workspace for Service Providers \(SPs\)

</td><td>

1.1.4

</td><td>

2025-07-31

</td></tr><tr><td>

Administration for Security Exposure Management

</td><td>

30.7.1

</td><td>

2026-10-08

</td></tr><tr><td>

Adobe Experience Platform Spoke

</td><td>

2.2.0

</td><td>

2025-01-02

</td></tr><tr><td>

Adobe Sign Spoke

</td><td>

2.10.1

</td><td>

2026-08-07

</td></tr><tr><td>

Adoption Blueprint for Technology Excellence

</td><td>

1.5.0

</td><td>

2024-08-01

</td></tr><tr><td>

Advanced AI Search Management Tools

</td><td>

8.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

Advanced Appointment Booking

</td><td>

30.1.6

</td><td>

2026-09-10

</td></tr><tr><td>

Advanced Approval Management

</td><td>

2.7.0

</td><td>

2026-10-08

</td></tr><tr><td>

Advanced Promotion Engine

</td><td>

4.2.7

</td><td>

2026-08-07

</td></tr><tr><td>

Advanced Recommended actions for ITSM

</td><td>

8.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Advanced Response Automation for Smart assessments

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Advanced Work Assignment for CSM

</td><td>

1.0.4

</td><td>

2026-03-12

</td></tr><tr><td>

Advanced Work Assignment for Legal Service Delivery

</td><td>

1.2.1

</td><td>

2026-07-09

</td></tr><tr><td>

Advanced Work Assignment for Source-to-Pay Operations

</td><td>

3.1.1

</td><td>

2025-12-11

</td></tr><tr><td>

Advanced Work Assignment for Supplier Lifecycle Operations

</td><td>

10.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

AES Application Object Templates

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

AES Application Object Wizard Components

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

AES Catalog Builder

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Catalog Builder Wizard

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Decision Table Builder Templates

</td><td>

4.0.0

</td><td>

2023-02-02

</td></tr><tr><td>

AES Decision Table Builder Wizard

</td><td>

4.0.0

</td><td>

2023-02-02

</td></tr><tr><td>

AES Flow Templates

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Flow Wizards

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Mobile Templates

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Mobile Wizards

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Notification Builder Component

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Portal UI Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Role Builder

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Role Builder Component

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Table Builder Wizard

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES UI Template Wizards

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

AES Workspace UI Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Agency Support Model

</td><td>

4.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Agency Support Model

</td><td>

4.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Agent Client Collector for Investigation

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Agent Client Collector for Visibility Content

</td><td>

2.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Agent Client Collector Framework

</td><td>

7.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Agent Client Collector Log Analytics

</td><td>

3.10.3

</td><td>

2026-06-16

</td></tr><tr><td>

Agent Client Collector Monitoring

</td><td>

3.18.2

</td><td>

2026-07-09

</td></tr><tr><td>

Agent Client Collector Spoke

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Agent Forecast

</td><td>

5.7.2

</td><td>

2026-06-16

</td></tr><tr><td>

Agent Messaging Component

</td><td>

3.0.17

</td><td>

2026-03-12

</td></tr><tr><td>

Agent Workspace for HR Case Management

</td><td>

4.6.4

</td><td>

2026-09-10

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agent-Initiated Messaging Interface

</td><td>

1.0.22

</td><td>

2026-03-12

</td></tr><tr><td>

Agentic Contact Center for Banking

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Agentic Contact Center for Banking

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Agentic Contact Center for Insurance

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Agentic Contact Center for Insurance

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Agentic Usage Overview Dashboard

</td><td>

1.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

Agile Development v2

</td><td>

1.1.0

</td><td>

2023-02-02

</td></tr><tr><td>

Agile Integrations Common

</td><td>

1.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Aha! Spoke

</td><td>

1.9.1

</td><td>

2026-08-07

</td></tr><tr><td>

AI Agent Topology Mapping

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

AI agents and skills for Quote Management

</td><td>

3.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

AI Agents for ACC

</td><td>

1.0.3

</td><td>

2026-04-09

</td></tr><tr><td>

AI Agents for Core Business Suite

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

AI Agents for Core Business Suite

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

AI Agents for Customer Success Management

</td><td>

2.7.22

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Discovery

</td><td>

3.2.2

</td><td>

2026-09-10

</td></tr><tr><td>

AI Agents for Domain Separation

</td><td>

1.0.5

</td><td>

2026-04-09

</td></tr><tr><td>

AI Agents for Employee Experience

</td><td>

2.3.4

</td><td>

2026-08-07

</td></tr><tr><td>

AI Agents for Health and Safety

</td><td>

1.4.3

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Health Log Analytics

</td><td>

2.7.2

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for HR Service Delivery

</td><td>

7.4.3

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for ITAM

</td><td>

5.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Meetings

</td><td>

1.0.11

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Retail Service Management

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

AI Agents for Service Exchange Provider

</td><td>

1.1.12

</td><td>

2026-08-13

</td></tr><tr><td>

AI agents for Synthetic Monitoring

</td><td>

1.4.4

</td><td>

2026-07-09

</td></tr><tr><td>

AI Agents for Talent

</td><td>

6.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Telecommunications, Media and Technology

</td><td>

6.3.2

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Telecommunications, Media and Technology

</td><td>

6.3.2

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents for Universal Request

</td><td>

1.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

AI Agents for Workplace Service Delivery

</td><td>

3.3.12

</td><td>

2026-10-08

</td></tr><tr><td>

AI Agents Platform Usecase

</td><td>

1.0.5

</td><td>

2025-03-12

</td></tr><tr><td>

AI Authoring for Catalog Builder

</td><td>

8.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

AI Case Management

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

AI Dashboard Insights

</td><td>

1.3.4

</td><td>

2026-08-07

</td></tr><tr><td>

AI Data Explorer

</td><td>

5.2.11

</td><td>

2026-10-15

</td></tr><tr><td>

AI Desktop Actions

</td><td>

7.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

AI Desktop Actions Core

</td><td>

7.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

AI Enhanced Recommended Actions

</td><td>

1.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

AI Experience Framework

</td><td>

1.4.3

</td><td>

2026-10-29

</td></tr><tr><td>

AI Experience Framework Skills

</td><td>

1.4.4

</td><td>

2026-09-10

</td></tr><tr><td>

AI features for Deal Registration

</td><td>

1.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

AI for document designer

</td><td>

23.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

AI Platform skills

</td><td>

3.2.2

</td><td>

2026-09-10

</td></tr><tr><td>

AI Readiness Evaluation

</td><td>

1.5.2

</td><td>

2026-09-10

</td></tr><tr><td>

AI Risk and Compliance Content

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

AI sales activity association

</td><td>

1.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

AI Search Admin Console

</td><td>

9.2.4

</td><td>

2026-09-04

</td></tr><tr><td>

AI Search for Customer Portals

</td><td>

1.2.2

</td><td>

2026-08-07

</td></tr><tr><td>

AI Search RAG

</td><td>

7.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

AI Search Spoke

</td><td>

2.0.3

</td><td>

2023-09-20

</td></tr><tr><td>

AI Security Common

</td><td>

1.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

AI Security Exposure Management

</td><td>

2.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

AI Service Graph Connector for Anthropic

</td><td>

2.0.7

</td><td>

2026-08-07

</td></tr><tr><td>

AI Service Graph Connector for Databricks

</td><td>

1.0.8

</td><td>

2026-08-13

</td></tr><tr><td>

AI Service Graph Connector for HuggingFace

</td><td>

1.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

AI Service Graph Connector for IBM

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

AI Service Graph Connector for LangGraph

</td><td>

1.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

AI Service Graph Connector for Moveworks

</td><td>

2.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

AI Service Graph Connector for n8n

</td><td>

1.0.2

</td><td>

2026-04-09

</td></tr><tr><td>

AI Service Graph Connector for OCI

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

AI Service Graph Connector for OpenAI

</td><td>

1.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

AI Service Graph Connector for Prisma AIRS

</td><td>

1.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

AI Service Graph Connector for Salesforce

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

AI Service Graph Connector for Snowflake

</td><td>

2.0.5

</td><td>

2026-07-09

</td></tr><tr><td>

AI slot-filling for catalog items

</td><td>

1.4.5

</td><td>

2026-08-07

</td></tr><tr><td>

AI Specialists for Security Incident Response

</td><td>

1.0.10

</td><td>

2026-09-10

</td></tr><tr><td>

AI Websearch

</td><td>

4.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

AIOps Dashboards

</td><td>

26.5.2

</td><td>

2026-08-07

</td></tr><tr><td>

AIOps Experience

</td><td>

27.2.24

</td><td>

2026-09-10

</td></tr><tr><td>

AIS ZTSD Gemma

</td><td>

1.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

Alert Rules Management

</td><td>

18.16.4

</td><td>

2026-09-10

</td></tr><tr><td>

Alumni Center

</td><td>

4.3.1

</td><td>

2026-08-07

</td></tr><tr><td>

Amazon Alexa Spoke

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Amazon Bedrock Spoke

</td><td>

1.6.0

</td><td>

2026-10-08

</td></tr><tr><td>

Amazon CloudWatch Spoke

</td><td>

1.0.2

</td><td>

2022-12-01

</td></tr><tr><td>

Amazon Connect Spoke

</td><td>

1.2.0

</td><td>

2025-03-12

</td></tr><tr><td>

Amazon DynamoDB Spoke

</td><td>

1.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

Amazon EBS Spoke

</td><td>

1.0.2

</td><td>

2023-09-20

</td></tr><tr><td>

Amazon EC2 Spoke

</td><td>

1.4.1

</td><td>

2026-04-09

</td></tr><tr><td>

Amazon Elastic Container Service Spoke

</td><td>

1.0.2

</td><td>

2023-09-07

</td></tr><tr><td>

Amazon RDS Spoke

</td><td>

1.0.5

</td><td>

2025-06-05

</td></tr><tr><td>

Amazon Route 53 Spoke

</td><td>

1.0.2

</td><td>

2022-12-01

</td></tr><tr><td>

Amazon S3 Spoke

</td><td>

1.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Amazon SNS Spoke

</td><td>

1.1.0

</td><td>

2023-09-07

</td></tr><tr><td>

Amazon SQS Spoke

</td><td>

1.0.1

</td><td>

2025-01-02

</td></tr><tr><td>

Amazon VPC Spoke

</td><td>

1.0.3

</td><td>

2023-09-07

</td></tr><tr><td>

Analytics Generation

</td><td>

4.1.21

</td><td>

2026-10-08

</td></tr><tr><td>

Analytics Library Recommendations

</td><td>

1.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

Analytics Pack for Contract Management Pro

</td><td>

1.2.1

</td><td>

2026-04-09

</td></tr><tr><td>

Anomaly Detection Rule

</td><td>

3.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Ansible Spoke

</td><td>

2.4.0

</td><td>

2026-08-07

</td></tr><tr><td>

API Insights

</td><td>

2.3.9

</td><td>

2026-08-07

</td></tr><tr><td>

API Notification Management

</td><td>

4.4.0

</td><td>

2026-08-07

</td></tr><tr><td>

API Service Graph Connector for Apigee Edge

</td><td>

1.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

API Service Graph Connector for Apigee X

</td><td>

2.4.1

</td><td>

2026-06-16

</td></tr><tr><td>

API Service Graph Connector for AWS API Gateway

</td><td>

2.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

API Service Graph Connector for Azure API Management

</td><td>

2.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

API Service Graph Connector for Boomi Cloud API Management

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

API Service Graph Connector for Kong Gateway

</td><td>

2.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

API Service Graph Connector for Kong Konnect

</td><td>

1.2.0

</td><td>

2026-02-05

</td></tr><tr><td>

API Service Graph Connector for Mulesoft

</td><td>

1.0.3

</td><td>

2026-08-07

</td></tr><tr><td>

APO - Foundation

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

APO - Prime

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

App AutoUpgrade Client

</td><td>

1.0.2

</td><td>

2026-09-03

</td></tr><tr><td>

App Best Practices Shared

</td><td>

29.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

App Collaboration Component

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

App Engine - Prime

</td><td>

30.2.4

</td><td>

2026-10-08

</td></tr><tr><td>

App Engine Management Center

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

App Engine Notifications

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

App Engine Studio

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

App Generation

</td><td>

28.3.12

</td><td>

2026-07-09

</td></tr><tr><td>

App Life Cycle AI Agents

</td><td>

29.5.2

</td><td>

2026-08-07

</td></tr><tr><td>

App Studio Commons

</td><td>

30.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

App Summary

</td><td>

29.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

app-ent-data-map-components

</td><td>

1.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Applicant Center

</td><td>

8.0.2

</td><td>

2026-07-09

</td></tr><tr><td>

Application Insights

</td><td>

2.0.3

</td><td>

2021-11-18

</td></tr><tr><td>

Application Intake

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Application Portfolio Management integration with Policy and Compliance

</td><td>

1.0.3

</td><td>

2023-05-04

</td></tr><tr><td>

Application Portfolio Management integration with Risk Management

</td><td>

1.0.2

</td><td>

2023-05-04

</td></tr><tr><td>

Application Service Extensions

</td><td>

1.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

Application spoke selector

</td><td>

2.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

Appointment Booking

</td><td>

30.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

Appointment calendar component

</td><td>

28.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Approvals Hub integration with SAP Concur

</td><td>

1.6.0

</td><td>

2026-07-09

</td></tr><tr><td>

Approvals Hub integration with Workday

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Approvals Hub integration with Workday

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Approvals Hub integration with Workday

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Approvals Hub integration with Workday

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Approvals Hub integration with Workday

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

ArcSight ESM Event Ingestion for Security Operations

</td><td>

10.5.1

</td><td>

2026-06-16

</td></tr><tr><td>

ArcSight Logger Integration for Security Operations

</td><td>

10.4.1

</td><td>

2024-11-07

</td></tr><tr><td>

Aria Systems Spoke

</td><td>

2.1.2

</td><td>

2023-04-06

</td></tr><tr><td>

Asana Spoke

</td><td>

1.0.3

</td><td>

2024-08-01

</td></tr><tr><td>

Asset Audit Response

</td><td>

2.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

Asset Audit Response AI Advanced

</td><td>

1.0.0

</td><td>

2026-04-09

</td></tr><tr><td>

Asset Audits

</td><td>

1.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Asset Management - Procurement Integration

</td><td>

1.0.1

</td><td>

2024-11-07

</td></tr><tr><td>

Asset Management Common

</td><td>

16.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management for mobile

</td><td>

27.0.2

</td><td>

2025-07-31

</td></tr><tr><td>

Asset Management Integration for Sourcing and Procurement Operations

</td><td>

3.0.0

</td><td>

2026-08-07

</td></tr><tr><td>

Asset Security Posture Management

</td><td>

5.5.2

</td><td>

2026-06-16

</td></tr><tr><td>

Asset Shipments

</td><td>

1.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Assignment Workbench

</td><td>

1.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

ATF Test Generator and Cloud Runner

</td><td>

3.2.1

</td><td>

2026-08-27

</td></tr><tr><td>

ATF troubleshooting agent

</td><td>

1.0.6

</td><td>

2026-03-12

</td></tr><tr><td>

Atlassian Administration Spoke

</td><td>

1.0.1

</td><td>

2025-01-30

</td></tr><tr><td>

Atlassian Jira Integration for Agile Development

</td><td>

2.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Atlassian Jira Integrations Common

</td><td>

2.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Attribute Pack

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Attribute propagation

</td><td>

9.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

Attribute propagation

</td><td>

9.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

Audio player component

</td><td>

27.3.1

</td><td>

2026-03-12

</td></tr><tr><td>

Authentication for conversational channels

</td><td>

1.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

Automation Anywhere Spoke

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Automation Center

</td><td>

15.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Automation Discovery

</td><td>

2.4.2

</td><td>

2024-01-04

</td></tr><tr><td>

Autonomous Engineer

</td><td>

30.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Autonomous workforce for Strategic Portfolio Management

</td><td>

1.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

AWS Certificate Manager Spoke

</td><td>

1.0.1

</td><td>

2022-09-21

</td></tr><tr><td>

AWS CloudFormation Spoke

</td><td>

1.1.4

</td><td>

2024-03-20

</td></tr><tr><td>

AWS Elastic Beanstalk Spoke

</td><td>

1.0.3

</td><td>

2024-06-06

</td></tr><tr><td>

AWS Elastic Load Balancing Spoke

</td><td>

1.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

AWS IAM Spoke

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

AWS Integration for Security Exposure Management

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

AWS Lambda Spoke

</td><td>

1.1.3

</td><td>

2023-09-07

</td></tr><tr><td>

AWS OpsWorks Spoke

</td><td>

1.0.2

</td><td>

2023-09-20

</td></tr><tr><td>

AWS Translate Spoke

</td><td>

1.0.3

</td><td>

2024-07-11

</td></tr><tr><td>

Azure Active Directory User Mapping

</td><td>

1.13.0

</td><td>

2026-07-09

</td></tr><tr><td>

Basic Scoring for Smart Assessments

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

BCM mobile app

</td><td>

9.1.3

</td><td>

2025-12-11

</td></tr><tr><td>

Beans.ai Spoke

</td><td>

29.0.7

</td><td>

2026-03-12

</td></tr><tr><td>

BigFix Inventory Spoke

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Billing Account Core

</td><td>

2.3.4

</td><td>

2026-08-07

</td></tr><tr><td>

Blue Prism Spoke

</td><td>

1.0.2

</td><td>

2022-09-21

</td></tr><tr><td>

BMC Remedy Spoke

</td><td>

1.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Bot Interconnect

</td><td>

1.7.2

</td><td>

2026-06-16

</td></tr><tr><td>

Box Spoke

</td><td>

3.7.1

</td><td>

2026-06-26

</td></tr><tr><td>

Breadcrumb navigation demo

</td><td>

27.0.0

</td><td>

2025-06-05

</td></tr><tr><td>

Broadcom Rally Integration with DevOps

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

Browser Extension for Employee Center

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Bubble trend

</td><td>

1.0.0

</td><td>

2025-05-01

</td></tr><tr><td>

Build Agent \(Trial\)

</td><td>

2.7.1

</td><td>

2026-10-08

</td></tr><tr><td>

Build Agent Glide Tools

</td><td>

1.0.10

</td><td>

2026-03-12

</td></tr><tr><td>

Build Agent Premium

</td><td>

1.7.0

</td><td>

2026-10-08

</td></tr><tr><td>

Business Continuity Management Advanced

</td><td>

2.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

Business Continuity Management Foundation

</td><td>

2.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

Business Continuity Management Prime

</td><td>

1.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Business domain

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Business Location

</td><td>

5.7.3

</td><td>

2026-09-10

</td></tr><tr><td>

Business Object Core

</td><td>

2.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Business Portal

</td><td>

2.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Buying Groups

</td><td>

1.0.9

</td><td>

2026-06-16

</td></tr><tr><td>

Buying Groups

</td><td>

1.0.9

</td><td>

2026-06-16

</td></tr><tr><td>

Calendar component

</td><td>

27.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Calendly Spoke

</td><td>

1.3.1

</td><td>

2026-03-12

</td></tr><tr><td>

Capacity Management

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Carbon Black Integration for Security Operations

</td><td>

10.3.7

</td><td>

2024-11-07

</td></tr><tr><td>

Card data security

</td><td>

2.0.0

</td><td>

2026-09-24

</td></tr><tr><td>

Card data security container

</td><td>

2.0.0

</td><td>

2026-09-24

</td></tr><tr><td>

Care Team Mobile

</td><td>

1.3.0

</td><td>

2026-07-09

</td></tr><tr><td>

Care Team Operations AI agent collection

</td><td>

2.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

Care Team Operations for Biomed

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Care Team Operations for Biomed

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Care Team Operations for EVS

</td><td>

1.7.0

</td><td>

2026-07-09

</td></tr><tr><td>

Care Team Operations for Facilities

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Care Team Operations for Facilities

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Care Team Operations for Healthcare IT

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Care Team Operations for Healthcare IT

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Care Team Portal

</td><td>

2.6.0

</td><td>

2026-09-10

</td></tr><tr><td>

Care Team Work Management

</td><td>

1.7.1

</td><td>

2026-07-09

</td></tr><tr><td>

Career Assessment

</td><td>

3.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Career Conversations

</td><td>

3.11.2

</td><td>

2026-08-07

</td></tr><tr><td>

Carousel component

</td><td>

28.0.3

</td><td>

2026-06-16

</td></tr><tr><td>

Case Digests

</td><td>

2.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

Case lines and workflows

</td><td>

4.6.1

</td><td>

2026-09-10

</td></tr><tr><td>

Case Management for Invoice Operations

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Case Management for Invoice Operations

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Case Management for Invoice Operations

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Case Management for Invoice Operations

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Case Playbook for Complaints

</td><td>

9.2.3

</td><td>

2026-09-10

</td></tr><tr><td>

Case Playbook for Onboarding

</td><td>

8.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Case Playbook for Product Support

</td><td>

6.0.1

</td><td>

2025-07-31

</td></tr><tr><td>

Catalog Conversational Coverage

</td><td>

6.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

CBS For WSD Common

</td><td>

3.0.0

</td><td>

2026-04-09

</td></tr><tr><td>

CCG Content Pack

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

CCO Dashboard

</td><td>

2.0.9

</td><td>

2026-07-09

</td></tr><tr><td>

CDM File Uploader

</td><td>

1.0.1

</td><td>

2023-11-02

</td></tr><tr><td>

CDO Dashboard

</td><td>

2.0.5

</td><td>

2025-12-11

</td></tr><tr><td>

Central Vulnerability Database

</td><td>

1.2.5

</td><td>

2026-09-10

</td></tr><tr><td>

Certificate Inventory and Management

</td><td>

4.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

CFO Dashboard

</td><td>

2.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Change Management for Field Service

</td><td>

1.2.7

</td><td>

2026-08-07

</td></tr><tr><td>

Change Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Change Password Custom Component

</td><td>

1.3.0

</td><td>

2025-12-11

</td></tr><tr><td>

Channel Management

</td><td>

7.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Chat integration with Security Incident Management

</td><td>

1.2.12

</td><td>

2026-08-07

</td></tr><tr><td>

Chat Recommendation

</td><td>

1.10.0

</td><td>

2026-10-08

</td></tr><tr><td>

Chat Zoom Connector

</td><td>

1.0.6

</td><td>

2023-01-12

</td></tr><tr><td>

Check Point Integration for Security Operations

</td><td>

10.4.11

</td><td>

2026-06-16

</td></tr><tr><td>

Checklist component

</td><td>

26.0.4

</td><td>

2026-07-09

</td></tr><tr><td>

CHRO Dashboard

</td><td>

2.0.4

</td><td>

2025-12-11

</td></tr><tr><td>

CIO Dashboard

</td><td>

2.1.1

</td><td>

2025-12-11

</td></tr><tr><td>

Cisco AI Defense Integration for AI Security Exposure Management

</td><td>

2.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Cisco Webex Meetings Spoke

</td><td>

2.3.3

</td><td>

2024-08-01

</td></tr><tr><td>

Cisco Webex Teams Spoke

</td><td>

2.3.6

</td><td>

2025-12-11

</td></tr><tr><td>

CISO Dashboard

</td><td>

2.0.5

</td><td>

2025-12-11

</td></tr><tr><td>

Claim Common

</td><td>

5.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Claims for reporting

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

CLI Metadata

</td><td>

1.1.2

</td><td>

2021-04-15

</td></tr><tr><td>

Client Software Distribution 2.0

</td><td>

1.7.4

</td><td>

2026-08-07

</td></tr><tr><td>

Cloud Access Interface

</td><td>

1.1.3

</td><td>

2026-06-23

</td></tr><tr><td>

Cloud Action Library

</td><td>

1.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Cloud Configuration Governance

</td><td>

1.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

Cloud Cost Management

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Cost Management AWS

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Cost Management Azure

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Cost Management Core

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Cost Management GCP

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Cost Management Infra Stack

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Deployment Automation

</td><td>

1.0.3

</td><td>

2024-12-05

</td></tr><tr><td>

Cloud Discovery Workspace

</td><td>

1.7.1

</td><td>

2025-05-01

</td></tr><tr><td>

Cloud Flow Wizards

</td><td>

1.2.1

</td><td>

2022-08-24

</td></tr><tr><td>

Cloud Insights Billing

</td><td>

6.0.1

</td><td>

2024-04-04

</td></tr><tr><td>

Cloud Insights Billing

</td><td>

6.0.1

</td><td>

2024-04-04

</td></tr><tr><td>

Cloud Integrations AWS

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Integrations Azure

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Integrations Core

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Integrations GCP

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud License Estimator

</td><td>

2.0.0

</td><td>

2025-07-31

</td></tr><tr><td>

Cloud Security for Cloud Workspace

</td><td>

1.0.3

</td><td>

2026-04-09

</td></tr><tr><td>

Cloud Services Catalog

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Cloud Services Catalog Terraform Connector

</td><td>

1.10.0

</td><td>

2026-06-16

</td></tr><tr><td>

Cloud Spend Dashboard

</td><td>

1.0.3

</td><td>

2022-06-02

</td></tr><tr><td>

Cloud Spend Reports AWS

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Spend Reports Azure

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Spend Reports Core

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Spend Reports GCP

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Cloud Storage

</td><td>

6.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Cloud Workspace

</td><td>

2.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Cloudify Spoke

</td><td>

2.1.1

</td><td>

2023-04-06

</td></tr><tr><td>

CMDB and CSDM Data Foundations Dashboards

</td><td>

4.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

CMDB Application for APIs and CLI

</td><td>

1.0.1

</td><td>

2021-07-22

</td></tr><tr><td>

CMDB CI Class Models

</td><td>

1.94.3

</td><td>

2026-09-10

</td></tr><tr><td>

CMDB Coverage

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

CMDB Page Templates

</td><td>

3.2.6

</td><td>

2026-06-16

</td></tr><tr><td>

CMDB success advisor

</td><td>

3.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

CMDB Workspace

</td><td>

9.7.0

</td><td>

2026-10-08

</td></tr><tr><td>

Coaching

</td><td>

9.9.3

</td><td>

2026-10-08

</td></tr><tr><td>

Coaching With Learning

</td><td>

5.4.2

</td><td>

2026-03-12

</td></tr><tr><td>

Coaching with Learning Migration Utility

</td><td>

1.0.1

</td><td>

2021-09-16

</td></tr><tr><td>

Collaboration applications - common

</td><td>

1.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

Collaboration Request

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Collaboration Services

</td><td>

3.14.0

</td><td>

2026-07-09

</td></tr><tr><td>

Collaboration Services for Service Operations Workspace

</td><td>

9.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

Collaboration UI Component for Major Security Incident Management Workspace

</td><td>

1.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Collaborative Work Management

</td><td>

11.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Collaborative Work Management - Advanced

</td><td>

2.2.2

</td><td>

2026-10-08

</td></tr><tr><td>

Common AI Framework

</td><td>

2.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Common Guidances

</td><td>

16.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Common Page Templates

</td><td>

29.0.3

</td><td>

2026-06-16

</td></tr><tr><td>

Common Plugin for SecOps SIEM Integrations

</td><td>

11.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Common Service Delivery

</td><td>

15.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Common UIB Wrapper Components

</td><td>

1.5.4

</td><td>

2026-09-10

</td></tr><tr><td>

Common Vendor Core

</td><td>

5.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Compatibility Management

</td><td>

6.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Compatibility Management

</td><td>

6.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Compatibility Management

</td><td>

6.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Compatibility Management

</td><td>

6.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Configurable Workspace for Order Management

</td><td>

16.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Configurable Workspace for Order Management

</td><td>

16.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Configuration Compliance

</td><td>

30.6.8

</td><td>

2026-08-07

</td></tr><tr><td>

Configuration Data Management

</td><td>

5.0.2

</td><td>

2024-03-20

</td></tr><tr><td>

Configuration Hub

</td><td>

1.0.11

</td><td>

2026-08-07

</td></tr><tr><td>

Configure, Price an Quote for Technology Provider - Advanced

</td><td>

1.0.2

</td><td>

2026-04-09

</td></tr><tr><td>

Configure, Price an Quote for Technology Provider - Foundation

</td><td>

1.0.2

</td><td>

2026-04-09

</td></tr><tr><td>

Configure, Price an Quote for Telecommunications - Advanced

</td><td>

1.0.2

</td><td>

2026-04-09

</td></tr><tr><td>

Configure, Price an Quote for Telecommunications - Foundation

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

Configure, Price and Quote for Telecommunications, Media and Technology - Advanced

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

Configure, Price and Quote for Telecommunications, Media and Technology - Foundation

</td><td>

1.0.2

</td><td>

2026-04-09

</td></tr><tr><td>

Confluence Cloud Spoke

</td><td>

2.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

Confluent Kafka REST Proxy Spoke

</td><td>

1.0.0

</td><td>

2021-03-11

</td></tr><tr><td>

Connect Hub

</td><td>

2.3.2

</td><td>

2026-07-09

</td></tr><tr><td>

Consumer Portal

</td><td>

1.0.4

</td><td>

2026-07-09

</td></tr><tr><td>

Consumer Service Portal

</td><td>

23.14.0

</td><td>

2026-06-16

</td></tr><tr><td>

Contact card component

</td><td>

26.0.0

</td><td>

2025-12-11

</td></tr><tr><td>

Contact Center Integration Core

</td><td>

1.5.3

</td><td>

2026-08-07

</td></tr><tr><td>

Contact Tracing

</td><td>

1.30.2

</td><td>

2026-06-16

</td></tr><tr><td>

Content Analytics

</td><td>

31.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Content Analytics

</td><td>

31.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Content Analytics

</td><td>

31.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Content Analytics

</td><td>

31.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Content Analytics

</td><td>

31.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Content Analytics

</td><td>

31.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Content Engagement for Employee Center Pro

</td><td>

1.5.3

</td><td>

2026-09-10

</td></tr><tr><td>

Content Experiences

</td><td>

33.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

Content Governance

</td><td>

31.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Content library portal

</td><td>

4.2.2

</td><td>

2026-09-10

</td></tr><tr><td>

Content Pack for CMDB

</td><td>

2.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Content Publishing

</td><td>

37.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

Context Menu Component for Configuration Data Management UI

</td><td>

1.2.1

</td><td>

2023-05-04

</td></tr><tr><td>

Context Rule Management

</td><td>

10.8.1

</td><td>

2026-09-10

</td></tr><tr><td>

Contract Management for Sales CRM

</td><td>

1.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Contract Management Pro

</td><td>

1.7.11

</td><td>

2026-08-07

</td></tr><tr><td>

Contract Management Pro - Prime

</td><td>

1.0.23

</td><td>

2026-10-08

</td></tr><tr><td>

Contract Management Pro for Legal Service Delivery

</td><td>

3.8.3

</td><td>

2026-08-07

</td></tr><tr><td>

Contract Management Pro MCP Server

</td><td>

1.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Contract Workspace

</td><td>

1.9.3

</td><td>

2026-07-09

</td></tr><tr><td>

Contractor Service Center

</td><td>

1.0.10

</td><td>

2026-06-16

</td></tr><tr><td>

Contracts and Entitlement Workflows

</td><td>

14.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

Contracts Core components

</td><td>

1.5.1

</td><td>

2026-03-12

</td></tr><tr><td>

Conversation Evaluator

</td><td>

3.2.2

</td><td>

2026-10-08

</td></tr><tr><td>

Conversation Improvement themes

</td><td>

1.0.8

</td><td>

2026-05-05

</td></tr><tr><td>

Conversation Insights

</td><td>

3.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational Analytics

</td><td>

9.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Conversational Analytics

</td><td>

9.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Conversational Analytics

</td><td>

9.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Conversational Analytics

</td><td>

9.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Conversational Analytics

</td><td>

9.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Analytics UI Builder Components

</td><td>

3.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

Conversational Appointment Booking

</td><td>

1.6.0

</td><td>

2026-08-07

</td></tr><tr><td>

Conversational Appointment Booking Components

</td><td>

2.0.10

</td><td>

2026-02-05

</td></tr><tr><td>

Conversational Catalog Requests

</td><td>

8.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational Help

</td><td>

2.0.3

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Alexa

</td><td>

1.5.5

</td><td>

2024-08-01

</td></tr><tr><td>

Conversational Integration with Apple Messages for Business

</td><td>

1.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Facebook Messenger

</td><td>

3.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Conversational Integration with Google Business Messages

</td><td>

1.1.1

</td><td>

2024-02-01

</td></tr><tr><td>

Conversational Integration with Google Chat

</td><td>

3.0.3

</td><td>

2026-07-09

</td></tr><tr><td>

Conversational Integration with LINE

</td><td>

2.0.8

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational Integration with Microsoft Teams

</td><td>

10.6.4

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational Integration with Microsoft Teams

</td><td>

10.6.4

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational Integration with Whatsapp

</td><td>

1.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Conversational Integration with WhatsApp \(powered by Twilio\)

</td><td>

2.0.12

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational Interfaces - Diagnostics

</td><td>

2.2.1

</td><td>

2024-11-07

</td></tr><tr><td>

Conversational IVR with Amazon Connect

</td><td>

1.6.4

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Integration with AWS End User Messaging

</td><td>

1.1.1

</td><td>

2026-07-09

</td></tr><tr><td>

Conversational SMS Integration with Twilio

</td><td>

4.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational SMS Integration with Twilio

</td><td>

4.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational SMS Service Channel

</td><td>

2.0.23

</td><td>

2026-03-12

</td></tr><tr><td>

Conversational Studio

</td><td>

13.0.4

</td><td>

2026-10-08

</td></tr><tr><td>

Conversational subflows and actions

</td><td>

30.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced for Finance

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced for Health and Safety

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced for Health and Safety

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced for Human Resources

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced for Legal

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Advanced for Source to Pay

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Analytics

</td><td>

3.3.1

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Analytics

</td><td>

3.3.1

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite for Finance

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite for Health and Safety

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite for Health and Safety

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite for Human Resources

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite for Legal

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite For Source To Pay

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite For Workplace Service Delivery

</td><td>

3.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite For Workplace Service Delivery

</td><td>

3.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Finance

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Health and Safety

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Health and Safety

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Human Resources

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Legal

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Source to Pay

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Workplace Services

</td><td>

3.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Foundation for Workplace Services

</td><td>

3.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Prime

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Prime

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Prime for Finance

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Prime for Health and Safety

</td><td>

3.3.3

</td><td>

2026-09-10

</td></tr><tr><td>

Core Business Suite Prime for Human Resources

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Prime for Legal

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Core Business Suite Prime for Source to Pay

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Cornerstone Spoke

</td><td>

1.6.0

</td><td>

2026-07-09

</td></tr><tr><td>

Coupa Spoke

</td><td>

4.16.2

</td><td>

2026-08-07

</td></tr><tr><td>

COVID-19 Global Health Data Set

</td><td>

1.20.5

</td><td>

2026-06-16

</td></tr><tr><td>

CPQ - Advanced

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

CPQ - Foundation

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

CPQ Config Agent A2A

</td><td>

1.1.7

</td><td>

2026-09-10

</td></tr><tr><td>

CPQ Configurator

</td><td>

1.4.5

</td><td>

2026-09-10

</td></tr><tr><td>

CPQ for Manufacturing Advanced

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

CPQ for Manufacturing Foundation

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

CPQ Integration

</td><td>

4.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

CPQ Transaction

</td><td>

1.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

CPQ Transaction

</td><td>

1.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

CPRO Dashboard

</td><td>

2.0.5

</td><td>

2025-12-11

</td></tr><tr><td>

Craft Spoke

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Craft.co Integration for Supplier Lifecycle Operations

</td><td>

9.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Creator Studio

</td><td>

29.3.5

</td><td>

2026-08-07

</td></tr><tr><td>

Creator Studio Configurations

</td><td>

29.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Credentials Core

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Credly Spoke

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Critical Event Management

</td><td>

1.2.5

</td><td>

2026-07-09

</td></tr><tr><td>

CRM Account Hierarchy

</td><td>

30.0.7

</td><td>

2026-09-24

</td></tr><tr><td>

CRM API Core

</td><td>

7.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

CRM Core

</td><td>

1.10.1

</td><td>

2026-09-10

</td></tr><tr><td>

CRM Data Classification

</td><td>

1.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

CRM Flow Wizards

</td><td>

1.0.1

</td><td>

2023-04-06

</td></tr><tr><td>

CRM Outlook Add-in

</td><td>

1.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

CRM Territory Extensions

</td><td>

3.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

CRM Touchpoint

</td><td>

1.6.1

</td><td>

2026-09-10

</td></tr><tr><td>

CRM Workspace

</td><td>

26.4.4

</td><td>

2026-09-24

</td></tr><tr><td>

CRM Workspace Foundation

</td><td>

26.4.9

</td><td>

2026-09-24

</td></tr><tr><td>

CRM Workspace Integrations

</td><td>

26.4.4

</td><td>

2026-09-24

</td></tr><tr><td>

CRM Workspace Lookup and Verify

</td><td>

26.4.3

</td><td>

2026-09-24

</td></tr><tr><td>

CRO Dashboard

</td><td>

2.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

CrowdStrike Falcon Host for Security Operations

</td><td>

10.4.6

</td><td>

2026-06-16

</td></tr><tr><td>

CrowdStrike Falcon Insight Integration for Security Operations

</td><td>

1.5.6

</td><td>

2026-07-09

</td></tr><tr><td>

CrowdStrike Falcon Sandbox Integration for Security Operations

</td><td>

11.0.11

</td><td>

2026-06-16

</td></tr><tr><td>

CrowdStrike Spoke

</td><td>

1.1.0

</td><td>

2025-01-30

</td></tr><tr><td>

Cryptographic Asset Compliance

</td><td>

1.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

CSC Content Pack

</td><td>

1.8.0

</td><td>

2026-06-16

</td></tr><tr><td>

CSM Contributor User

</td><td>

2.5.3

</td><td>

2026-09-10

</td></tr><tr><td>

CSM Investigative Case Management

</td><td>

2.6.0

</td><td>

2026-08-07

</td></tr><tr><td>

CSM Manager Dashboard

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

CSM MCP Server

</td><td>

1.4.6

</td><td>

2026-10-08

</td></tr><tr><td>

CTO Voice AI Agents

</td><td>

2.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

Custom App Record Summarization

</td><td>

30.2.3

</td><td>

2026-10-08

</td></tr><tr><td>

Customer 360 Data Configuration

</td><td>

3.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Central

</td><td>

30.5.1

</td><td>

2026-07-09

</td></tr><tr><td>

Customer Contracts and Entitlements

</td><td>

15.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Customer Data Models for B2B2C

</td><td>

2.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

Customer Discovery Hub

</td><td>

1.2.11

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Dispute Management

</td><td>

3.0.3

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Engagement Sequences

</td><td>

2.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Customer Install Base Characteristics

</td><td>

2.5.4

</td><td>

2026-09-10

</td></tr><tr><td>

Customer Install Base Management

</td><td>

4.10.3

</td><td>

2026-09-10

</td></tr><tr><td>

Customer Life Cycle Management Self Service

</td><td>

2.1.1

</td><td>

2025-12-11

</td></tr><tr><td>

Customer Life Cycle Management Workflows

</td><td>

5.4.92

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Project Management

</td><td>

2.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Customer Proxy Contacts

</td><td>

2.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Request for Quote

</td><td>

1.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Request for Quote

</td><td>

1.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Request for Quote Data Model

</td><td>

1.7.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Request for Quote Data Model

</td><td>

1.7.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Service Case Action Status

</td><td>

2.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Service Case Types

</td><td>

4.5.3

</td><td>

2026-09-10

</td></tr><tr><td>

Customer Service Document Template

</td><td>

2.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Service integration with Social Media Store

</td><td>

1.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Service NLU Model for Virtual Agent Conversations

</td><td>

1.0.5

</td><td>

2026-03-12

</td></tr><tr><td>

Customer Service Portal

</td><td>

25.3.3

</td><td>

2026-06-16

</td></tr><tr><td>

Customer Service Portal Base

</td><td>

1.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Service Problem Management

</td><td>

8.0.2

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Service RMA AI Agents

</td><td>

1.1.4

</td><td>

2026-09-10

</td></tr><tr><td>

Customer Service Virtual Agent Conversations

</td><td>

1.0.5

</td><td>

2026-04-09

</td></tr><tr><td>

Customer Service with Request Management

</td><td>

2.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Customer Service with Service Management

</td><td>

2.0.3

</td><td>

2026-07-09

</td></tr><tr><td>

Customer Service with Service Portfolio Management \(SPM\)

</td><td>

2.0.1

</td><td>

2025-01-30

</td></tr><tr><td>

Customer Success Advanced

</td><td>

3.2.3

</td><td>

2026-08-07

</td></tr><tr><td>

Customer Success Management

</td><td>

6.6.11

</td><td>

2026-08-07

</td></tr><tr><td>

Cyber Physical Systems Control Tower Advanced

</td><td>

1.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Control Tower Foundation

</td><td>

1.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Control Tower Prime

</td><td>

1.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Operations Advanced

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Operations Foundation

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Operations Prime

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Security Advanced

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Security Foundation

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Cyber Physical Systems Security Prime

</td><td>

1.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

Cybersecurity Executive Dashboard

</td><td>

30.1.1

</td><td>

2026-03-12

</td></tr><tr><td>

Dashboard and visualization export

</td><td>

1.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

Data Center Network Asset Management

</td><td>

6.2.2

</td><td>

2026-07-09

</td></tr><tr><td>

Data Collection for Oracle Global Licensing and Advisory Services

</td><td>

1.12.0

</td><td>

2026-06-16

</td></tr><tr><td>

Data Context Engine

</td><td>

3.3.6

</td><td>

2026-08-07

</td></tr><tr><td>

Data Discovery

</td><td>

9.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Data Foundation Model

</td><td>

1.13.2

</td><td>

2026-09-10

</td></tr><tr><td>

Data Loss Prevention Incident Response

</td><td>

2.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

Data Mapper

</td><td>

2.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Data Model for Order Management

</td><td>

17.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Data Model for SBOM

</td><td>

4.2.7

</td><td>

2026-07-02

</td></tr><tr><td>

Data Model Navigator

</td><td>

1.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Data Privacy

</td><td>

9.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Data Product

</td><td>

1.2.4

</td><td>

2026-09-24

</td></tr><tr><td>

Data registry

</td><td>

23.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Data Relationships Framework

</td><td>

12.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Data visualizations

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

Databricks Spoke

</td><td>

1.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

DCNAM - Advanced

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

DCNAM - Advanced

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

DCNAM - Advanced

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

Deal Registration

</td><td>

5.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Decision Builder

</td><td>

30.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

Decision Table Builder

</td><td>

30.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Deployment Pipeline

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

DevOps Change Health Scan Content Pack

</td><td>

6.3.0

</td><td>

2026-03-12

</td></tr><tr><td>

DevOps Change Velocity

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Config

</td><td>

5.2.0

</td><td>

2024-11-07

</td></tr><tr><td>

DevOps Config Exporter Content Pack

</td><td>

2.3.0

</td><td>

2023-08-03

</td></tr><tr><td>

DevOps Config Policy Content Pack

</td><td>

1.6.0

</td><td>

2023-11-02

</td></tr><tr><td>

DevOps Data Model

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Feature Flag Integrations

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Flow Wizards

</td><td>

1.1.1

</td><td>

2022-09-21

</td></tr><tr><td>

DevOps Insights

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Integration with Argo CD

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Integrations

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Vulnerability Integrations

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DevOps Workspace

</td><td>

7.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

DEX Application and Device Health

</td><td>

5.2.3

</td><td>

2026-09-10

</td></tr><tr><td>

DEX Content Playbook

</td><td>

5.2.2

</td><td>

2026-09-10

</td></tr><tr><td>

DEX Desktop Assistant

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

DEX Desktop Assistant

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

DEX Desktop Assistant

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

DEX for Microsoft 365

</td><td>

4.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

DEX for Microsoft 365

</td><td>

4.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

DEX for Microsoft 365

</td><td>

4.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

DEX for Microsoft 365

</td><td>

4.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

DEX for Microsoft 365

</td><td>

4.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

DEX for Microsoft 365

</td><td>

4.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

DEX for Zoom

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

DEX for Zoom

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

DEX for Zoom

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

DEX for Zoom

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

DEX for Zoom

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

DEX Self Service

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

DEX Self Service

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Diagram Builder

</td><td>

30.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Experience Feedback Survey

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Digital Experience Feedback Survey

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Digital Experience Feedback Survey

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Digital Experience Feedback Survey

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Digital Experience Feedback Survey

</td><td>

5.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Digital Experience Score

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Experience Score

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Experience Score

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Integration Management

</td><td>

1.6.4

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Operational Resilience Management

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Portfolio Management

</td><td>

7.6.2

</td><td>

2026-07-09

</td></tr><tr><td>

Digital Product Release

</td><td>

2.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Digital Product Release Data Model

</td><td>

2.6.1

</td><td>

2026-09-10

</td></tr><tr><td>

Digital Product Release Policy Content Pack

</td><td>

2.2.0

</td><td>

2025-07-31

</td></tr><tr><td>

Digital Product Release Workspace

</td><td>

2.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Digital Resilience Incident Reporting

</td><td>

22.5.3

</td><td>

2026-08-07

</td></tr><tr><td>

Digital Resilience Third-party Information Register

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Digital Signature API

</td><td>

26.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Digital Signature API

</td><td>

26.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Digital Signature API

</td><td>

26.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Digital Signature API

</td><td>

26.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Digital Signature API

</td><td>

26.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Digital Signature API

</td><td>

26.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Digital signature component

</td><td>

27.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Discovery Admin Workspace

</td><td>

1.19.0

</td><td>

2026-08-07

</td></tr><tr><td>

Discovery and Service Mapping Patterns

</td><td>

1.35.1

</td><td>

2026-10-08

</td></tr><tr><td>

Dispute Content Pack for US Regulations

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Dispute Rules Content Pack for Mastercard

</td><td>

5.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Dispute Rules Content Pack for Nacha

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Dispute Rules Content Pack for Visa

</td><td>

7.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

DLP Incident Response integration with ICAP

</td><td>

1.1.3

</td><td>

2026-06-16

</td></tr><tr><td>

DLP Incident Response integration with Microsoft

</td><td>

1.5.3

</td><td>

2026-07-09

</td></tr><tr><td>

DLP Incident Response integration with Netskope

</td><td>

1.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

DLP Incident Response integration with Proofpoint

</td><td>

1.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

DLP Incident Response integration with Symantec

</td><td>

1.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

DocIntel Vision AI Agent

</td><td>

2.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Docker Spoke

</td><td>

2.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

Document Approval App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Document display component

</td><td>

27.5.2

</td><td>

2026-03-12

</td></tr><tr><td>

Document Flow Wizards

</td><td>

2.0.2

</td><td>

2022-09-21

</td></tr><tr><td>

Document Intelligence

</td><td>

8.0.9

</td><td>

2026-08-07

</td></tr><tr><td>

Document Intelligence Admin

</td><td>

4.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Document Intelligence for Accounts Payable Operations Content Pack

</td><td>

3.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

Document Intelligence for Contract Management Content Pack

</td><td>

1.5.0

</td><td>

2026-07-09

</td></tr><tr><td>

Document Processor

</td><td>

2.2.1

</td><td>

2026-10-08

</td></tr><tr><td>

Document Processor

</td><td>

2.2.1

</td><td>

2026-10-08

</td></tr><tr><td>

Document Service Framework for Google Drive

</td><td>

3.2.0

</td><td>

2026-05-05

</td></tr><tr><td>

Document Service Framework for OneDrive

</td><td>

3.2.0

</td><td>

2026-05-05

</td></tr><tr><td>

Document Template Integration with AdobeSign

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Document Template integration with Digital Signatures using Smart Cards

</td><td>

2.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Document Template integration with DocuSign

</td><td>

1.7.1

</td><td>

2026-03-12

</td></tr><tr><td>

Document Templates

</td><td>

29.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

DocuSign Activities for PAD

</td><td>

1.1.3

</td><td>

2023-01-12

</td></tr><tr><td>

Docusign eSignature Spoke

</td><td>

4.4.3

</td><td>

2026-07-09

</td></tr><tr><td>

Dropbox Business Spoke

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Dun and Bradstreet DirectPlus Spoke

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Dynamic Guidance

</td><td>

28.6.2

</td><td>

2026-10-08

</td></tr><tr><td>

Dynamic Related Records for Configurable Workspace

</td><td>

25.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

Dynamic Scheduling Host

</td><td>

30.0.9

</td><td>

2026-09-10

</td></tr><tr><td>

EA MCP Server

</td><td>

2.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

EAM Demo Data

</td><td>

1.2.1

</td><td>

2026-05-05

</td></tr><tr><td>

EAM for Stave Fleet Asset Management

</td><td>

1.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Early Warning for Security Exposure Management

</td><td>

1.1.4

</td><td>

2026-08-07

</td></tr><tr><td>

Elasticsearch Integration for Security Operations

</td><td>

10.3.4

</td><td>

2024-11-07

</td></tr><tr><td>

Email Interaction Core

</td><td>

1.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Email Interaction for CSM

</td><td>

2.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Emergency Alert App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Emergency Exposure Management

</td><td>

1.27.2

</td><td>

2026-06-16

</td></tr><tr><td>

Emergency Outreach

</td><td>

1.34.2

</td><td>

2026-06-16

</td></tr><tr><td>

Emergency Response Operations

</td><td>

1.2.4

</td><td>

2026-06-16

</td></tr><tr><td>

Emergency Self Report

</td><td>

1.21.2

</td><td>

2026-06-16

</td></tr><tr><td>

Employee Center for Microsoft Viva Connections

</td><td>

2.0.8

</td><td>

2025-07-31

</td></tr><tr><td>

Employee Center integration with Zoom

</td><td>

2.0.16

</td><td>

2025-12-11

</td></tr><tr><td>

Employee Center Pro

</td><td>

42.1.6

</td><td>

2026-09-10

</td></tr><tr><td>

Employee Center Pro Kiosk

</td><td>

2.3.4

</td><td>

2025-12-11

</td></tr><tr><td>

Employee Experience Foundation

</td><td>

30.0.3

</td><td>

2025-12-11

</td></tr><tr><td>

Employee experience taxonomy

</td><td>

28.2.5

</td><td>

2025-12-11

</td></tr><tr><td>

Employee Experience VA Components

</td><td>

1.0.0

</td><td>

2023-08-03

</td></tr><tr><td>

Employee Experience VA topics and topic blocks

</td><td>

1.1.2

</td><td>

2023-05-04

</td></tr><tr><td>

Employee Goals

</td><td>

1.5.1

</td><td>

2026-09-10

</td></tr><tr><td>

Employee Health Screening

</td><td>

1.28.2

</td><td>

2026-06-16

</td></tr><tr><td>

Employee Readiness Core

</td><td>

1.43.0

</td><td>

2026-06-16

</td></tr><tr><td>

Employee Slate \(built for Moveworks\)

</td><td>

1.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Employee Slate Advanced

</td><td>

2.2.5

</td><td>

2026-08-07

</td></tr><tr><td>

Employee Travel Safety

</td><td>

1.22.1

</td><td>

2026-06-16

</td></tr><tr><td>

EMR Help

</td><td>

5.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

EMR Help

</td><td>

5.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

EMR Help

</td><td>

5.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

EMR Provider Directory Sync

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Engagement dashboard for AI Control Tower

</td><td>

3.0.11

</td><td>

2025-12-12

</td></tr><tr><td>

Engagement Messenger

</td><td>

5.16.0

</td><td>

2026-08-07

</td></tr><tr><td>

Enhanced Features for IRM Enterprise

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Enhanced Features for IRM Professional

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Enterprise AI Productivity Value

</td><td>

3.0.11

</td><td>

2025-12-12

</td></tr><tr><td>

Enterprise Architecture - Advanced

</td><td>

1.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Enterprise Architecture - Prime

</td><td>

1.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Enterprise Architecture Cloud Assessment

</td><td>

1.0.1

</td><td>

2025-01-30

</td></tr><tr><td>

Enterprise Architecture for AICT

</td><td>

1.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Enterprise Architecture Workspace

</td><td>

10.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

Enterprise Asset Management Advanced

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Enterprise Asset Management for DCNAM

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Enterprise Asset Management for DCNAM Advanced

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Enterprise Asset Management for Facilities

</td><td>

1.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Enterprise Asset Management for Healthcare

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Enterprise Asset Management for Healthcare Advanced

</td><td>

2.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Enterprise Asset Management for Providers

</td><td>

1.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

Enterprise Modeling and Visualization

</td><td>

6.2.8

</td><td>

2026-08-07

</td></tr><tr><td>

Enterprise Modeling Common

</td><td>

3.8.1

</td><td>

2026-07-09

</td></tr><tr><td>

Enterprise Portfolio

</td><td>

1.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

Enterprise Service Management Integrations Framework

</td><td>

3.10.0

</td><td>

2026-07-09

</td></tr><tr><td>

Entitlements Verification

</td><td>

6.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Equifax Spoke

</td><td>

2.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

ERP Content Pack for Enterprise Data Foundation

</td><td>

4.0.1

</td><td>

2026-05-05

</td></tr><tr><td>

ERP Content Pack for Hire to Retire

</td><td>

1.0.1

</td><td>

2026-05-05

</td></tr><tr><td>

ERP Content Pack for Quote to Cash

</td><td>

3.1.0

</td><td>

2026-05-05

</td></tr><tr><td>

ERP Content Pack for Source to Settle

</td><td>

2.1.0

</td><td>

2026-05-05

</td></tr><tr><td>

ERP Customization Mining

</td><td>

7.0.5

</td><td>

2025-05-01

</td></tr><tr><td>

ERP Integration Framework

</td><td>

21.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

ERP Rapid Deployment Packs

</td><td>

33.0.0

</td><td>

2026-08-07

</td></tr><tr><td>

Ethoca Spoke

</td><td>

4.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

Event Inquiry

</td><td>

2.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Event Management Connectors

</td><td>

2.21.4

</td><td>

2026-09-10

</td></tr><tr><td>

Event Management Core

</td><td>

23.18.4

</td><td>

2026-09-10

</td></tr><tr><td>

Event Registration App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Exception Management for Unified Security Exposure Management

</td><td>

30.8.1

</td><td>

2026-10-08

</td></tr><tr><td>

Expanded Model and Asset Classes

</td><td>

2.17.1

</td><td>

2026-09-10

</td></tr><tr><td>

Expense Pre-Approval Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Experimentation Framework Core

</td><td>

1.1.20

</td><td>

2026-10-08

</td></tr><tr><td>

Export entities

</td><td>

3.6.0

</td><td>

2026-10-08

</td></tr><tr><td>

Export entities

</td><td>

3.6.0

</td><td>

2026-10-08

</td></tr><tr><td>

Export to PowerPoint

</td><td>

2.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Export to PowerPoint for Enterprise Architecture

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Export to PowerPoint for Strategic Portfolio Management

</td><td>

1.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

External Agent Management Util Pack

</td><td>

1.2.0

</td><td>

2025-07-31

</td></tr><tr><td>

External Content Connectors

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External content connectors - ServiceNow Otto agent

</td><td>

1.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

External Content Connectors Admin

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Adobe Acrobat Sign

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Adobe AEM

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Aha Roadmaps

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Amazon S3

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Application Suite

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Asana

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Box

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Confluence Cloud

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Cornerstone

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Custom Connector

</td><td>

8.2.3

</td><td>

2026-08-07

</td></tr><tr><td>

External Content Connectors Docusign

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Dropbox

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors FluidTopics

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors GitHub Enterprise Cloud

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Gitlab

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Google Drive

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Hubspot

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Jira Cloud

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Lucid

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors ManageEngine

</td><td>

8.2.3

</td><td>

2026-08-07

</td></tr><tr><td>

External Content Connectors Microsoft OneDrive

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Microsoft Teams

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Miro

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Monday.com

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Notion

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors SAP Document Management System

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors SAP SuccessFactors

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors ServiceNow Instance

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Sharepoint Online

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Slack

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Smartsheet

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors SN Docs

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Trello

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Viva Engage

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Web Crawler

</td><td>

8.2.3

</td><td>

2026-08-07

</td></tr><tr><td>

External Content Connectors Wordpress

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Workday

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Workvivo

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Zendesk

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Content Connectors Zoom

</td><td>

9.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

External Credential Storage and Management Application

</td><td>

1.3.1

</td><td>

2025-12-11

</td></tr><tr><td>

External Legal Service Center

</td><td>

1.2.0

</td><td>

2025-12-11

</td></tr><tr><td>

External Trigger Builder

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

F5 BIG-IP Spoke

</td><td>

1.3.0

</td><td>

2025-09-10

</td></tr><tr><td>

Fallout management

</td><td>

8.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Fallout management

</td><td>

8.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Fallout management

</td><td>

8.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service - Questionnaire

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Advanced Capacity and Reservations Management

</td><td>

30.2.5

</td><td>

2026-06-16

</td></tr><tr><td>

Field Service Capacity and Reservations Management

</td><td>

30.1.6

</td><td>

2026-06-16

</td></tr><tr><td>

Field Service Contractor for mobile

</td><td>

4.9.3

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Contractor Management

</td><td>

30.1.4

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Crew Operations

</td><td>

30.3.5

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Demo Work Configuration for Break fix

</td><td>

31.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service for Audit

</td><td>

1.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Management Access Hours Management

</td><td>

30.0.5

</td><td>

2026-09-24

</td></tr><tr><td>

Field Service Management for Telecommunications

</td><td>

4.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Field Service Management for Telecommunications

</td><td>

4.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Field Service Management Scheduling Automations

</td><td>

30.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Management Virtual Conferencing Integration

</td><td>

30.1.11

</td><td>

2026-09-24

</td></tr><tr><td>

Field Service Manager Mobile

</td><td>

1.1.0

</td><td>

2026-04-09

</td></tr><tr><td>

Field Service Manager Workforce

</td><td>

1.1.0

</td><td>

2026-04-09

</td></tr><tr><td>

Field Service Marketplace

</td><td>

30.1.4

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Mobile

</td><td>

29.2.3

</td><td>

2026-08-07

</td></tr><tr><td>

Field Service Mobile Sidebar

</td><td>

3.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Multi-Day Task Scheduling

</td><td>

30.0.5

</td><td>

2026-09-24

</td></tr><tr><td>

Field Service NLU Model for Virtual Agent Conversations

</td><td>

1.3.0

</td><td>

2025-07-31

</td></tr><tr><td>

Field Service Quality Management

</td><td>

29.1.1

</td><td>

2026-03-12

</td></tr><tr><td>

Field Service Resource Scheduling

</td><td>

30.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Task Bundling

</td><td>

30.0.9

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Task Dependency

</td><td>

30.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Field Service Territory Planning

</td><td>

30.3.1

</td><td>

2026-08-07

</td></tr><tr><td>

Field Service Virtual Agent Conversations

</td><td>

1.7.0

</td><td>

2025-07-31

</td></tr><tr><td>

Field Service with Service Locations support

</td><td>

30.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Field Service Work Configurations

</td><td>

31.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

File Explorer Component for Security Operations

</td><td>

1.2.13

</td><td>

2025-08-22

</td></tr><tr><td>

File Explorer for Security Incident Response

</td><td>

1.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Finance and Procurement - Foundation

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Finance and Procurement - Prime

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Finance Case Management

</td><td>

1.6.10

</td><td>

2026-09-10

</td></tr><tr><td>

Finance Common Architecture

</td><td>

15.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Finance Operations Workspace

</td><td>

1.6.8

</td><td>

2026-09-10

</td></tr><tr><td>

Financial Services Business Deposit Operations

</td><td>

4.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Business Lifecycle

</td><td>

4.0.5

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Business Loan Operations

</td><td>

4.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Card Operations

</td><td>

15.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Client Lifecycle

</td><td>

4.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Complaint Management

</td><td>

3.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Credit Operations

</td><td>

4.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Document Management

</td><td>

1.3.1

</td><td>

2022-02-03

</td></tr><tr><td>

Financial Services Know Your Customer

</td><td>

4.0.4

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations AI agent collection

</td><td>

5.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

Financial Services Operations AI agent collection

</td><td>

5.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

Financial Services Operations Core

</td><td>

13.2.1

</td><td>

2026-10-08

</td></tr><tr><td>

Financial Services Operations Integration with FRISS

</td><td>

2.0.4

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations Integration with Guidewire

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations Integration with Jack Henry jXchange

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations Integration with Mastercard

</td><td>

3.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations Integration with Socure

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations Integration with Verifi

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Operations Integration with Visa

</td><td>

5.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Payment Operations

</td><td>

3.0.4

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Personal Deposit Operations

</td><td>

4.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Personal Loan Operations

</td><td>

4.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Remote Tables

</td><td>

2.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

Financial Services Treasury Operations

</td><td>

4.0.5

</td><td>

2026-09-24

</td></tr><tr><td>

Financials Core

</td><td>

6.2.15

</td><td>

2026-10-08

</td></tr><tr><td>

Firewall Audits and Reporting

</td><td>

1.13.0

</td><td>

2026-08-07

</td></tr><tr><td>

First Advantage Spoke

</td><td>

1.9.0

</td><td>

2026-06-16

</td></tr><tr><td>

Fix Intel for Security Exposure Management

</td><td>

1.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

Flow Designer GenAI

</td><td>

30.1.4

</td><td>

2026-09-10

</td></tr><tr><td>

Flow Diagramming

</td><td>

30.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Flow Execution Analysis

</td><td>

29.2.8

</td><td>

2026-06-16

</td></tr><tr><td>

Flow Generation

</td><td>

30.0.10

</td><td>

2026-09-10

</td></tr><tr><td>

Flow Summarization

</td><td>

30.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Flow Template Builder

</td><td>

1.0.9

</td><td>

2023-05-04

</td></tr><tr><td>

Flow Templates for Access Management

</td><td>

1.0.4

</td><td>

2023-04-06

</td></tr><tr><td>

Flow Templates for Cloud Services

</td><td>

1.2.3

</td><td>

2023-01-12

</td></tr><tr><td>

Flow Templates for CRM

</td><td>

1.0.3

</td><td>

2023-04-06

</td></tr><tr><td>

Flow Templates for DevOps

</td><td>

1.1.3

</td><td>

2023-04-06

</td></tr><tr><td>

Flow Templates for Document Management

</td><td>

1.1.10

</td><td>

2023-04-06

</td></tr><tr><td>

Flow Templates for HR Management

</td><td>

1.4.4

</td><td>

2023-04-06

</td></tr><tr><td>

Flow Templates for IntegrationHub Enterprise

</td><td>

1.0.2

</td><td>

2023-04-06

</td></tr><tr><td>

Flow Templates for Notifications

</td><td>

1.2.4

</td><td>

2024-06-06

</td></tr><tr><td>

Flow Templates for Service Desk

</td><td>

1.0.3

</td><td>

2023-04-06

</td></tr><tr><td>

Flow troubleshooting agent

</td><td>

1.0.12

</td><td>

2026-09-10

</td></tr><tr><td>

Forecast planning analysis

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Form data collector

</td><td>

3.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

Form data collector

</td><td>

3.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

Formula Builder

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Formula Builder

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Formula Builder

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Formula builder connected

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Fortify Application Vulnerability Integration

</td><td>

31.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Foundation Data Sync

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Foundation Data Sync for Consumers

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Foundation Data Sync for Providers

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

FSM Configurable Dispatcher Workspace

</td><td>

30.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

FSM Configurable Workspace

</td><td>

30.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

FSM Scheduling AI Agent Collection

</td><td>

2.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

FSM: Work Order Management

</td><td>

2.1.6

</td><td>

2026-09-10

</td></tr><tr><td>

FSO - Advanced

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

FSO - Advanced

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

FSO - Foundation

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

FSO - Foundation

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

FSO - Prime

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

FSO - Prime

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

FSO Process Mining Content Pack

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Gantt UI Builder Component

</td><td>

26.1.4

</td><td>

2026-09-10

</td></tr><tr><td>

GC Dashboard

</td><td>

2.0.5

</td><td>

2025-12-11

</td></tr><tr><td>

Geo Map component

</td><td>

1.2.0

</td><td>

2025-07-31

</td></tr><tr><td>

Gifts and Entertainment Compliance

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Github Application Vulnerability Integration

</td><td>

30.2.4

</td><td>

2026-08-07

</td></tr><tr><td>

GitHub Spoke

</td><td>

3.6.4

</td><td>

2026-08-07

</td></tr><tr><td>

GitLab Spoke

</td><td>

2.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Gmail Spoke

</td><td>

1.3.3

</td><td>

2025-12-11

</td></tr><tr><td>

Google Calendar Spoke

</td><td>

2.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

Google Chat Spoke

</td><td>

1.2.0

</td><td>

2025-09-10

</td></tr><tr><td>

Google Cloud Datastore Spoke

</td><td>

1.0.3

</td><td>

2023-09-07

</td></tr><tr><td>

Google Cloud DNS Spoke

</td><td>

1.0.2

</td><td>

2022-09-01

</td></tr><tr><td>

Google Cloud Functions Spoke

</td><td>

1.0.3

</td><td>

2025-06-05

</td></tr><tr><td>

Google Cloud Load Balancer Spoke

</td><td>

1.0.2

</td><td>

2023-09-07

</td></tr><tr><td>

Google Cloud Pub Sub Spoke

</td><td>

1.0.4

</td><td>

2024-09-10

</td></tr><tr><td>

Google Cloud SQL Spoke

</td><td>

1.0.2

</td><td>

2023-09-07

</td></tr><tr><td>

Google Cloud Storage Spoke

</td><td>

1.1.1

</td><td>

2025-12-11

</td></tr><tr><td>

Google Cloud Translator Service Spoke

</td><td>

3.2.8

</td><td>

2026-06-16

</td></tr><tr><td>

Google Cloud Virtual Network Spoke

</td><td>

1.0.5

</td><td>

2023-09-07

</td></tr><tr><td>

Google Cloud VPC Access Spoke

</td><td>

1.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

Google Compute Engine Spoke

</td><td>

1.0.5

</td><td>

2024-09-10

</td></tr><tr><td>

Google Directory Spoke

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Google Docs Spoke

</td><td>

1.3.0

</td><td>

2025-09-10

</td></tr><tr><td>

Google Drive Spoke

</td><td>

2.3.0

</td><td>

2025-09-10

</td></tr><tr><td>

Google Identity And Access Spoke

</td><td>

1.1.1

</td><td>

2022-09-01

</td></tr><tr><td>

Google Meet Spoke

</td><td>

1.2.1

</td><td>

2025-11-06

</td></tr><tr><td>

Google Persistent Disk Spoke

</td><td>

1.0.2

</td><td>

2022-09-01

</td></tr><tr><td>

Google Sheets Spoke

</td><td>

1.0.7

</td><td>

2023-09-20

</td></tr><tr><td>

Google Tasks Spoke

</td><td>

1.4.0

</td><td>

2025-09-10

</td></tr><tr><td>

GoTo Spoke

</td><td>

2.0.1

</td><td>

2021-08-19

</td></tr><tr><td>

GOV.UK Developer Toolkit

</td><td>

1.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

GovNotify Spoke

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Grants Management Playbook

</td><td>

1.41.0

</td><td>

2026-07-09

</td></tr><tr><td>

GRC Case Management Core

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

GRC Change Management Core

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

GRC Common GenAI

</td><td>

23.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

GRC Compliance Case Management Advanced

</td><td>

18.1.1

</td><td>

2024-06-06

</td></tr><tr><td>

GRC Compliance Case Management Full Access

</td><td>

18.1.1

</td><td>

2024-06-06

</td></tr><tr><td>

GRC Employee User

</td><td>

19.0.1

</td><td>

2024-08-01

</td></tr><tr><td>

GRC Feature roles

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

GRC integration with Thomson Reuters Regulatory Intelligence

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC Personal Data Rights

</td><td>

22.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

GRC Privacy Case Management Integration with RadarFirst

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC Shared GenAI

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Advanced Audit

</td><td>

22.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: Advanced Core

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Advanced Dashboards

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Advanced Risk

</td><td>

23.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Advanced Risk Assessment

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Approver Configurator

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Audit Management

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Audit Management Workspace

</td><td>

23.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Business Continuity Management - Core

</td><td>

12.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Business Continuity Management User - Lite

</td><td>

11.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Business Continuity Planning

</td><td>

12.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Business Impact Analysis

</td><td>

12.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Business User - Lite

</td><td>

18.0.0

</td><td>

2024-02-01

</td></tr><tr><td>

GRC: Common Dashboard Elements

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Common Workspace Elements

</td><td>

23.1.4

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Compliance Assessment

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Compliance Case Management

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Compliance Management Workspace

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Compliance UCF

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Composite Entity

</td><td>

22.3.4

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Continuous Authorization and Monitoring

</td><td>

22.3.3

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Continuous Authorization and Monitoring Advanced

</td><td>

21.1.1

</td><td>

2025-12-11

</td></tr><tr><td>

GRC: Continuous Authorization and Monitoring Workspace

</td><td>

22.3.3

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Crisis Management

</td><td>

12.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Crisis Management integration with Everbridge Notifications

</td><td>

12.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Crisis Map

</td><td>

12.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Cyber Risk Institute \(CRI\) Profile Accelerator

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Cybersecurity Controls Accelerator

</td><td>

22.0.6

</td><td>

2026-03-12

</td></tr><tr><td>

GRC: Entity Based Access

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Financial Services Controls Accelerator

</td><td>

22.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

GRC: integrations with third-party content

</td><td>

18.1.0

</td><td>

2024-06-06

</td></tr><tr><td>

GRC: Management Reporting

</td><td>

22.3.3

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Metrics

</td><td>

23.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

GRC: Mobile

</td><td>

18.0.0

</td><td>

2024-02-01

</td></tr><tr><td>

GRC: Model Risk Management

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: NIST CSF Use Case Accelerator

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Operational Resilience

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: Performance Analytics Premium Integration

</td><td>

19.1.0

</td><td>

2024-11-07

</td></tr><tr><td>

GRC: Policy and Compliance integrator

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Policy and Compliance Management

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Predictive Intelligence

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Privacy Case Management

</td><td>

22.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: Privacy Lite User

</td><td>

19.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

GRC: Privacy Management

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: Profiles

</td><td>

23.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Regulatory Change Management

</td><td>

22.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: Regulatory Change Management integration with RSS Feeds

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Risk Heatmap

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Risk Management

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Risk Management Workspace

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Risk Shared Common Components

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: SIG Questionnaire Integration

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

GRC: SOX Content Pack

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: taxonomy management

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Technology Controls Monitoring Accelerator

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

GRC: Vendor Portal

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Vendor Risk Management Workspace

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

GRC: Virtual Agent

</td><td>

19.1.0

</td><td>

2024-11-07

</td></tr><tr><td>

GRC: Workbench

</td><td>

21.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Group-Action Framework

</td><td>

8.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Guest Walk-up Experience for Customer Service

</td><td>

2.2.3

</td><td>

2026-08-07

</td></tr><tr><td>

Guidance

</td><td>

45.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Guidance

</td><td>

45.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Guided Decisions

</td><td>

42.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Guided Decisions

</td><td>

42.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Guided Decisions Experience

</td><td>

43.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Guided Decisions Experience

</td><td>

43.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Guided Self-Service in Employee Center

</td><td>

3.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Guided Setup

</td><td>

7.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Hardware Asset Management

</td><td>

16.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Hardware Asset Management - Advanced

</td><td>

1.0.16

</td><td>

2026-10-08

</td></tr><tr><td>

Hardware Asset Management - Prime

</td><td>

1.0.16

</td><td>

2026-10-08

</td></tr><tr><td>

Hardware Asset Management for DaaS

</td><td>

12.1.1

</td><td>

2026-03-12

</td></tr><tr><td>

Hardware Asset Management for TNI

</td><td>

13.0.0

</td><td>

2025-11-06

</td></tr><tr><td>

Hardware Asset Management for Zero Touch Mobility

</td><td>

12.5.0

</td><td>

2026-02-05

</td></tr><tr><td>

HCLS - Advanced

</td><td>

3.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

HCLS - Advanced

</td><td>

3.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

HCLS - Foundation

</td><td>

3.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

HCLS - Foundation

</td><td>

3.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

HCLS - Prime

</td><td>

3.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

HCLS - Prime

</td><td>

3.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Header App Shell

</td><td>

23.0.0

</td><td>

2023-06-01

</td></tr><tr><td>

Health and Safety - Advanced

</td><td>

1.0.9

</td><td>

2026-10-08

</td></tr><tr><td>

Health and Safety - Foundation

</td><td>

1.0.9

</td><td>

2026-10-08

</td></tr><tr><td>

Health and Safety - Prime

</td><td>

1.0.9

</td><td>

2026-10-08

</td></tr><tr><td>

Health and Safety Case Management

</td><td>

6.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Case Management

</td><td>

6.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Components

</td><td>

12.2.2

</td><td>

2026-10-08

</td></tr><tr><td>

Health and Safety Contractor Management

</td><td>

5.3.2

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Contractor Management

</td><td>

5.3.2

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Core

</td><td>

13.5.0

</td><td>

2026-10-08

</td></tr><tr><td>

Health and Safety Environmental Management

</td><td>

2.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Health and Safety Incident Management

</td><td>

13.3.3

</td><td>

2026-10-08

</td></tr><tr><td>

Health and Safety Incident Management OSHA Content Pack

</td><td>

11.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

Health and Safety Incident Management PA Content Pack

</td><td>

10.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Incident Management PA Content Pack

</td><td>

10.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Risk Management

</td><td>

9.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

Health and Safety Testing

</td><td>

1.27.2

</td><td>

2026-06-16

</td></tr><tr><td>

Health dashboard for AI Control Tower

</td><td>

3.0.11

</td><td>

2025-12-12

</td></tr><tr><td>

Health Log Analytics

</td><td>

40.0.13

</td><td>

2026-06-16

</td></tr><tr><td>

Healthcare and Life Sciences Service Management Core

</td><td>

11.6.2

</td><td>

2026-07-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Computerized Maintenance Management System

</td><td>

7.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Healthcare Operations Core

</td><td>

2.9.0

</td><td>

2026-09-10

</td></tr><tr><td>

Healthcare Operations Orchestration

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Healthcare Operations Orchestration

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Healthcare Professional Data Model

</td><td>

1.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

Hiring Connector

</td><td>

8.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Hiring Core

</td><td>

5.4.1

</td><td>

2026-07-09

</td></tr><tr><td>

Hiring tab

</td><td>

8.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

HL7 FHIR Spoke

</td><td>

2.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

HL7 v2.x Integration

</td><td>

1.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Homepage deprecation help tool

</td><td>

2.0.3

</td><td>

2026-07-09

</td></tr><tr><td>

HR Flow Wizards

</td><td>

1.1.0

</td><td>

2022-05-05

</td></tr><tr><td>

HR Multi Instance Integration Base

</td><td>

2.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

HR Multi Instance Integration for Consumer

</td><td>

2.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

HR Multi Instance Integration for Provider

</td><td>

2.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

HR Service Delivery Advanced Integration with Oracle HCM

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

HR Service Delivery for Healthcare

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

HR Service Delivery for Microsoft 365

</td><td>

3.9.3

</td><td>

2026-06-16

</td></tr><tr><td>

HR Service Delivery for mobile

</td><td>

21.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

HR Service Delivery Integration with Cornerstone OnDemand

</td><td>

1.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

HR Service Delivery Integration with Magnit

</td><td>

2.2.1

</td><td>

2026-07-09

</td></tr><tr><td>

HR Service Delivery integration with Oracle HCM

</td><td>

1.0.12

</td><td>

2026-07-09

</td></tr><tr><td>

HR Service Delivery Integration with Ultimate Kronos Group

</td><td>

2.1.2

</td><td>

2026-07-09

</td></tr><tr><td>

HR Service Delivery NLU Model for Virtual Agent Conversations

</td><td>

22.2.0

</td><td>

2023-11-02

</td></tr><tr><td>

HR Service Delivery Portal UI Components

</td><td>

1.0.5

</td><td>

2024-05-09

</td></tr><tr><td>

HR Service Delivery Virtual Agent Conversations

</td><td>

24.2.11

</td><td>

2026-01-20

</td></tr><tr><td>

HR Success Dashboard indicators

</td><td>

1.0.15

</td><td>

2025-05-01

</td></tr><tr><td>

HR taxonomy

</td><td>

1.2.1

</td><td>

2022-12-01

</td></tr><tr><td>

HR Voice AI Agents

</td><td>

2.4.1

</td><td>

2026-10-08

</td></tr><tr><td>

HRSD - Advanced

</td><td>

2.3.1

</td><td>

2026-10-08

</td></tr><tr><td>

HRSD - Foundation

</td><td>

2.3.1

</td><td>

2026-10-08

</td></tr><tr><td>

HRSD - Prime

</td><td>

2.3.1

</td><td>

2026-10-08

</td></tr><tr><td>

HRSD integration with SuccessFactors

</td><td>

1.5.1

</td><td>

2025-10-16

</td></tr><tr><td>

HRSD Licensing

</td><td>

1.1.9

</td><td>

2026-09-10

</td></tr><tr><td>

HRSD Process Mining Content Pack

</td><td>

6.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

IBM License Compliance for Software Asset Management

</td><td>

7.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

IBM QRadar Integration for Security Operations

</td><td>

10.3.7

</td><td>

2024-11-07

</td></tr><tr><td>

IBM QRadar Offense Ingestion for Security Operations

</td><td>

10.7.4

</td><td>

2026-06-16

</td></tr><tr><td>

IBM watsonx Spoke

</td><td>

1.0.4

</td><td>

2025-01-30

</td></tr><tr><td>

ICW - Foundation

</td><td>

1.0.3

</td><td>

2026-05-05

</td></tr><tr><td>

ICW Core

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

ICW Mobile

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Idea Manager Dashboard

</td><td>

2.2.1

</td><td>

2026-05-05

</td></tr><tr><td>

iManage Spoke

</td><td>

1.1.6

</td><td>

2026-01-20

</td></tr><tr><td>

Impact

</td><td>

12.0.7

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Common

</td><td>

12.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Common

</td><td>

12.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Content

</td><td>

12.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Content

</td><td>

12.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Health Content

</td><td>

7.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - App Engine

</td><td>

3.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - App Engine

</td><td>

3.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Customer Service Management

</td><td>

3.0.4

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Enterprise Architecture

</td><td>

3.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Enterprise Architecture

</td><td>

3.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Governance, Risk, and Compliance

</td><td>

4.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Governance, Risk, and Compliance

</td><td>

4.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - HAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - HAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - HAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - HAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - HAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - HAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - HR Service Delivery

</td><td>

5.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - IT Asset Management

</td><td>

2.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - IT Operations Management

</td><td>

4.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - IT Service Management

</td><td>

6.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - SAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - SAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - SAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - SAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - SAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - SAM

</td><td>

3.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Impact Value Management - Security Operations

</td><td>

4.0.4

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Security Operations

</td><td>

4.0.4

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Strategic Portfolio Management

</td><td>

4.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Impact Value Management - Strategic Portfolio Management

</td><td>

4.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Inbound API Integration Usage

</td><td>

1.1.14

</td><td>

2026-08-07

</td></tr><tr><td>

Incident Communications Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Incident Management for Field Service

</td><td>

1.2.2

</td><td>

2026-08-07

</td></tr><tr><td>

Incident Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Indoor Mapping

</td><td>

1.16.8

</td><td>

2026-06-16

</td></tr><tr><td>

Indoor Mapping Component

</td><td>

1.6.1

</td><td>

2026-06-16

</td></tr><tr><td>

Indoor Mapping for Assets

</td><td>

1.0.2

</td><td>

2025-10-16

</td></tr><tr><td>

Indoor Mapping Service

</td><td>

1.0.8

</td><td>

2025-12-11

</td></tr><tr><td>

Industrial Guided Task

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Industrial Standard

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Industry Core

</td><td>

1.0.9

</td><td>

2022-12-01

</td></tr><tr><td>

Infoblox Spoke

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Information Request Playbook

</td><td>

2.12.1

</td><td>

2026-07-09

</td></tr><tr><td>

Instance Security Center: NLU

</td><td>

3.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

Instance Security Center: NLU

</td><td>

3.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

Instance Security Center: NLU

</td><td>

3.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

Instance Security Center: NLU

</td><td>

3.0.1

</td><td>

2022-09-01

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Instance Security Center: Virtual Agent

</td><td>

3.0.0

</td><td>

2022-02-03

</td></tr><tr><td>

Insurance Claims Core

</td><td>

4.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

Insurance Claims Core

</td><td>

4.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

Insurance Claims Core

</td><td>

4.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

Integrated Risk Management Advanced

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Integrated Risk Management Enterprise

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Integrated Risk Management Foundation

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Integrated Risk Management Prime

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Integrated Risk Management Professional

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Integrated Risk Management Standard

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Integration Commons for CMDB

</td><td>

2.26.0

</td><td>

2026-09-10

</td></tr><tr><td>

Integration Hub Usage Dashboards

</td><td>

3.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

IntegrationHub Enterprise Flow Wizards

</td><td>

1.0.0

</td><td>

2021-08-19

</td></tr><tr><td>

IntegrationHub ETL

</td><td>

3.6.0

</td><td>

2026-09-10

</td></tr><tr><td>

Integrations for Central Vulnerability Database

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Integrations for Manufacturing Commercial Operations

</td><td>

3.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Intelligent Servicing for Fraud

</td><td>

3.0.4

</td><td>

2026-09-24

</td></tr><tr><td>

Intent Discovery

</td><td>

3.3.8

</td><td>

2026-05-05

</td></tr><tr><td>

Interaction Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Interceptor UI for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Interview management

</td><td>

4.0.2

</td><td>

2026-07-09

</td></tr><tr><td>

Inventory Number Management

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Inventory Tracker App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Investigation Framework

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Investigative Case Management Foundation

</td><td>

2.6.0

</td><td>

2026-08-07

</td></tr><tr><td>

Investment Funding

</td><td>

1.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Invicti Application Vulnerability Integration

</td><td>

30.2.4

</td><td>

2026-07-09

</td></tr><tr><td>

Invoice Case Management

</td><td>

13.2.4

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Case Playbook

</td><td>

1.4.3

</td><td>

2026-08-07

</td></tr><tr><td>

Invoice Case Playbook

</td><td>

1.4.3

</td><td>

2026-08-07

</td></tr><tr><td>

Invoice Case Self-Service

</td><td>

1.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Case Self-Service

</td><td>

1.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Case Self-Service

</td><td>

1.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Case Self-Service

</td><td>

1.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Self-Service

</td><td>

1.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Self-Service

</td><td>

1.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Self-Service

</td><td>

1.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

Invoice Self-Service

</td><td>

1.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

IRM Compliance GenAI

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

IRM Risk GenAI

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Issue Auto Resolution for HR

</td><td>

4.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

IT Service Management

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

IT Service Management Advanced

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

IT Service Management AI voice agent collection

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

IT Service Management for Microsoft 365

</td><td>

2.12.3

</td><td>

2026-06-16

</td></tr><tr><td>

ITAM common hub

</td><td>

1.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

ITOM - Advanced

</td><td>

1.1.7

</td><td>

2026-10-08

</td></tr><tr><td>

ITOM AI Agents For Service Mapping

</td><td>

1.4.3

</td><td>

2026-10-08

</td></tr><tr><td>

ITOM AIOPS Config Center

</td><td>

27.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

ITOM Cloud Services Core

</td><td>

4.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

ITOM Configuration Console

</td><td>

28.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

ITOM Content Service

</td><td>

1.8.0

</td><td>

2026-06-16

</td></tr><tr><td>

ITOM Guided Setup - New

</td><td>

27.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

ITOM Infra Services Workspace

</td><td>

2.0.3

</td><td>

2026-07-09

</td></tr><tr><td>

ITOM Line chart

</td><td>

27.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

ITOM Mobile Agent

</td><td>

1.0.0

</td><td>

2025-05-01

</td></tr><tr><td>

ITOM Telemetry Ingest

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

ITOM URL Discovery

</td><td>

1.4.3

</td><td>

2026-08-07

</td></tr><tr><td>

ITSM Admin Experience

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

ITSM Admin Experience Components

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

ITSM Advanced Admin Experience

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

ITSM Analytics

</td><td>

4.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

ITSM Change Admin Experience

</td><td>

1.3.1

</td><td>

2026-10-08

</td></tr><tr><td>

ITSM Common Catalog Content

</td><td>

3.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

ITSM Employee Experience

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

ITSM Employee Slate for Moveworks

</td><td>

1.1.3

</td><td>

2026-08-07

</td></tr><tr><td>

ITSM Enterprise UI Components

</td><td>

3.7.0

</td><td>

2026-07-09

</td></tr><tr><td>

ITSM Fulfiller Experience

</td><td>

3.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

ITSM Mobile Agent

</td><td>

10.3.0

</td><td>

2026-07-09

</td></tr><tr><td>

ITSM NLU Model for Virtual Agent Conversations

</td><td>

8.2.0

</td><td>

2025-05-01

</td></tr><tr><td>

ITSM Process Mining Content Pack

</td><td>

2.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

ITSM Success Dashboard indicators

</td><td>

9.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

ITSM Virtual Agent Conversations

</td><td>

9.3.6

</td><td>

2026-10-08

</td></tr><tr><td>

Jack Henry jXchange Spoke

</td><td>

3.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Jamf Spoke

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Jenkins Spoke

</td><td>

2.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Jenkins v2 Spoke

</td><td>

1.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

Jira Service Management Spoke

</td><td>

2.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Jira Spoke

</td><td>

6.1.3

</td><td>

2026-06-16

</td></tr><tr><td>

Journey Accelerator

</td><td>

6.10.2

</td><td>

2026-09-10

</td></tr><tr><td>

Journey designer

</td><td>

7.6.9

</td><td>

2026-09-10

</td></tr><tr><td>

Kanban board component

</td><td>

26.0.1

</td><td>

2026-02-05

</td></tr><tr><td>

Kanban Components

</td><td>

1.2.0

</td><td>

2026-03-12

</td></tr><tr><td>

Keyboard Shortcuts AI Skills

</td><td>

1.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

KnowBe4 Integration for SecOps

</td><td>

30.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Knowledge API

</td><td>

29.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

Knowledge Capabilities in UI Builder

</td><td>

33.1.4

</td><td>

2026-10-08

</td></tr><tr><td>

Knowledge Graph Affinity Signals

</td><td>

1.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

KPI Framework

</td><td>

7.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Kubernetes Spoke

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Kubernetes Visibility Agent

</td><td>

3.15.0

</td><td>

2026-06-16

</td></tr><tr><td>

Lead Management Application

</td><td>

6.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Lead Management Data Model

</td><td>

6.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Lead-to-Cash Process Management

</td><td>

2.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Leader Hub

</td><td>

1.5.0

</td><td>

2026-03-12

</td></tr><tr><td>

LEAP

</td><td>

4.4.0

</td><td>

2026-10-08

</td></tr><tr><td>

Learning

</td><td>

5.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

Learning Core

</td><td>

9.10.2

</td><td>

2026-08-07

</td></tr><tr><td>

Legal and Contracts Common Utilities

</td><td>

1.2.4

</td><td>

2026-10-08

</td></tr><tr><td>

Legal Conflict of Interest

</td><td>

4.11.0

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Content Review

</td><td>

1.3.0

</td><td>

2025-12-11

</td></tr><tr><td>

Legal Counsel Center

</td><td>

2.5.1

</td><td>

2026-09-10

</td></tr><tr><td>

Legal Digital Forensics

</td><td>

3.12.1

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Hold Notification

</td><td>

1.2.4

</td><td>

2026-07-09

</td></tr><tr><td>

Legal Investigations

</td><td>

3.11.8

</td><td>

2026-08-07

</td></tr><tr><td>

Legal Matter Management

</td><td>

10.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

Legal Mobile

</td><td>

5.6.1

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Practice Apps Core

</td><td>

1.0.2

</td><td>

2023-02-02

</td></tr><tr><td>

Legal Request Management

</td><td>

10.3.4

</td><td>

2026-09-10

</td></tr><tr><td>

Legal Service Delivery - Prime

</td><td>

1.0.18

</td><td>

2026-10-08

</td></tr><tr><td>

Legal Simple Compliance

</td><td>

1.2.5

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Simple Contracts

</td><td>

5.12.0

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Simple Intellectual Property

</td><td>

1.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Simple Privacy

</td><td>

1.2.5

</td><td>

2025-12-11

</td></tr><tr><td>

Legal Stock Preclearance

</td><td>

4.10.1

</td><td>

2026-06-16

</td></tr><tr><td>

Legal Tracker Spoke

</td><td>

1.0.4

</td><td>

2025-01-30

</td></tr><tr><td>

Legal Virtual Agent Conversations

</td><td>

1.3.2

</td><td>

2023-05-04

</td></tr><tr><td>

Lenovo Spoke

</td><td>

1.0.0

</td><td>

2024-02-01

</td></tr><tr><td>

License and Permit Playbook

</td><td>

3.12.6

</td><td>

2026-07-09

</td></tr><tr><td>

List AI Experience

</td><td>

3.1.6

</td><td>

2026-10-08

</td></tr><tr><td>

Live CI View

</td><td>

19.1.2

</td><td>

2023-05-04

</td></tr><tr><td>

Localization Workspace

</td><td>

3.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Log Export Service

</td><td>

3.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Looker Spoke

</td><td>

1.0.2

</td><td>

2025-01-30

</td></tr><tr><td>

Lucidchart Diagramming Spoke

</td><td>

1.1.1

</td><td>

2024-01-04

</td></tr><tr><td>

Lucidchart Integration

</td><td>

2.4.1

</td><td>

2025-01-30

</td></tr><tr><td>

Magnit Spoke

</td><td>

1.2.1

</td><td>

2023-09-07

</td></tr><tr><td>

Major Incident Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Major Issue Management

</td><td>

4.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Major Security Incident Management

</td><td>

3.6.4

</td><td>

2026-08-07

</td></tr><tr><td>

Manage Invoice Operations

</td><td>

1.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

Manage Order Operations

</td><td>

2.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Manage Skills Configurable Page

</td><td>

1.1.13

</td><td>

2025-12-11

</td></tr><tr><td>

Manager Hub

</td><td>

4.10.5

</td><td>

2026-09-10

</td></tr><tr><td>

Manufacturing Commercial Operations Advanced

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

Manufacturing Commercial Operations AI agents collection

</td><td>

5.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Manufacturing Commercial Operations Foundation

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

Manufacturing Commercial Operations Prime

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

Manufacturing Core

</td><td>

5.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Dealer Management

</td><td>

5.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Labor Common

</td><td>

4.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Quality Management

</td><td>

4.1.5

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Recall Claim Management

</td><td>

4.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Recall Claim Management Advanced

</td><td>

4.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Repair Claim Management

</td><td>

4.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Repair Claim Management Advanced

</td><td>

4.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Sales Promotion Claim Management

</td><td>

5.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Sales Promotion Management

</td><td>

5.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Manufacturing Sales Promotion Management Advanced

</td><td>

4.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Map Integrations for Field Service

</td><td>

29.0.8

</td><td>

2026-03-12

</td></tr><tr><td>

Marketplace Core

</td><td>

30.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Matrix report

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

McAfee ePO Integration for Security Operations

</td><td>

10.6.1

</td><td>

2026-06-16

</td></tr><tr><td>

McAfee ESM Integration for Security Operations

</td><td>

10.3.6

</td><td>

2024-11-07

</td></tr><tr><td>

MCP for Strategic Portfolio Management

</td><td>

1.5.0

</td><td>

2026-10-08

</td></tr><tr><td>

Meeting CAB

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Meeting Extensions for Microsoft Teams

</td><td>

1.9.0

</td><td>

2026-07-09

</td></tr><tr><td>

Meeting Watcher - UI Builder Data Resource

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Mentoring

</td><td>

2.4.6

</td><td>

2026-09-10

</td></tr><tr><td>

Metadata Search

</td><td>

1.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Metric data table

</td><td>

22.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Metric Intelligence

</td><td>

2.8.5

</td><td>

2026-08-07

</td></tr><tr><td>

Metric Rules

</td><td>

1.1.4

</td><td>

2024-06-06

</td></tr><tr><td>

Metrics and CI Actions Framework

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Metrikus Spoke

</td><td>

1.0.7

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft 365 for ServiceNow Reporting

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Microsoft Active Directory v2 Spoke

</td><td>

2.5.3

</td><td>

2026-05-05

</td></tr><tr><td>

Microsoft Azure AI Speech Spoke

</td><td>

1.0.1

</td><td>

2025-06-05

</td></tr><tr><td>

Microsoft Azure AI Spoke

</td><td>

1.0.3

</td><td>

2025-01-30

</td></tr><tr><td>

Microsoft Azure Application Insights Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Artifacts Spoke

</td><td>

1.1.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Automation Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Blob Storage Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Cosmos DB Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure DevOps Boards Spoke

</td><td>

3.1.0

</td><td>

2025-09-10

</td></tr><tr><td>

Microsoft Azure DevOps Integration for Agile Development

</td><td>

1.8.0

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Azure DevOps Integrations Common

</td><td>

1.9.2

</td><td>

2026-07-09

</td></tr><tr><td>

Microsoft Azure DevOps Pipelines Spoke

</td><td>

1.0.0

</td><td>

2023-08-03

</td></tr><tr><td>

Microsoft Azure Managed Storage Spoke

</td><td>

2.0.1

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Notification Hub Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure OEM Translator Service Spoke

</td><td>

4.0.2

</td><td>

2025-07-10

</td></tr><tr><td>

Microsoft Azure OpenAI Generative AI Spoke

</td><td>

3.13.0

</td><td>

2026-10-08

</td></tr><tr><td>

Microsoft Azure RBAC Spoke

</td><td>

1.0.2

</td><td>

2025-09-10

</td></tr><tr><td>

Microsoft Azure Resource Management Spoke

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Azure Sentinel Incident Ingestion Integration For Security Operations

</td><td>

11.2.3

</td><td>

2026-05-05

</td></tr><tr><td>

Microsoft Azure SQL Database Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Traffic Manager Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Virtual Machine Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Azure Virtual Network Spoke

</td><td>

2.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Microsoft Defender for Cloud Integration for Security Operations

</td><td>

30.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Microsoft Defender for Office365 Integration for SecOps

</td><td>

30.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Microsoft Defender Incident ingestion integration for Security Operations

</td><td>

4.0.1

</td><td>

2026-05-05

</td></tr><tr><td>

Microsoft Defender Integration for Security Exposure Management

</td><td>

31.4.2

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Dynamics 365 for Finance and Operations Spoke

</td><td>

2.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Dynamics 365 Spoke

</td><td>

1.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Microsoft Dynamics CRM Spoke

</td><td>

1.10.1

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Endpoint Configuration Manager for Investigation

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Microsoft Endpoint Configuration Manager Spoke

</td><td>

1.10.2

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Entra Entitlement Management Spoke

</td><td>

1.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Microsoft Entra ID Integration for Password Reset

</td><td>

3.0.4

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Entra ID Spoke

</td><td>

4.7.5

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Exchange Online for Security Operations

</td><td>

10.7.4

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Exchange Online Spoke

</td><td>

4.0.3

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Exchange Server Spoke

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Graph Security API Alert Ingestion Integration For Security Operations

</td><td>

10.5.5

</td><td>

2026-07-09

</td></tr><tr><td>

Microsoft Integrations - Core

</td><td>

5.10.1

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft Intune Spoke

</td><td>

2.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Office add-in

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Microsoft OneDrive Spoke

</td><td>

2.9.1

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Outlook Add-In for Legal Service Delivery

</td><td>

1.5.0

</td><td>

2025-12-11

</td></tr><tr><td>

Microsoft Security Response Center Spoke

</td><td>

1.3.0

</td><td>

2025-09-10

</td></tr><tr><td>

Microsoft SharePoint File Explorer Connector for Security Incident Response integration

</td><td>

1.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft SharePoint Online Spoke

</td><td>

2.11.3

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Teams Chat Connector for Security Incident Management

</td><td>

1.2.30

</td><td>

2025-10-16

</td></tr><tr><td>

Microsoft Teams Communications Spoke

</td><td>

1.5.1

</td><td>

2026-03-12

</td></tr><tr><td>

Microsoft Teams Graph Spoke

</td><td>

4.5.2

</td><td>

2026-08-07

</td></tr><tr><td>

Microsoft Word Add-in for ServiceNow Contracts

</td><td>

1.8.0

</td><td>

2026-06-16

</td></tr><tr><td>

MID Admin Workspace

</td><td>

2.0.3

</td><td>

2026-08-07

</td></tr><tr><td>

MID Guardian

</td><td>

1.0.4

</td><td>

2025-12-11

</td></tr><tr><td>

MID Server Infrastructure

</td><td>

2.0.3

</td><td>

2026-08-07

</td></tr><tr><td>

MIF Customer Instance

</td><td>

4.1.3

</td><td>

2026-08-07

</td></tr><tr><td>

Migration Utility for Service Operations Workspace

</td><td>

2.3.1

</td><td>

2025-05-01

</td></tr><tr><td>

Milestones

</td><td>

2.9.1

</td><td>

2026-09-10

</td></tr><tr><td>

Miro Spoke

</td><td>

3.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

MISP integration for Security Operations

</td><td>

1.4.6

</td><td>

2026-06-16

</td></tr><tr><td>

Mitigation Controls Monitoring

</td><td>

4.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

Mobile App Builder

</td><td>

28.14.3

</td><td>

2026-08-07

</td></tr><tr><td>

Mobile App Builder API

</td><td>

28.14.0

</td><td>

2026-08-07

</td></tr><tr><td>

Mobile Builder AI

</td><td>

27.6.0

</td><td>

2026-07-09

</td></tr><tr><td>

Mobile Card Builder

</td><td>

27.13.1

</td><td>

2026-06-16

</td></tr><tr><td>

Mobile Custom Localization

</td><td>

1.8.1

</td><td>

2026-08-07

</td></tr><tr><td>

Mobile Publishing

</td><td>

24.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Mobile SDK

</td><td>

2.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

Mobile Time Sheets

</td><td>

2.3.0

</td><td>

2025-12-11

</td></tr><tr><td>

Model Context Protocol Client

</td><td>

2.4.5

</td><td>

2026-10-08

</td></tr><tr><td>

monday.com Spoke

</td><td>

1.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

MS Teams Activities for PAD

</td><td>

1.0.3

</td><td>

2023-01-12

</td></tr><tr><td>

MSIM VTB Task Card

</td><td>

1.0.3

</td><td>

2026-04-09

</td></tr><tr><td>

Multi-case creation framework

</td><td>

3.1.1

</td><td>

2026-07-09

</td></tr><tr><td>

Natural Language Understanding Models for Sourcing and Procurement Operations

</td><td>

2.0.5

</td><td>

2023-05-04

</td></tr><tr><td>

Navex EthicsPoint Spoke

</td><td>

1.0.3

</td><td>

2025-12-11

</td></tr><tr><td>

Network Inventory Advanced

</td><td>

6.2.1

</td><td>

2026-07-09

</td></tr><tr><td>

Network Inventory Core

</td><td>

6.2.2

</td><td>

2026-07-09

</td></tr><tr><td>

Network Inventory Workspace

</td><td>

6.2.1

</td><td>

2026-07-09

</td></tr><tr><td>

News Integration for Supplier Lifecycle Operations

</td><td>

10.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Next Experience All Menu Editing

</td><td>

30.0.16

</td><td>

2026-09-10

</td></tr><tr><td>

Next Experience Readiness Checker

</td><td>

24.0.0

</td><td>

2024-02-01

</td></tr><tr><td>

Node map Experience Component

</td><td>

27.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

Notification Flow Wizards

</td><td>

2.0.1

</td><td>

2022-09-21

</td></tr><tr><td>

Notifications Email Agents

</td><td>

3.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Notifications for Employee Center

</td><td>

2.2.2

</td><td>

2026-09-10

</td></tr><tr><td>

Notify Connector for Microsoft Teams

</td><td>

2.11.0

</td><td>

2026-07-09

</td></tr><tr><td>

Notify UI Components for Configurable Workspaces

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Notify Webex Connector

</td><td>

1.5.0

</td><td>

2026-07-09

</td></tr><tr><td>

Notify Zoom Connector

</td><td>

1.10.0

</td><td>

2026-07-09

</td></tr><tr><td>

Now Assist for Platform for Requestor

</td><td>

3.1.0

</td><td>

2026-05-05

</td></tr><tr><td>

Now Assist for Playbook

</td><td>

28.0.1

</td><td>

2025-12-11

</td></tr><tr><td>

Now Assist for Prompt Assistance

</td><td>

6.1.5

</td><td>

2026-10-08

</td></tr><tr><td>

Now Assist for Service Graph Connectors

</td><td>

1.1.0

</td><td>

2025-01-30

</td></tr><tr><td>

Now Learning Integration

</td><td>

1.0.3

</td><td>

2024-02-01

</td></tr><tr><td>

Now Mobile

</td><td>

30.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

Now Mobile

</td><td>

30.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

Now Mobile

</td><td>

30.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

Now Mobile

</td><td>

30.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

now-visualization-extensions

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

Obligation Management

</td><td>

1.8.3

</td><td>

2026-08-07

</td></tr><tr><td>

Observability Commons for CMDB

</td><td>

1.1.0

</td><td>

2023-11-02

</td></tr><tr><td>

Okta Spoke

</td><td>

4.8.0

</td><td>

2026-06-16

</td></tr><tr><td>

Omnichannel Callback for Customer Service Management

</td><td>

1.7.0

</td><td>

2026-07-09

</td></tr><tr><td>

On Call Scheduling for Service Operations Workspace

</td><td>

9.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

On-Call UI Components for Configurable Workspaces

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

One-time Password Generator

</td><td>

1.4.2

</td><td>

2026-08-07

</td></tr><tr><td>

OneLogin Spoke

</td><td>

1.0.2

</td><td>

2023-09-07

</td></tr><tr><td>

OpenAI Generative AI Spoke

</td><td>

3.4.0

</td><td>

2025-07-31

</td></tr><tr><td>

Operational Sustainability Integration with Concur

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Sustainability Integration with DEX

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Sustainability Integration with Socialsuite

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Sustainability Integration with Urjanet

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Sustainability Integration with Watershed

</td><td>

22.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

Operational Sustainability Integration with Workday

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Sustainability Management

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Operational Sustainability Management Advanced

</td><td>

23.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Operational Sustainability Management Prime

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

Operational Sustainability Risk Management

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Technology Security Incident Response

</td><td>

1.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Operational Technology Setup

</td><td>

1.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Opportunity Management Application

</td><td>

14.1.12

</td><td>

2026-10-08

</td></tr><tr><td>

Opportunity Management Data Model

</td><td>

14.2.12

</td><td>

2026-10-08

</td></tr><tr><td>

Opportunity Management for Business Locations

</td><td>

2.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

Opportunity Management for Channel Partners

</td><td>

4.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Opportunity Management ML

</td><td>

1.0.8

</td><td>

2026-07-09

</td></tr><tr><td>

Opportunity Marketplace

</td><td>

2.7.4

</td><td>

2026-09-10

</td></tr><tr><td>

Oracle Autonomous DB Spoke

</td><td>

1.0.6

</td><td>

2022-12-01

</td></tr><tr><td>

Oracle Block Storage Spoke

</td><td>

1.0.4

</td><td>

2022-12-01

</td></tr><tr><td>

Oracle Boot Volume Spoke

</td><td>

1.0.6

</td><td>

2022-12-01

</td></tr><tr><td>

Oracle Cloud IAM Spoke

</td><td>

1.1.4

</td><td>

2026-06-16

</td></tr><tr><td>

Oracle Compute Engine Spoke

</td><td>

1.0.4

</td><td>

2022-12-01

</td></tr><tr><td>

Oracle EBS Spoke

</td><td>

1.14.0

</td><td>

2026-06-16

</td></tr><tr><td>

Oracle Financial Cloud Spoke

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Oracle HCM Cloud Spoke

</td><td>

4.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Oracle Netsuite Spoke

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Oracle Object Storage Management Spoke

</td><td>

1.0.3

</td><td>

2022-09-21

</td></tr><tr><td>

Oracle Peoplesoft Financial Spoke

</td><td>

1.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Oracle Virtual Cloud Network Spoke

</td><td>

1.0.4

</td><td>

2022-12-01

</td></tr><tr><td>

Order Case Playbook

</td><td>

2.0.0

</td><td>

2026-08-07

</td></tr><tr><td>

Order Case Playbook

</td><td>

2.0.0

</td><td>

2026-08-07

</td></tr><tr><td>

Order Case Self Service

</td><td>

2.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Order Case Self Service

</td><td>

2.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Order Case Self Service

</td><td>

2.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Order Case Self Service

</td><td>

2.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Order Management

</td><td>

5.0.0

</td><td>

2023-02-02

</td></tr><tr><td>

Order Management

</td><td>

18.3.3

</td><td>

2026-09-10

</td></tr><tr><td>

Order Management for Business Locations

</td><td>

2.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

Order Management for Channel Partners

</td><td>

5.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Order Management for Telecom, Media and Tech

</td><td>

14.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Management Portal

</td><td>

2.1.0

</td><td>

2025-07-31

</td></tr><tr><td>

Order Operations Case Management

</td><td>

3.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Order Operations Case Management

</td><td>

3.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Order Operations Case Management

</td><td>

3.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Order Operations Case Management

</td><td>

3.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Order Qualification Management

</td><td>

5.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Order Qualification Management

</td><td>

5.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Order Qualification Management

</td><td>

5.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Order to cash common architecture

</td><td>

1.6.6

</td><td>

2026-09-10

</td></tr><tr><td>

OT Asset Management

</td><td>

2.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

OT Asset Management Advanced

</td><td>

2.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

OT Enhanced Access Control

</td><td>

1.0.3

</td><td>

2026-06-16

</td></tr><tr><td>

OT Manager Foundation

</td><td>

3.3.3

</td><td>

2026-06-16

</td></tr><tr><td>

OTSM Advanced

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

OTSM Foundation

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

OTSM Prime

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

Outlook Actionable Messages

</td><td>

4.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

Outsourced Customer Service

</td><td>

2.6.0

</td><td>

2026-09-24

</td></tr><tr><td>

PA AI Tools

</td><td>

1.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

PagerDuty Spoke

</td><td>

1.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Palo Alto Networks NGFW for Security Operations

</td><td>

10.5.3

</td><td>

2026-06-16

</td></tr><tr><td>

Parallel Review and Feedback

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

Participant Suggestions

</td><td>

2.0.1

</td><td>

2024-08-01

</td></tr><tr><td>

Partner Relationship Management

</td><td>

9.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Password Reset for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Password Reset for Virtual Agent

</td><td>

5.0.6

</td><td>

2025-07-31

</td></tr><tr><td>

Password Reset integration for Microsoft Active Directory

</td><td>

4.0.0

</td><td>

2025-07-31

</td></tr><tr><td>

Password Reset integration with Google Directory

</td><td>

1.0.3

</td><td>

2023-06-01

</td></tr><tr><td>

Password Reset integration with Okta

</td><td>

1.1.2

</td><td>

2023-04-06

</td></tr><tr><td>

Password Reset UI components for Configurable Workspaces

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Patch Management Data Model

</td><td>

1.0.4

</td><td>

2025-05-01

</td></tr><tr><td>

Pattern Designer Enhancements

</td><td>

3.10.0

</td><td>

2026-06-16

</td></tr><tr><td>

Payment Card

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Payment Card

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Payment Card

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Payment framework for conversational channels

</td><td>

1.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

Performance Analytics - Content Engagement Analytics

</td><td>

31.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analytics - Content Engagement Analytics

</td><td>

31.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analytics - Content Engagement Analytics

</td><td>

31.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analytics - Content Engagement Analytics

</td><td>

31.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analytics - Content Engagement Analytics

</td><td>

31.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analytics - Content Engagement Analytics

</td><td>

31.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analytics - Content Pack - Guided Tours

</td><td>

1.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Performance Analytics - Portal Analytics

</td><td>

30.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Performance Analytics - Portal Analytics

</td><td>

30.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Performance Analytics - Portal Analytics

</td><td>

30.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Performance Analytics - Portal Analytics

</td><td>

30.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Performance Analytics - Portal Analytics

</td><td>

30.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Performance Analytics Content Pack - Vendor Management Workspace

</td><td>

2.0.1

</td><td>

2024-11-07

</td></tr><tr><td>

Performance Analytics Content Pack for Agile 2.0

</td><td>

1.4.6

</td><td>

2025-12-11

</td></tr><tr><td>

Performance Analytics Content Pack for Cloud Resources

</td><td>

1.6.0

</td><td>

2026-08-07

</td></tr><tr><td>

Performance Analytics Content Pack for Essential SAFe

</td><td>

1.4.2

</td><td>

2023-09-20

</td></tr><tr><td>

Performance Analytics Content Pack for FSO

</td><td>

2.0.2

</td><td>

2026-09-24

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Healthcare CDM

</td><td>

4.0.0

</td><td>

2024-05-09

</td></tr><tr><td>

Performance Analytics Content Pack for Legal Service Delivery

</td><td>

2.7.0

</td><td>

2025-12-11

</td></tr><tr><td>

Performance Analytics Content Pack for Public Sector Digital Services

</td><td>

2.0.3

</td><td>

2024-09-10

</td></tr><tr><td>

Performance Analytics for Configuration Compliance

</td><td>

30.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Performance Analytics for Security Incident Response

</td><td>

10.5.2

</td><td>

2025-05-01

</td></tr><tr><td>

Performance Analytics for Sourcing and Procurement Operations

</td><td>

4.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Performance Analytics for Vulnerability Response

</td><td>

30.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Performance Analyzer Page

</td><td>

3.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Performance Appraisal App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Physical Assets

</td><td>

2.3.0

</td><td>

2026-03-12

</td></tr><tr><td>

Pipeline

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

Planned Maintenance Management

</td><td>

2.14.0

</td><td>

2026-06-16

</td></tr><tr><td>

Planned Task Common

</td><td>

1.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Playbook Experience

</td><td>

30.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

Playbook Experience Components

</td><td>

30.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Playbooks for Customer Service Management

</td><td>

6.7.1

</td><td>

2026-09-10

</td></tr><tr><td>

Playbooks for Field Service Management

</td><td>

2.0.5

</td><td>

2025-07-31

</td></tr><tr><td>

Playbooks for Sourcing and Procurement Operations

</td><td>

8.5.5

</td><td>

2026-03-12

</td></tr><tr><td>

Plivo Spoke

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Pluralsight Spoke

</td><td>

1.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Policy as Code Engine

</td><td>

3.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

policy-as-code-engine-ui

</td><td>

3.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

POM - Foundation

</td><td>

1.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

POM - Prime

</td><td>

1.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Portal navigation demo

</td><td>

27.0.0

</td><td>

2025-06-05

</td></tr><tr><td>

Portal Next Experience Theme

</td><td>

24.4.0

</td><td>

2026-08-07

</td></tr><tr><td>

Portfolio Planning integrations for Shared Infrastructure

</td><td>

3.12.3

</td><td>

2026-10-08

</td></tr><tr><td>

Portfolio Planning with PPM, Agile 2.0, and SAFe

</td><td>

4.7.4

</td><td>

2026-10-08

</td></tr><tr><td>

Post Assessment Actions for Smart Assessments

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

PPM Collaboration

</td><td>

2.1.0

</td><td>

2024-11-07

</td></tr><tr><td>

Predictive Intelligence for Legal Service Delivery

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Predictive Intelligence for User Reported Phishing

</td><td>

10.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Predictive Intelligence Store App

</td><td>

1.0.3

</td><td>

2025-12-11

</td></tr><tr><td>

Preferred tables

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Preferred tables

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Preferred tables

</td><td>

29.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Price Management

</td><td>

18.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Primary Data Integration with Coupa

</td><td>

4.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Primary Data Integration with Oracle

</td><td>

3.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Primary Data Integration with Oracle Financial Cloud

</td><td>

1.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Primary Data Integration with SAP

</td><td>

5.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Primary Data Integration with SAP Ariba

</td><td>

1.5.1

</td><td>

2026-06-16

</td></tr><tr><td>

Prisma AIRS Integration for AI Security Exposure Management

</td><td>

1.0.3

</td><td>

2026-06-16

</td></tr><tr><td>

Privacy Employee User

</td><td>

19.0.1

</td><td>

2024-08-01

</td></tr><tr><td>

Privacy Management Advanced

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Privacy Management Content

</td><td>

22.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Privacy Management Prime

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Private cloud orchestration

</td><td>

1.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Proactive Customer Service Operations

</td><td>

25.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Proactive Customer Service Operations with Event Management

</td><td>

25.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Proactive Engagement

</td><td>

5.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Proactive Engagement

</td><td>

5.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

Proactive Prompts

</td><td>

3.5.1

</td><td>

2026-06-16

</td></tr><tr><td>

Proactive Service Experience Workflows

</td><td>

8.6.8

</td><td>

2026-08-07

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Proactive Triggers

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Problem Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Problem Management Migration Utility

</td><td>

2.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

Process Automation Content

</td><td>

28.1.6

</td><td>

2026-05-05

</td></tr><tr><td>

Process Automation Designer

</td><td>

30.1.7

</td><td>

2026-09-10

</td></tr><tr><td>

Process Automation Experience Demo

</td><td>

28.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

Process Mining Content Pack for CSM

</td><td>

23.3.0

</td><td>

2026-04-09

</td></tr><tr><td>

Process Mining Content Pack for FSM

</td><td>

1.5.0

</td><td>

2026-03-12

</td></tr><tr><td>

Process Mining Content Pack for SPM

</td><td>

1.0.2

</td><td>

2026-03-12

</td></tr><tr><td>

Process Mining for Source-to-Pay Operations

</td><td>

1.0.1

</td><td>

2024-08-01

</td></tr><tr><td>

Process Mining for Telecommunications

</td><td>

5.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Process Mining for Telecommunications

</td><td>

5.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Procurement Case Management

</td><td>

20.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Procurement File Transfer Framework

</td><td>

3.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

Procurement for Field Service

</td><td>

3.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product and pricing rules

</td><td>

10.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Product Capability Core

</td><td>

2.2.7

</td><td>

2026-08-07

</td></tr><tr><td>

Product Catalog Advanced

</td><td>

10.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

Product Catalog Advanced

</td><td>

10.5.0

</td><td>

2026-09-10

</td></tr><tr><td>

Product Catalog Management Core

</td><td>

20.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

Product Catalog Management Portal

</td><td>

2.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Product Conditions Core

</td><td>

4.6.9

</td><td>

2026-09-10

</td></tr><tr><td>

Product Configurator

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product Configurator

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product Configurator

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product Configurator

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product Configurator

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product Configurator

</td><td>

1.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Product Inventory Advanced

</td><td>

14.3.3

</td><td>

2026-09-10

</td></tr><tr><td>

Product Inventory Advanced

</td><td>

14.3.3

</td><td>

2026-09-10

</td></tr><tr><td>

Product Offering Recommendations

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Product Offering Recommendations

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Product Offering Recommendations

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Product Support for Technology

</td><td>

4.3.12

</td><td>

2026-08-07

</td></tr><tr><td>

Profanity filter for agent chat

</td><td>

3.0.17

</td><td>

2026-09-10

</td></tr><tr><td>

Profanity filter for agent chat

</td><td>

3.0.17

</td><td>

2026-09-10

</td></tr><tr><td>

Profanity filter for agent chat

</td><td>

3.0.17

</td><td>

2026-09-10

</td></tr><tr><td>

Professional Data Model

</td><td>

1.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Project Costing for Sourcing and Procurement Operations

</td><td>

4.0.3

</td><td>

2026-08-07

</td></tr><tr><td>

prompt-management

</td><td>

3.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

Proxy Actions for Field Service Management

</td><td>

1.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

PSDS - Advanced

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

PSDS - Foundation

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

PSDS - Prime

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

PSDS Investigative Case Management

</td><td>

2.7.0

</td><td>

2026-08-07

</td></tr><tr><td>

Public Sector Digital Services AI Agent Collection

</td><td>

2.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Public Sector Digital Services Core

</td><td>

15.0.6

</td><td>

2026-09-10

</td></tr><tr><td>

Purchase Order Management

</td><td>

3.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Qualtrics Spoke

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Qualys Integration for Security Operations

</td><td>

30.6.3

</td><td>

2026-08-07

</td></tr><tr><td>

Query Generation

</td><td>

7.0.1

</td><td>

2026-10-08

</td></tr><tr><td>

Query Orchestrator

</td><td>

2.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

Quick filter component

</td><td>

27.2.3

</td><td>

2026-06-16

</td></tr><tr><td>

Quick links component for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Quote AI agent

</td><td>

3.0.8

</td><td>

2026-09-10

</td></tr><tr><td>

Quote Management Application

</td><td>

11.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Quote Management Application

</td><td>

11.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Quote Management for Business Locations

</td><td>

2.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

Quote Management for Channel Partners

</td><td>

5.0.2

</td><td>

2026-08-07

</td></tr><tr><td>

RAG for code generation

</td><td>

1.1.14

</td><td>

2026-09-10

</td></tr><tr><td>

Rally Spoke

</td><td>

1.0.3

</td><td>

2023-05-04

</td></tr><tr><td>

Rapid7 Integration for Security Operations

</td><td>

30.3.6

</td><td>

2026-08-07

</td></tr><tr><td>

Recommendation template

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Recommended Actions

</td><td>

44.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

Recommended Actions - Advanced

</td><td>

14.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Recommended Actions - Advanced

</td><td>

14.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Recommended Actions - Advanced

</td><td>

14.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Recommended Actions - Advanced

</td><td>

14.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Recommended Actions for HRSD

</td><td>

1.0.3

</td><td>

2026-07-09

</td></tr><tr><td>

Recommended Actions for ITSM

</td><td>

3.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

Recommended Actions for OTSM

</td><td>

3.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

Recommended Actions for Security Operations

</td><td>

2.3.7

</td><td>

2026-10-08

</td></tr><tr><td>

Recommended Actions for Service

</td><td>

31.0.2

</td><td>

2026-04-09

</td></tr><tr><td>

Recommended Actions for Telecommunications

</td><td>

2.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Record - vertical

</td><td>

23.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

Record lookup connected component

</td><td>

28.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

Record Page for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Recruiter Workspace

</td><td>

8.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Redox Inbound Integration

</td><td>

6.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Redox Inbound Integration

</td><td>

6.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Redox Inbound Integration

</td><td>

6.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Redox Inbound Integration

</td><td>

6.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Redox Inbound Integration

</td><td>

6.0.0

</td><td>

2024-08-01

</td></tr><tr><td>

Regulatory Agency Library

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Related party

</td><td>

1.0.6

</td><td>

2023-02-02

</td></tr><tr><td>

Related party

</td><td>

1.0.6

</td><td>

2023-02-02

</td></tr><tr><td>

Release Timeline Component

</td><td>

1.5.0

</td><td>

2026-03-12

</td></tr><tr><td>

Remedial Actions Framework

</td><td>

9.4.0

</td><td>

2026-09-10

</td></tr><tr><td>

Remediation Core

</td><td>

4.1.5

</td><td>

2026-08-07

</td></tr><tr><td>

Remediation for Security Exposure Management

</td><td>

31.0.12

</td><td>

2026-09-10

</td></tr><tr><td>

Remediation Playbooks

</td><td>

1.1.0

</td><td>

2022-11-03

</td></tr><tr><td>

Remote Hands Request Management

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Reporting UI Component for Workspace

</td><td>

2.5.0

</td><td>

2026-07-09

</td></tr><tr><td>

Request Management for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Requester Experience Templates

</td><td>

1.0.0

</td><td>

2024-11-07

</td></tr><tr><td>

Requirement Intake Diagram

</td><td>

1.0.1

</td><td>

2024-12-05

</td></tr><tr><td>

Resizable panes component

</td><td>

29.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

Resolution Shaper

</td><td>

29.2.4

</td><td>

2026-09-24

</td></tr><tr><td>

Retail Core

</td><td>

8.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Retail MCP Server

</td><td>

2.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

Retry Handler Framework

</td><td>

1.0.2

</td><td>

2022-09-21

</td></tr><tr><td>

Reverse Tunnel

</td><td>

1.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Risk Assessments for Supplier Lifecycle Operations

</td><td>

8.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Risk Assessments Integration for Sourcing and Procurement Operations

</td><td>

1.9.0

</td><td>

2026-03-12

</td></tr><tr><td>

Risk Scoring for Security Exposure Management

</td><td>

30.1.9

</td><td>

2026-09-10

</td></tr><tr><td>

RMA Case Management

</td><td>

2.3.4

</td><td>

2026-09-10

</td></tr><tr><td>

Roadmap UI Builder Component

</td><td>

22.14.3

</td><td>

2026-10-08

</td></tr><tr><td>

Roadmunk Spoke

</td><td>

1.7.1

</td><td>

2026-06-16

</td></tr><tr><td>

RPA Hub

</td><td>

18.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

RPA Plugin Bundle

</td><td>

18.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

RSM - Advanced

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

RSM - Foundation

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

RSM - Prime

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Saba Spoke

</td><td>

1.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

Safe Workplace Dashboard

</td><td>

1.41.2

</td><td>

2026-06-16

</td></tr><tr><td>

Safe Workplace for mobile

</td><td>

2.10.5

</td><td>

2026-06-16

</td></tr><tr><td>

Sales Agreement Data Model

</td><td>

8.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Agreement Management

</td><td>

8.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

Sales and Order Management for Technology Provider - Advanced

</td><td>

1.0.10

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Technology Provider - Prime

</td><td>

1.0.9

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Telecommunications - Advanced

</td><td>

3.0.4

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Telecommunications - Advanced

</td><td>

3.0.4

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Telecommunications - Prime

</td><td>

3.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Telecommunications - Prime

</td><td>

3.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Telecommunications, Media and Technology - Advanced

</td><td>

1.0.10

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management for Telecommunications, Media and Technology - Prime

</td><td>

1.0.12

</td><td>

2026-10-08

</td></tr><tr><td>

Sales and Order Management Mobile Common

</td><td>

29.1.2

</td><td>

2026-03-12

</td></tr><tr><td>

Sales Cart

</td><td>

2.7.1

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Cart

</td><td>

2.7.1

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Common

</td><td>

8.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

Sales Common for Channel Partners

</td><td>

5.0.2

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Development AI Agents

</td><td>

1.0.12

</td><td>

2026-09-10

</td></tr><tr><td>

Sales Forecasting

</td><td>

4.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Quota Application

</td><td>

1.2.2

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Quota Data Model

</td><td>

1.2.2

</td><td>

2026-08-07

</td></tr><tr><td>

Sales Territory Management

</td><td>

2.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Salesforce Marketing Cloud Spoke

</td><td>

1.6.2

</td><td>

2026-08-07

</td></tr><tr><td>

Salesforce Spoke

</td><td>

2.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

SAP Ariba Spoke

</td><td>

1.15.0

</td><td>

2026-06-16

</td></tr><tr><td>

SAP Commerce Cloud Spoke

</td><td>

1.1.0

</td><td>

2023-09-20

</td></tr><tr><td>

SAP Concur Spoke

</td><td>

2.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

SAP ECC IDoc Spoke

</td><td>

1.5.1

</td><td>

2026-04-09

</td></tr><tr><td>

SAP ECC RFC Spoke

</td><td>

2.11.0

</td><td>

2026-08-07

</td></tr><tr><td>

SAP Fieldglass Spoke

</td><td>

1.3.1

</td><td>

2026-08-07

</td></tr><tr><td>

SAP S4 HANA Cloud Spoke

</td><td>

1.3.0

</td><td>

2024-12-05

</td></tr><tr><td>

SAP S4 HANA IDoc Spoke

</td><td>

1.2.1

</td><td>

2026-04-09

</td></tr><tr><td>

SAP S4 HANA OData Spoke

</td><td>

1.12.0

</td><td>

2026-06-16

</td></tr><tr><td>

SAP S4 HANA RFC Spoke

</td><td>

2.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

SBOM Core

</td><td>

6.3.8

</td><td>

2026-08-07

</td></tr><tr><td>

SBOM Response

</td><td>

6.5.6

</td><td>

2026-08-07

</td></tr><tr><td>

Scan Engine

</td><td>

7.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

Scan Engine

</td><td>

7.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

SCCM Usage Metering Spoke

</td><td>

1.0.2

</td><td>

2023-09-07

</td></tr><tr><td>

Scenario Planning for PPM

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

Schedule Optimization

</td><td>

29.1.6

</td><td>

2026-07-09

</td></tr><tr><td>

Scope 3 emissions management

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Screen Summarization

</td><td>

1.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Scrum Common

</td><td>

1.4.5

</td><td>

2025-01-30

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Search Configurations for mobile

</td><td>

29.0.7

</td><td>

2025-05-01

</td></tr><tr><td>

Secops Health Analytics

</td><td>

30.2.0

</td><td>

2026-04-09

</td></tr><tr><td>

Secureworks CTP Spoke

</td><td>

1.0.3

</td><td>

2022-09-21

</td></tr><tr><td>

Secureworks Ticket Ingestion Integration for Security Operations

</td><td>

11.1.4

</td><td>

2026-06-16

</td></tr><tr><td>

Security Case Management common PAD artefacts

</td><td>

1.1.12

</td><td>

2026-01-20

</td></tr><tr><td>

Security Case Management common workspace components

</td><td>

2.1.3

</td><td>

2026-09-10

</td></tr><tr><td>

Security Center

</td><td>

3.5.3

</td><td>

2026-09-10

</td></tr><tr><td>

Security Exposure Management Workspace

</td><td>

30.8.2

</td><td>

2026-10-08

</td></tr><tr><td>

Security Incident Response

</td><td>

14.4.0

</td><td>

2026-09-10

</td></tr><tr><td>

Security Incident Response - Advanced

</td><td>

1.0.10

</td><td>

2026-09-10

</td></tr><tr><td>

Security Incident Response - Foundation

</td><td>

1.0.10

</td><td>

2026-09-10

</td></tr><tr><td>

Security Incident Response - Prime

</td><td>

1.0.10

</td><td>

2026-09-10

</td></tr><tr><td>

Security Incident Response integration with AWS SecurityHub

</td><td>

1.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Incident Response Integration with CrowdStrike Next-Gen SIEM

</td><td>

2.4.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Incident Response integration with FireEye HX

</td><td>

1.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

Security Incident Response integration with Microsoft Defender for Endpoint

</td><td>

1.3.5

</td><td>

2026-06-16

</td></tr><tr><td>

Security Incident Response Integration with Palo Alto Networks XSIAM

</td><td>

3.2.0

</td><td>

2026-08-07

</td></tr><tr><td>

Security Incident Response integration with Proofpoint

</td><td>

1.1.5

</td><td>

2026-08-07

</td></tr><tr><td>

Security Incident Response Integration with Zscaler

</td><td>

11.2.5

</td><td>

2026-07-09

</td></tr><tr><td>

Security Incident Response Mobile

</td><td>

10.4.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Incident Response Process Mining Content Pack

</td><td>

1.0.4

</td><td>

2026-05-05

</td></tr><tr><td>

Security Incident UI Card Component

</td><td>

1.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Security Integration Framework

</td><td>

13.13.0

</td><td>

2026-07-09

</td></tr><tr><td>

Security Operations 'Have I been pwned?' Integration

</td><td>

10.5.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations CrowdStrike Intelligence Integration

</td><td>

10.8.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Hybrid Analysis Integration

</td><td>

10.7.4

</td><td>

2026-07-09

</td></tr><tr><td>

Security Operations LogRhythm Integration

</td><td>

11.2.3

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Metadefender Integration

</td><td>

10.5.1

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Palo Alto Networks - AutoFocus

</td><td>

10.4.0

</td><td>

2025-01-30

</td></tr><tr><td>

Security Operations Palo Alto Networks - WildFire

</td><td>

10.4.0

</td><td>

2025-01-30

</td></tr><tr><td>

Security Operations PhishTank Integration

</td><td>

10.5.3

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Reverse WHOIS Integration

</td><td>

10.5.1

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations RiskIQ Integration

</td><td>

10.4.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Setup Assistant

</td><td>

10.4.41

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Shodan Integration

</td><td>

10.4.2

</td><td>

2026-06-16

</td></tr><tr><td>

Security Operations Spoke

</td><td>

10.6.7

</td><td>

2025-06-05

</td></tr><tr><td>

Security Operations VirusTotal Integration

</td><td>

10.4.1

</td><td>

2025-12-11

</td></tr><tr><td>

Security Posture Control API Connectors

</td><td>

2.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Security Posture Control Core

</td><td>

7.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Security Simulation and Training Integration for SecOps

</td><td>

2.1.3

</td><td>

2024-05-09

</td></tr><tr><td>

Security Support Common

</td><td>

30.7.1

</td><td>

2026-10-08

</td></tr><tr><td>

Security Support Orchestration

</td><td>

12.13.4

</td><td>

2025-01-30

</td></tr><tr><td>

Segment Management

</td><td>

4.0.0

</td><td>

2026-08-07

</td></tr><tr><td>

Self Service for Quote Management

</td><td>

2.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

Service Applicant Information

</td><td>

4.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Service Applicant Program Management

</td><td>

2.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Applicant Program Management

</td><td>

2.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Bridge for Public Sector Digital Services \(PSDS\)

</td><td>

1.0.2

</td><td>

2025-05-01

</td></tr><tr><td>

Service Builder

</td><td>

202607.0.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Builder Components

</td><td>

2.2.0

</td><td>

2025-12-11

</td></tr><tr><td>

Service Catalog AI Core

</td><td>

1.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

Service Catalog for mobile

</td><td>

29.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Service Catalog for mobile

</td><td>

29.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Service Catalog for mobile

</td><td>

29.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Service Catalog for mobile

</td><td>

29.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Service Catalog for mobile

</td><td>

29.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Service Contractor Base

</td><td>

2.4.0

</td><td>

2026-09-24

</td></tr><tr><td>

Service Exchange - Advanced

</td><td>

1.1.13

</td><td>

2026-08-13

</td></tr><tr><td>

Service Exchange - Foundation

</td><td>

1.1.13

</td><td>

2026-08-13

</td></tr><tr><td>

Service Exchange - Prime

</td><td>

1.1.13

</td><td>

2026-08-13

</td></tr><tr><td>

Service Exchange Base

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Service Exchange for Consumers

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Service Exchange for Providers

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Service Exchange Health

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Service Exchange Order Management for Providers

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Service Exchange Remote Process Sync Transport

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Service Graph Connector Dependencies

</td><td>

1.0.0

</td><td>

2021-01-21

</td></tr><tr><td>

Service Graph Connector for Active Directory

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for Akamai API Security

</td><td>

1.1.0

</td><td>

2026-04-09

</td></tr><tr><td>

Service Graph Connector for AWS

</td><td>

2.14.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for ExtraHop

</td><td>

2.0.3

</td><td>

2020-09-16

</td></tr><tr><td>

Service Graph Connector for Fortinet Telco SDWAN

</td><td>

3.0.7

</td><td>

2026-08-07

</td></tr><tr><td>

Service Graph Connector for GCP

</td><td>

1.13.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for Google Chromebooks

</td><td>

1.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Infoblox

</td><td>

1.6.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Jamf

</td><td>

2.15.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Meraki Telco SDWAN

</td><td>

3.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Azure

</td><td>

1.17.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender Endpoint

</td><td>

1.3.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Service Graph Connector for Microsoft Intune

</td><td>

2.9.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Microsoft SCCM

</td><td>

3.9.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Netskope

</td><td>

2.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for NOKIA Altiplano

</td><td>

3.0.8

</td><td>

2026-08-07

</td></tr><tr><td>

Service Graph Connector for NOKIA NSP

</td><td>

1.2.1

</td><td>

2025-12-11

</td></tr><tr><td>

Service Graph Connector for NOKIA NSP

</td><td>

1.2.1

</td><td>

2025-12-11

</td></tr><tr><td>

Service Graph Connector for NOKIA NSP

</td><td>

1.2.1

</td><td>

2025-12-11

</td></tr><tr><td>

Service Graph Connector for Observability - AppDynamics

</td><td>

1.7.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Observability - Datadog

</td><td>

1.5.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Observability - Dynatrace

</td><td>

1.15.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for Observability - Dynatrace SaaS

</td><td>

1.1.4

</td><td>

2026-08-12

</td></tr><tr><td>

Service Graph Connector for Observability - New Relic

</td><td>

1.5.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for OpenTelemetry

</td><td>

1.4.1

</td><td>

2024-05-09

</td></tr><tr><td>

Service Graph Connector for Qualys

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for Rapid7

</td><td>

2.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for SentinelOne

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for ServiceNow OT Discovery

</td><td>

1.0.4

</td><td>

2026-03-12

</td></tr><tr><td>

Service Graph Connector for SolarWinds

</td><td>

2.6.1

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Splunk

</td><td>

4.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Graph Connector for Tanium

</td><td>

1.9.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for Trellix

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector for VeloCloud Telco SDWAN

</td><td>

3.0.6

</td><td>

2026-08-07

</td></tr><tr><td>

Service Graph Connector for VMware Workspace ONE UEM

</td><td>

1.9.1

</td><td>

2026-07-09

</td></tr><tr><td>

Service Graph Connector Licensing

</td><td>

1.0.0

</td><td>

2022-05-05

</td></tr><tr><td>

Service Graph Connector Support Tools

</td><td>

1.0.0

</td><td>

2024-02-01

</td></tr><tr><td>

Service Graph Experience

</td><td>

1.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

Service Graph Workspace - Content

</td><td>

1.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Service Level Management Experience for Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Level Objective Management for Service Operations Workspace

</td><td>

2.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Service Mapping Plus

</td><td>

1.23.2

</td><td>

2026-08-07

</td></tr><tr><td>

Service Observability

</td><td>

1.15.6

</td><td>

2026-08-07

</td></tr><tr><td>

Service Observability UI

</td><td>

1.15.6

</td><td>

2026-08-07

</td></tr><tr><td>

Service Operations Workspace Admin Center

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Alert Automation

</td><td>

25.18.3

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Alert Automation API

</td><td>

25.18.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Alert Automation UI

</td><td>

25.18.1

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Alert Mngmt

</td><td>

27.4.7

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Core

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Express List

</td><td>

27.5.6

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Express List App

</td><td>

27.3.3

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Integrations launchpad

</td><td>

27.3.5

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Integrations launchpad UI

</td><td>

27.3.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace ITOM Apps

</td><td>

27.2.24

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace ITSM Admin Center

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace ITSM Advanced Applications

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace ITSM Applications

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace ITSM Common

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Link View

</td><td>

27.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

Service Operations Workspace Log Analytics

</td><td>

26.7.2

</td><td>

2026-08-07

</td></tr><tr><td>

Service Operations Workspace Metric Explorer

</td><td>

27.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

Service Operations Workspace Metric Explorer APIs

</td><td>

23.4.0

</td><td>

2025-07-31

</td></tr><tr><td>

Service Operations Workspace Service Dashboard

</td><td>

27.4.5

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Service Map Monitoring

</td><td>

26.5.0

</td><td>

2025-07-31

</td></tr><tr><td>

Service Operations Workspace Service Reliability Management \(SRM\) Common

</td><td>

7.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace Supervisor Dashboard

</td><td>

1.3.7

</td><td>

2026-09-10

</td></tr><tr><td>

Service Operations Workspace UI Components

</td><td>

27.4.5

</td><td>

2026-09-10

</td></tr><tr><td>

Service Organization

</td><td>

2.10.1

</td><td>

2026-09-10

</td></tr><tr><td>

Service Reliability Management

</td><td>

7.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Service Request Criteria

</td><td>

3.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Service Request Management App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Service Request Playbook

</td><td>

3.12.0

</td><td>

2026-06-16

</td></tr><tr><td>

Service Test Management

</td><td>

8.0.2

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Add-Ins for Microsoft Office

</td><td>

7.5.1

</td><td>

2026-07-09

</td></tr><tr><td>

ServiceNow Application Repository

</td><td>

2.0.2

</td><td>

2026-07-09

</td></tr><tr><td>

ServiceNow Benchmarks

</td><td>

5.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

ServiceNow Data Catalog

</td><td>

2.0.5

</td><td>

2026-09-24

</td></tr><tr><td>

ServiceNow Data Catalog Graph Explorer

</td><td>

2.0.3

</td><td>

2026-09-24

</td></tr><tr><td>

ServiceNow Document Designer with Word

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Enterprise Asset Management

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow IDE

</td><td>

5.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow IDE Instance Scan extension

</td><td>

1.0.4

</td><td>

2026-03-12

</td></tr><tr><td>

ServiceNow ITOM/OT SU Licensing

</td><td>

3.14.0

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Kafka Consumer

</td><td>

1.0.1

</td><td>

2023-04-06

</td></tr><tr><td>

ServiceNow MCP Registry

</td><td>

1.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto Agents for requestor

</td><td>

3.7.9

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto AI Agents

</td><td>

9.1.7

</td><td>

2026-10-22

</td></tr><tr><td>

ServiceNow Otto AI web agent

</td><td>

34.0.3

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto Chat Integration \(built on Moveworks\)

</td><td>

1.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Accounts Payable Operations \(APO\)

</td><td>

9.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Advanced Approval Management

</td><td>

1.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for AI Search

</td><td>

18.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for AIRC

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for App Engine

</td><td>

30.2.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Automation Center

</td><td>

1.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Care Team Operations

</td><td>

2.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Care Team Operations

</td><td>

2.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Code

</td><td>

28.5.32

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Collaborative Work Management \(CWM\)

</td><td>

7.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Configuration Management Database \(CMDB\)

</td><td>

4.5.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Contract Analysis

</td><td>

1.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Contract Management Pro

</td><td>

2.6.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Conversational Spokes

</td><td>

1.1.2

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Core Business Suite

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Core Business Suite

</td><td>

3.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for CPQ

</td><td>

1.1.8

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Creator

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Employee Center Pro

</td><td>

1.2.4

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Employee Experience

</td><td>

4.4.3

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Enterprise Architecture \(EA\)

</td><td>

7.6.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Enterprise Asset Management

</td><td>

2.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Error Framework

</td><td>

1.2.0

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Finance and Procurement

</td><td>

8.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Financial Services Operations \(FSO\)

</td><td>

5.2.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Hardware Asset Management

</td><td>

5.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Health and Safety

</td><td>

1.6.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for HR Service Delivery \(HRSD\)

</td><td>

13.6.4

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for HRSD - Galileo Inside

</td><td>

2.3.7

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for ICW

</td><td>

1.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Impact

</td><td>

7.0.6

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Integrated Risk Management

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Integration Hub

</td><td>

2.3.2

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Legal Service Delivery

</td><td>

1.9.7

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Manufacturing Commercial Operations \(MCO\)

</td><td>

5.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Operational Sustainability

</td><td>

23.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Opportunity Management

</td><td>

1.2.4

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Order Management

</td><td>

2.4.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Privacy Management

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Process Mining

</td><td>

4.1.5

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Public Sector Digital Services \(PSDS\)

</td><td>

2.6.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Purchase Order Management \(POM\)

</td><td>

1.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Retail Service Management

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for RPA Hub

</td><td>

5.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Sales and Order Management for Telecommunications

</td><td>

5.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Sales and Order Management for Telecommunications

</td><td>

5.0.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Sales Automation

</td><td>

1.2.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Security Incident Response \(SIR\)

</td><td>

6.6.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Security Incident Response Integration Toolkit

</td><td>

1.2.5

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Service Exchange

</td><td>

1.1.12

</td><td>

2026-08-13

</td></tr><tr><td>

ServiceNow Otto for Service Quality

</td><td>

2.3.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Smart Assessment Engine

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Spoke Generation

</td><td>

2.0.1

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Supplier Lifecycle Operations \(SLO\)

</td><td>

9.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Talent

</td><td>

1.9.3

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Telecommunications, Media and Technology \(TMT\)

</td><td>

6.0.17

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Third-Party Risk Management

</td><td>

23.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Threat Intelligence Security Center

</td><td>

2.6.1

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Otto for Unified Security Exposure Management

</td><td>

6.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for Vault

</td><td>

3.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Otto for WDF

</td><td>

2.3.4

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Workplace Service Delivery \(WSD\)

</td><td>

1.1.20

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Wrap Up

</td><td>

1.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto for Zero Copy Connector

</td><td>

2.0.6

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Otto in Document Management

</td><td>

4.0.11

</td><td>

2026-09-18

</td></tr><tr><td>

ServiceNow Otto Search Enabler

</td><td>

1.2.8

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Remote Instance Spoke

</td><td>

2.3.2

</td><td>

2026-09-10

</td></tr><tr><td>

ServiceNow Studio

</td><td>

30.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

ServiceNow Studio for App Engine

</td><td>

29.2.7

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Voice

</td><td>

5.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

ServiceNow Voice for HR Service Delivery \(HRSD\)

</td><td>

1.0.5

</td><td>

2025-12-11

</td></tr><tr><td>

ServiceNow Voice for ITSM

</td><td>

4.1.1

</td><td>

2025-12-11

</td></tr><tr><td>

ServiceNow Voice UI components

</td><td>

3.8.4

</td><td>

2026-08-07

</td></tr><tr><td>

SGC Central

</td><td>

2.7.9

</td><td>

2026-10-08

</td></tr><tr><td>

Shared Library for Talent Development

</td><td>

2.5.0

</td><td>

2026-06-16

</td></tr><tr><td>

Shift Handover Application

</td><td>

2.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Shift Planning

</td><td>

7.1.1

</td><td>

2026-07-09

</td></tr><tr><td>

Shift Planning for Configurable Workspace

</td><td>

3.9.0

</td><td>

2026-07-09

</td></tr><tr><td>

Shift Scheduling for Field Service

</td><td>

7.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Shodan Exploit Integration for Security Operations

</td><td>

10.7.0

</td><td>

2022-11-03

</td></tr><tr><td>

Shopping Hub

</td><td>

12.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Shopping Hub Mobile

</td><td>

8.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

Site Mapping for Field Service Management

</td><td>

2.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

Site Reliability Metrics

</td><td>

2.1.7

</td><td>

2023-11-02

</td></tr><tr><td>

Site Reliability Metrics UX

</td><td>

2.1.7

</td><td>

2023-11-02

</td></tr><tr><td>

Site Reliability Operations

</td><td>

14.2.3

</td><td>

2024-05-09

</td></tr><tr><td>

Sitemap Generator

</td><td>

1.3.0

</td><td>

2025-12-11

</td></tr><tr><td>

Skill Review Management

</td><td>

1.6.1

</td><td>

2025-12-11

</td></tr><tr><td>

Skill Review Management

</td><td>

1.6.1

</td><td>

2025-12-11

</td></tr><tr><td>

Skill Review Management

</td><td>

1.6.1

</td><td>

2025-12-11

</td></tr><tr><td>

Skill Review Management

</td><td>

1.6.1

</td><td>

2025-12-11

</td></tr><tr><td>

Skill Review Management

</td><td>

1.6.1

</td><td>

2025-12-11

</td></tr><tr><td>

Skill Rule

</td><td>

1.0.4

</td><td>

2026-09-24

</td></tr><tr><td>

Skills foundation

</td><td>

10.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Skills Industry Data

</td><td>

2.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Skills Workspace

</td><td>

6.1.1

</td><td>

2026-06-16

</td></tr><tr><td>

Slack Activities for PAD

</td><td>

1.0.3

</td><td>

2023-01-12

</td></tr><tr><td>

Slack Chat Connector for Security Incident Management

</td><td>

1.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

Slack Spoke

</td><td>

1.9.3

</td><td>

2026-08-07

</td></tr><tr><td>

SLO - Foundation

</td><td>

2.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

SLO - Prime

</td><td>

2.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Smart Assessment Collaboration

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Smart Assessment Collaboration

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Smart Assessment Collaboration

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Smart Assessment Core

</td><td>

23.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

Smart Assessment for Field Service Questionnaire

</td><td>

3.3.5

</td><td>

2026-09-10

</td></tr><tr><td>

Smart Assessment for Mobile

</td><td>

3.2.3

</td><td>

2026-09-10

</td></tr><tr><td>

Smart Assessment Migration tools

</td><td>

23.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

SmartRecruiters Spoke

</td><td>

1.0.0

</td><td>

2021-11-18

</td></tr><tr><td>

Smartsheet Spoke

</td><td>

2.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-4q-bubble

</td><td>

23.2.3

</td><td>

2026-06-16

</td></tr><tr><td>

sn-actionable-insights

</td><td>

1.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

sn-apm-diagram-builder

</td><td>

3.7.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-attach-article-guidance

</td><td>

32.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

sn-attach-article-guidance

</td><td>

32.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

sn-attach-article-guidance

</td><td>

32.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

sn-chart-renderer

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-circuit-map

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

sn-cmdb-nlq-search

</td><td>

2.3.3

</td><td>

2024-11-07

</td></tr><tr><td>

sn-component-account-hierarchy

</td><td>

29.1.6

</td><td>

2026-09-24

</td></tr><tr><td>

sn-component-guidance-experience

</td><td>

42.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-component-guidance-experience

</td><td>

42.0.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-component-workspace-ribbon

</td><td>

30.0.7

</td><td>

2026-09-24

</td></tr><tr><td>

sn-component-workspace-shn

</td><td>

29.1.6

</td><td>

2026-09-24

</td></tr><tr><td>

sn-csm-custom-activity-tile

</td><td>

4.5.6

</td><td>

2026-09-10

</td></tr><tr><td>

sn-cwm-agile

</td><td>

2.2.1

</td><td>

2026-09-10

</td></tr><tr><td>

sn-docintel-iframe

</td><td>

1.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-docs

</td><td>

7.9.1

</td><td>

2026-09-10

</td></tr><tr><td>

sn-experiment-ui

</td><td>

1.1.20

</td><td>

2026-10-08

</td></tr><tr><td>

sn-formula-kit

</td><td>

1.2.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-fsm-components

</td><td>

30.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

sn-guided-action-experience

</td><td>

42.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-guided-action-experience

</td><td>

42.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-guided-action-experience

</td><td>

42.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-guided-action-experience

</td><td>

42.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-guided-action-playbook-card

</td><td>

35.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-guided-action-playbook-card

</td><td>

35.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

sn-hla-admin-experience

</td><td>

1.0.17

</td><td>

2026-08-07

</td></tr><tr><td>

sn-hr-casecard

</td><td>

1.3.2

</td><td>

2025-12-11

</td></tr><tr><td>

sn-ia-summary-card

</td><td>

1.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

sn-itom-ui-internal

</td><td>

27.6.6

</td><td>

2026-09-10

</td></tr><tr><td>

sn-multipivot

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-next-best-action-list

</td><td>

41.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

sn-next-best-action-list

</td><td>

41.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

sn-next-best-action-list

</td><td>

41.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

sn-par-analytics-list

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-par-forecast-config

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-par-multipivot-extension

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-quick-filter-popover

</td><td>

24.3.1

</td><td>

2026-05-05

</td></tr><tr><td>

sn-rack

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

sn-reusable-impact-framework

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

sn-reusable-impact-framework

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

sn-reusable-impact-framework

</td><td>

22.3.2

</td><td>

2026-06-16

</td></tr><tr><td>

sn-scorecard-list

</td><td>

30.1.2

</td><td>

2026-09-10

</td></tr><tr><td>

sn-smart-assessment-connected

</td><td>

23.0.4

</td><td>

2026-09-10

</td></tr><tr><td>

sn-smart-assessment-designer

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

sn-task-planner

</td><td>

22.16.1

</td><td>

2026-10-08

</td></tr><tr><td>

sn-timer

</td><td>

2.1.0

</td><td>

2026-05-05

</td></tr><tr><td>

sn-topology-map

</td><td>

6.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-ui-builder-templates

</td><td>

25.0.4

</td><td>

2024-02-01

</td></tr><tr><td>

sn-uxf-formula-parser

</td><td>

29.1.0

</td><td>

2026-03-12

</td></tr><tr><td>

sn-wdf-tokenization

</td><td>

3.1.9

</td><td>

2026-10-08

</td></tr><tr><td>

Snowflake Spoke

</td><td>

1.0.3

</td><td>

2025-09-10

</td></tr><tr><td>

Social Benefits Playbook

</td><td>

2.16.1

</td><td>

2026-08-07

</td></tr><tr><td>

Software Asset Management for CPE support

</td><td>

1.0.0

</td><td>

2022-08-04

</td></tr><tr><td>

Software Asset Management integration with Salesforce CRM

</td><td>

2.0.6

</td><td>

2026-06-16

</td></tr><tr><td>

Software Asset Management integration with Salesforce Marketing Cloud

</td><td>

1.2.10

</td><td>

2026-06-16

</td></tr><tr><td>

Software Asset Management integration with SAP S4Hana Cloud

</td><td>

1.0.2

</td><td>

2025-03-12

</td></tr><tr><td>

Software Asset Management integration with SuccessFactors

</td><td>

1.0.1

</td><td>

2024-07-11

</td></tr><tr><td>

Software Asset Management integration with Tableau

</td><td>

1.0.1

</td><td>

2024-08-01

</td></tr><tr><td>

Software Asset Management integration with Workday

</td><td>

1.0.20

</td><td>

2026-08-07

</td></tr><tr><td>

SOM - Advanced

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

SOM - Prime

</td><td>

1.0.1

</td><td>

2026-04-09

</td></tr><tr><td>

SOM for Manufacturing Advanced

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

SOM for Manufacturing Prime

</td><td>

4.0.0

</td><td>

2026-10-08

</td></tr><tr><td>

Source-to-Pay Common Architecture

</td><td>

25.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Source-to-Pay Integration Framework

</td><td>

18.0.3

</td><td>

2026-09-10

</td></tr><tr><td>

Source-to-Pay Operations with Contract Management Pro

</td><td>

2.0.1

</td><td>

2025-05-01

</td></tr><tr><td>

Source-to-Pay Workspace

</td><td>

21.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Sourcing and Procurement Operations Integration with Ariba

</td><td>

1.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Sourcing and Procurement Operations Integration with Coupa

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Sourcing and Procurement operations integration with Oracle

</td><td>

1.1.0

</td><td>

2025-12-11

</td></tr><tr><td>

Sourcing and Procurement operations integration with Oracle Financial Cloud

</td><td>

1.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Sourcing and Procurement Operations Integration with SAP

</td><td>

3.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Sourcing and Purchasing Automation

</td><td>

11.7.0

</td><td>

2026-09-10

</td></tr><tr><td>

Sourcing Pipeline Management

</td><td>

5.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

SOW Funnel Highchart Component

</td><td>

28.3.1

</td><td>

2026-03-12

</td></tr><tr><td>

Special Handling Instruction

</td><td>

27.0.1

</td><td>

2026-09-24

</td></tr><tr><td>

Spend and Savings Management

</td><td>

5.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

Splunk Enterprise Event Ingestion for Security Operations

</td><td>

11.6.4

</td><td>

2026-06-16

</td></tr><tr><td>

Splunk ES Integration for Security Operations

</td><td>

12.5.1

</td><td>

2026-06-16

</td></tr><tr><td>

Splunk Search Integration for Security Operations

</td><td>

10.5.0

</td><td>

2025-07-31

</td></tr><tr><td>

SPM Benchmarking

</td><td>

1.0.0

</td><td>

2022-11-03

</td></tr><tr><td>

SPM Common UI Component

</td><td>

4.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

SPM Enterprise-Wide Deployment

</td><td>

1.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

SPM Retail

</td><td>

2.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

SPM Team Member

</td><td>

1.0.0

</td><td>

2026-04-09

</td></tr><tr><td>

Spoke Generator

</td><td>

5.0.0

</td><td>

2026-08-07

</td></tr><tr><td>

SPW Jira Integrations

</td><td>

1.2.0

</td><td>

2026-07-09

</td></tr><tr><td>

Standard ticket page summarization

</td><td>

1.3.3

</td><td>

2026-08-07

</td></tr><tr><td>

Status Report UI Component for MSIM Workspace

</td><td>

1.0.6

</td><td>

2026-06-16

</td></tr><tr><td>

Strategic Portfolio Management for Telecom Project Templates

</td><td>

2.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

Strategic Spend Tracking for PPM

</td><td>

1.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Stream Connect Designer

</td><td>

6.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

Success Dashboard Common

</td><td>

5.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Success Dashboard Core

</td><td>

9.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

SuccessFactors Learning Spoke

</td><td>

1.1.1

</td><td>

2026-09-10

</td></tr><tr><td>

SuccessFactors Spoke

</td><td>

4.11.1

</td><td>

2026-08-07

</td></tr><tr><td>

Summarization for Order Management

</td><td>

2.2.4

</td><td>

2026-09-10

</td></tr><tr><td>

SumTotal Spoke

</td><td>

1.1.0

</td><td>

2023-03-02

</td></tr><tr><td>

Supplier Case Management

</td><td>

12.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Supplier Collaboration Portal

</td><td>

12.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Supplier Common Architecture

</td><td>

12.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Supplier Lifecycle Operations Integration with Coupa

</td><td>

2.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Supplier Lifecycle Operations Integration with Oracle

</td><td>

1.2.1

</td><td>

2025-12-11

</td></tr><tr><td>

Supplier Lifecycle Operations Integration with Oracle Financial Cloud

</td><td>

1.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

Supplier Lifecycle Operations Integration with SAP

</td><td>

3.0.10

</td><td>

2025-12-11

</td></tr><tr><td>

Supplier Lifecycle Operations Integration with SAP Ariba

</td><td>

2.0.0

</td><td>

2026-06-16

</td></tr><tr><td>

Supplier Operations

</td><td>

8.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Supplier Payment Optimization

</td><td>

7.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Supplier Relationship and Performance Management

</td><td>

11.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

SurveyMonkey Spoke

</td><td>

2.0.6

</td><td>

2024-08-01

</td></tr><tr><td>

Surveys for mobile

</td><td>

1.0.3

</td><td>

2026-03-12

</td></tr><tr><td>

Sustainable IT

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Synthetic Monitoring

</td><td>

1.8.0

</td><td>

2026-08-07

</td></tr><tr><td>

System Events and Jobs Dashboard

</td><td>

3.1.5

</td><td>

2026-03-12

</td></tr><tr><td>

Tableau Spoke

</td><td>

1.0.2

</td><td>

2024-08-01

</td></tr><tr><td>

Tag Based Alert Clustering Engine

</td><td>

18.24.16

</td><td>

2026-09-10

</td></tr><tr><td>

Tag Governance

</td><td>

1.10.0

</td><td>

2026-06-16

</td></tr><tr><td>

Talent Development Core

</td><td>

5.7.1

</td><td>

2026-09-10

</td></tr><tr><td>

Talent feedback

</td><td>

1.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

Talent profile

</td><td>

7.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Targeted Communications

</td><td>

30.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

Task activity timeline

</td><td>

25.4.0

</td><td>

2025-12-11

</td></tr><tr><td>

Task activity timeline

</td><td>

25.4.0

</td><td>

2025-12-11

</td></tr><tr><td>

Task activity timeline

</td><td>

25.4.0

</td><td>

2025-12-11

</td></tr><tr><td>

Task activity timeline

</td><td>

25.4.0

</td><td>

2025-12-11

</td></tr><tr><td>

Task Communications Management UI Components for Configurable Workspaces

</td><td>

9.4.3

</td><td>

2026-09-10

</td></tr><tr><td>

Task Grouping

</td><td>

30.0.12

</td><td>

2026-09-10

</td></tr><tr><td>

Task Intelligence Admin Console

</td><td>

5.4.0

</td><td>

2026-07-09

</td></tr><tr><td>

Task Intelligence for Customer Service

</td><td>

25.4.0

</td><td>

2025-12-11

</td></tr><tr><td>

Task Intelligence for ITSM

</td><td>

8.2.1

</td><td>

2025-12-11

</td></tr><tr><td>

Task Mining Core

</td><td>

4.1.8

</td><td>

2026-08-07

</td></tr><tr><td>

Task Mining Workspace Components

</td><td>

4.1.4

</td><td>

2026-08-07

</td></tr><tr><td>

Task Organizer UI Component for Major Security Incident Management Workspace

</td><td>

1.2.2

</td><td>

2026-04-09

</td></tr><tr><td>

Task Plan Template AI Agents

</td><td>

2.0.1

</td><td>

2026-09-10

</td></tr><tr><td>

Task Plan Templates

</td><td>

5.0.0

</td><td>

2026-09-10

</td></tr><tr><td>

Task Quality Review Management

</td><td>

29.1.1

</td><td>

2026-03-12

</td></tr><tr><td>

Task SLA cards

</td><td>

26.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Task SLA cards

</td><td>

26.0.0

</td><td>

2026-03-12

</td></tr><tr><td>

Tasks for mobile

</td><td>

27.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Tasks for mobile

</td><td>

27.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Tasks for mobile

</td><td>

27.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Tasks for mobile

</td><td>

27.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Tasks for mobile

</td><td>

27.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Tax Engine Integration with Vertex

</td><td>

1.1.3

</td><td>

2026-08-07

</td></tr><tr><td>

Team Contacts App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Team Management for Field Service

</td><td>

7.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Team Performance

</td><td>

202607.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Technician driven sales with Field Service

</td><td>

29.1.2

</td><td>

2026-03-12

</td></tr><tr><td>

Technology Advanced

</td><td>

1.0.14

</td><td>

2026-10-08

</td></tr><tr><td>

Technology Core

</td><td>

4.2.5

</td><td>

2026-08-07

</td></tr><tr><td>

Technology Foundation

</td><td>

1.0.17

</td><td>

2026-10-08

</td></tr><tr><td>

Technology Portfolio Management

</td><td>

1.12.1

</td><td>

2026-09-10

</td></tr><tr><td>

Technology Prime

</td><td>

1.0.14

</td><td>

2026-10-08

</td></tr><tr><td>

Telecom Core

</td><td>

6.6.7

</td><td>

2026-08-07

</td></tr><tr><td>

Telecom Discovery Patterns

</td><td>

3.0.9

</td><td>

2026-08-07

</td></tr><tr><td>

Telecom Service Operations Core

</td><td>

3.0.8

</td><td>

2026-08-07

</td></tr><tr><td>

Telecommunication Open APIs

</td><td>

7.4.0

</td><td>

2026-08-07

</td></tr><tr><td>

Telecommunications Alarm Management Open API

</td><td>

8.4.0

</td><td>

2026-08-07

</td></tr><tr><td>

Telecommunications Customer 360

</td><td>

3.0.4

</td><td>

2026-08-07

</td></tr><tr><td>

Telecommunications, Media and Technology - Advanced

</td><td>

1.0.13

</td><td>

2026-10-08

</td></tr><tr><td>

Telecommunications, Media and Technology - Foundation

</td><td>

1.0.15

</td><td>

2026-10-08

</td></tr><tr><td>

Telecommunications, Media and Technology - Prime

</td><td>

1.0.15

</td><td>

2026-10-08

</td></tr><tr><td>

telemetry-data-connector

</td><td>

2.1.0

</td><td>

2026-08-07

</td></tr><tr><td>

Territory Planning

</td><td>

30.1.3

</td><td>

2026-07-09

</td></tr><tr><td>

Theme Builder

</td><td>

7.1.3

</td><td>

2026-08-13

</td></tr><tr><td>

Theme Builder AI

</td><td>

1.1.0

</td><td>

2026-05-05

</td></tr><tr><td>

Third-party Risk Due Diligence

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Third-party Risk Management

</td><td>

23.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

Third-party Risk Management Advanced

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Third-party Risk Management Professional Plus

</td><td>

23.1.0

</td><td>

2026-10-08

</td></tr><tr><td>

Threat and alert data feeds for Crisis Management

</td><td>

12.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Threat Intelligence

</td><td>

13.4.6

</td><td>

2026-08-07

</td></tr><tr><td>

Threat Intelligence Security Center - Advanced

</td><td>

3.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Threat Intelligence Security Center for Security Operations

</td><td>

4.8.1

</td><td>

2026-09-10

</td></tr><tr><td>

Threat Intelligence Security Center integration with CrowdStrike Falcon EDR

</td><td>

3.0.1

</td><td>

2025-04-03

</td></tr><tr><td>

Threat Intelligence Security Center integration with CrowdStrike Intelligence

</td><td>

3.0.4

</td><td>

2025-03-12

</td></tr><tr><td>

Threat Intelligence Security Center integration with Elasticsearch

</td><td>

3.0.4

</td><td>

2025-05-01

</td></tr><tr><td>

Threat Intelligence Security Center integration with Have I Been Pwned

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Threat Intelligence Security Center integration with Microsoft Defender for Endpoint

</td><td>

1.0.4

</td><td>

2025-06-05

</td></tr><tr><td>

Threat Intelligence Security Center Integration with Palo Alto Networks NGFW

</td><td>

2.0.1

</td><td>

2025-03-12

</td></tr><tr><td>

Threat Intelligence Security Center integration with Shodan

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Threat Intelligence Security Center integration with Splunk Search

</td><td>

3.0.5

</td><td>

2025-03-12

</td></tr><tr><td>

Threat Intelligence Security Center integration with VirusTotal

</td><td>

3.0.3

</td><td>

2025-03-12

</td></tr><tr><td>

Threat Intelligence Security Center integration with WHOIS

</td><td>

5.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Threat Intelligence Support Common

</td><td>

13.8.0

</td><td>

2026-09-10

</td></tr><tr><td>

Threat Intelligence Support Common UI Components

</td><td>

1.1.5

</td><td>

2026-03-12

</td></tr><tr><td>

Tier 2 Data Offload Terms and Conditions

</td><td>

1.0.0

</td><td>

2024-06-06

</td></tr><tr><td>

Time Off Request App Template

</td><td>

29.2.6

</td><td>

2026-08-07

</td></tr><tr><td>

Timeline component

</td><td>

29.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

TNI - Advanced

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

TNI - Advanced

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

TNI - Advanced

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

TNI and DCNAM AI Content Collection

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

TNI and DCNAM AI Content Collection

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

TNI and DCNAM AI Content Collection

</td><td>

2.3.0

</td><td>

2026-09-10

</td></tr><tr><td>

Total Cost of Ownership

</td><td>

1.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Touchpoint Meeting

</td><td>

3.2.5

</td><td>

2026-08-07

</td></tr><tr><td>

Transporter

</td><td>

2.3.29

</td><td>

2026-08-07

</td></tr><tr><td>

Trello Spoke

</td><td>

1.5.1

</td><td>

2026-08-07

</td></tr><tr><td>

Triggers

</td><td>

30.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

TSOM - Advanced

</td><td>

3.0.5

</td><td>

2026-10-08

</td></tr><tr><td>

TSOM - Advanced

</td><td>

3.0.5

</td><td>

2026-10-08

</td></tr><tr><td>

TSOM - Prime

</td><td>

3.0.5

</td><td>

2026-10-08

</td></tr><tr><td>

TSOM - Prime

</td><td>

3.0.5

</td><td>

2026-10-08

</td></tr><tr><td>

TSOM Event Management Connectors

</td><td>

3.0.6

</td><td>

2026-08-07

</td></tr><tr><td>

TSOM Event Management Core

</td><td>

3.0.5

</td><td>

2026-08-07

</td></tr><tr><td>

Twilio Spoke

</td><td>

1.2.0

</td><td>

2023-02-02

</td></tr><tr><td>

UCF Spoke

</td><td>

1.1.0

</td><td>

2023-05-04

</td></tr><tr><td>

Udemy Spoke

</td><td>

1.0.2

</td><td>

2022-12-01

</td></tr><tr><td>

UI Components for Customer Portals

</td><td>

5.1.0

</td><td>

2026-09-10

</td></tr><tr><td>

UI Components of Collaboration for Configurable Workspaces

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

UI Generation

</td><td>

30.0.6

</td><td>

2026-10-08

</td></tr><tr><td>

UI shared library

</td><td>

1.6.3

</td><td>

2026-08-07

</td></tr><tr><td>

UiPath Spoke

</td><td>

2.6.0

</td><td>

2026-06-16

</td></tr><tr><td>

UKG Spoke

</td><td>

3.6.1

</td><td>

2026-07-09

</td></tr><tr><td>

Unified Content Management

</td><td>

23.0.5

</td><td>

2026-09-10

</td></tr><tr><td>

Unified Developer Core

</td><td>

30.1.2

</td><td>

2026-10-08

</td></tr><tr><td>

Unified Security Exposure Management

</td><td>

31.3.1

</td><td>

2026-09-10

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Advanced

</td><td>

2.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Foundation

</td><td>

2.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

Unified Security Exposure Management \(USEM\) - Prime

</td><td>

2.3.0

</td><td>

2026-10-08

</td></tr><tr><td>

Universal MCP Client

</td><td>

1.1.3

</td><td>

2026-10-08

</td></tr><tr><td>

Universal Request for Source-to-Pay Operations

</td><td>

1.2.2

</td><td>

2026-06-16

</td></tr><tr><td>

Universal Request integration with Microsoft Teams

</td><td>

1.0.2

</td><td>

2022-12-01

</td></tr><tr><td>

Universal Task

</td><td>

2.8.0

</td><td>

2026-06-16

</td></tr><tr><td>

Usage Insight Data Export

</td><td>

1.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

Usage Insights Application

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Commons

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Commons Connected

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Funnel

</td><td>

6.3.14

</td><td>

2026-09-24

</td></tr><tr><td>

Usage Insights Funnel Core

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights in Data Visualizations

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Pages

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Query Builder

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Query Builder Core

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Usage Insights Request Manager

</td><td>

6.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

User Experience Analytics API

</td><td>

3.1.2

</td><td>

2024-02-01

</td></tr><tr><td>

User Experience Redirection

</td><td>

1.0.1

</td><td>

2026-03-12

</td></tr><tr><td>

User Sense

</td><td>

1.1.13

</td><td>

2025-12-11

</td></tr><tr><td>

User Surveys

</td><td>

1.5.4

</td><td>

2025-12-11

</td></tr><tr><td>

User Surveys

</td><td>

1.5.4

</td><td>

2025-12-11

</td></tr><tr><td>

User Surveys

</td><td>

1.5.4

</td><td>

2025-12-11

</td></tr><tr><td>

User Surveys

</td><td>

1.5.4

</td><td>

2025-12-11

</td></tr><tr><td>

User Surveys

</td><td>

1.5.4

</td><td>

2025-12-11

</td></tr><tr><td>

Utility Actions Spoke

</td><td>

1.4.1

</td><td>

2026-08-07

</td></tr><tr><td>

UX Commons

</td><td>

29.0.1

</td><td>

2026-06-16

</td></tr><tr><td>

Vaccination Status

</td><td>

1.25.1

</td><td>

2026-06-16

</td></tr><tr><td>

Value stream artifacts

</td><td>

2.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Vault Console

</td><td>

3.1.1

</td><td>

2026-10-08

</td></tr><tr><td>

Vault Suite

</td><td>

1.1.1

</td><td>

2026-08-07

</td></tr><tr><td>

Vendor Management Mobile

</td><td>

1.3.0

</td><td>

2023-08-03

</td></tr><tr><td>

Vendor Manager Workspace

</td><td>

3.5.0

</td><td>

2024-11-07

</td></tr><tr><td>

Vendor Risk Management integration with EcoVadis

</td><td>

22.3.0

</td><td>

2026-06-16

</td></tr><tr><td>

Virtual Agent Adapter Common

</td><td>

6.2.8

</td><td>

2026-10-08

</td></tr><tr><td>

Virtual Agent Adapter Common

</td><td>

6.2.8

</td><td>

2026-10-08

</td></tr><tr><td>

Virtual Agent for PPM

</td><td>

1.0.1

</td><td>

2023-05-04

</td></tr><tr><td>

Virtual Agent for Source-to-Pay Operations

</td><td>

3.11.0

</td><td>

2025-07-31

</td></tr><tr><td>

Virtual Agent Topic Recommendations

</td><td>

4.5.9

</td><td>

2026-09-10

</td></tr><tr><td>

Virtual Agent Topic Recommendations

</td><td>

4.5.9

</td><td>

2026-09-10

</td></tr><tr><td>

Virtual Agent Topic Recommendations

</td><td>

4.5.9

</td><td>

2026-09-10

</td></tr><tr><td>

Virtual Machine Management for Virtual Agent

</td><td>

3.0.11

</td><td>

2023-08-03

</td></tr><tr><td>

Visibility Content

</td><td>

6.35.0

</td><td>

2026-09-10

</td></tr><tr><td>

Voice input for Now Assist

</td><td>

1.5.0

</td><td>

2026-07-09

</td></tr><tr><td>

Vonage Spoke

</td><td>

2.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Vulnerability Assignment Recommendations

</td><td>

1.0.0

</td><td>

2020-11-19

</td></tr><tr><td>

Vulnerability Crisis Management

</td><td>

1.0.1

</td><td>

2024-08-01

</td></tr><tr><td>

Vulnerability Exposure Assessment

</td><td>

30.9.1

</td><td>

2026-09-10

</td></tr><tr><td>

Vulnerability Response

</td><td>

30.9.2

</td><td>

2026-10-08

</td></tr><tr><td>

Vulnerability Response and Configuration Compliance for Containers

</td><td>

30.7.0

</td><td>

2026-08-07

</td></tr><tr><td>

Vulnerability Response Common

</td><td>

30.6.4

</td><td>

2026-10-08

</td></tr><tr><td>

Vulnerability Response Common Workspace

</td><td>

30.9.2

</td><td>

2026-10-08

</td></tr><tr><td>

Vulnerability Response Integration Framework

</td><td>

1.6.4

</td><td>

2026-09-10

</td></tr><tr><td>

Vulnerability Response Integration with Agile Management

</td><td>

1.2.3

</td><td>

2026-06-16

</td></tr><tr><td>

Vulnerability Response Integration with Atlassian Jira

</td><td>

1.1.4

</td><td>

2026-08-07

</td></tr><tr><td>

Vulnerability Response Integration with Black Duck

</td><td>

30.2.1

</td><td>

2026-06-16

</td></tr><tr><td>

Vulnerability Response Integration with CISA

</td><td>

30.2.7

</td><td>

2026-10-08

</td></tr><tr><td>

Vulnerability Response Integration with Claroty CTD

</td><td>

2.0.4

</td><td>

2025-07-31

</td></tr><tr><td>

Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Vulnerability Response Integration with Microsoft Defender for IoT \(On-premises Management Console\)

</td><td>

2.0.2

</td><td>

2024-11-07

</td></tr><tr><td>

Vulnerability Response Integration with NVD

</td><td>

30.4.2

</td><td>

2026-08-07

</td></tr><tr><td>

Vulnerability Response Integration with Palo Alto Networks Prisma Cloud Compute

</td><td>

30.3.1

</td><td>

2026-06-16

</td></tr><tr><td>

Vulnerability Response Integration with Palo Alto Prisma Cloud

</td><td>

30.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Vulnerability Response Integration with Tenable

</td><td>

30.4.4

</td><td>

2026-08-07

</td></tr><tr><td>

Vulnerability Response Integration with Veracode

</td><td>

30.1.3

</td><td>

2026-06-16

</td></tr><tr><td>

Vulnerability Response Integration with Wiz

</td><td>

32.7.0

</td><td>

2026-08-07

</td></tr><tr><td>

Vulnerability Response Licensing and Usage

</td><td>

2.12.0

</td><td>

2026-09-10

</td></tr><tr><td>

Vulnerability Response Mobile

</td><td>

11.1.1

</td><td>

2023-05-04

</td></tr><tr><td>

Vulnerability Response Patch Orchestration

</td><td>

30.2.1

</td><td>

2026-04-09

</td></tr><tr><td>

Vulnerability Response Patch Orchestration with HCL Bigfix

</td><td>

1.3.0

</td><td>

2025-05-01

</td></tr><tr><td>

Vulnerability Response Patch Orchestration with Microsoft SCCM

</td><td>

2.3.9

</td><td>

2026-08-07

</td></tr><tr><td>

Vulnerability Solution Management

</td><td>

10.4.3

</td><td>

2022-12-01

</td></tr><tr><td>

Walk-up Experience for Service Operations Workspace

</td><td>

9.4.2

</td><td>

2026-09-10

</td></tr><tr><td>

Walk-Up for CSM

</td><td>

2.2.1

</td><td>

2026-08-07

</td></tr><tr><td>

WDF external systems

</td><td>

1.0.1

</td><td>

2026-07-09

</td></tr><tr><td>

WDF Unified Hub

</td><td>

1.1.0

</td><td>

2026-07-09

</td></tr><tr><td>

Web Components for Customers

</td><td>

6.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

Web Components for Guest Embeddables

</td><td>

1.0.1

</td><td>

2026-05-05

</td></tr><tr><td>

Web Components Foundation

</td><td>

1.5.0

</td><td>

2026-08-07

</td></tr><tr><td>

Web embeddables core

</td><td>

6.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

WebRTC Voice

</td><td>

1.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

Webviews for mobile

</td><td>

36.2.8

</td><td>

2026-08-07

</td></tr><tr><td>

Whats New Framework Core

</td><td>

1.4.1

</td><td>

2026-09-10

</td></tr><tr><td>

WHOIS Integration for Security Operations

</td><td>

10.4.1

</td><td>

2026-06-16

</td></tr><tr><td>

Word Document Templates

</td><td>

1.10.4

</td><td>

2026-08-07

</td></tr><tr><td>

Work Item Integrations Common

</td><td>

1.15.0

</td><td>

2026-06-16

</td></tr><tr><td>

Work Progress Status for Agile Teams

</td><td>

1.0.4

</td><td>

2025-06-05

</td></tr><tr><td>

Work Progress Status for SAFe

</td><td>

1.0.5

</td><td>

2026-09-24

</td></tr><tr><td>

Work Scheduler for Workforce Optimization

</td><td>

3.3.2

</td><td>

2026-03-12

</td></tr><tr><td>

Work Scheduler for Workforce Optimization

</td><td>

3.3.2

</td><td>

2026-03-12

</td></tr><tr><td>

Work Scheduler for Workforce Optimization

</td><td>

3.3.2

</td><td>

2026-03-12

</td></tr><tr><td>

Workday Financials Spoke

</td><td>

2.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Workday HR Spoke

</td><td>

3.0.2

</td><td>

2026-08-07

</td></tr><tr><td>

Workday Learning Spoke

</td><td>

1.1.4

</td><td>

2024-04-04

</td></tr><tr><td>

Workflow Studio

</td><td>

30.0.7

</td><td>

2026-09-10

</td></tr><tr><td>

Workforce Optimization Common

</td><td>

1.11.0

</td><td>

2026-09-10

</td></tr><tr><td>

Workforce Optimization Configurable Workspace Core

</td><td>

1.14.0

</td><td>

2026-09-10

</td></tr><tr><td>

Workforce Optimization Configurable Workspace UI Components

</td><td>

4.6.5

</td><td>

2026-06-16

</td></tr><tr><td>

Workforce Optimization for CSM Configurable Workspace

</td><td>

5.0.2

</td><td>

2026-07-09

</td></tr><tr><td>

Workforce Optimization for Field Service

</td><td>

7.1.0

</td><td>

2026-06-16

</td></tr><tr><td>

Workforce Optimization for HR

</td><td>

1.1.2

</td><td>

2025-07-31

</td></tr><tr><td>

Workforce Optimization for ITSM Configurable Workspace

</td><td>

2.9.0

</td><td>

2026-05-05

</td></tr><tr><td>

Workforce Optimization for ITSM Configurable Workspace

</td><td>

2.9.0

</td><td>

2026-05-05

</td></tr><tr><td>

Workforce Optimization integration with Microsoft Outlook

</td><td>

1.4.2

</td><td>

2026-07-09

</td></tr><tr><td>

Workfront Spoke

</td><td>

1.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

Workplace Agent for mobile

</td><td>

1.4.5

</td><td>

2026-03-12

</td></tr><tr><td>

Workplace Calendar Synchronization

</td><td>

3.4.16

</td><td>

2026-08-07

</td></tr><tr><td>

Workplace Case Management

</td><td>

1.28.16

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Central

</td><td>

1.16.21

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Concierge

</td><td>

1.7.11

</td><td>

2026-07-09

</td></tr><tr><td>

Workplace Connectors

</td><td>

2.3.8

</td><td>

2026-08-07

</td></tr><tr><td>

Workplace Core

</td><td>

2.29.9

</td><td>

2026-10-08

</td></tr><tr><td>

Workplace from Facebook Spoke

</td><td>

4.2.1

</td><td>

2025-11-06

</td></tr><tr><td>

Workplace Indoor Map Component

</td><td>

1.1.1

</td><td>

2024-08-01

</td></tr><tr><td>

Workplace Indoor Mapping

</td><td>

1.18.9

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Lease Administration

</td><td>

1.8.9

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Maintenance Management

</td><td>

1.11.5

</td><td>

2026-07-09

</td></tr><tr><td>

Workplace Move Management

</td><td>

1.14.13

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace PPE Inventory Management

</td><td>

1.18.2

</td><td>

2026-06-16

</td></tr><tr><td>

Workplace Reservation Management

</td><td>

3.6.6

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Reservations for Microsoft Outlook Add-in

</td><td>

1.12.2

</td><td>

2025-07-31

</td></tr><tr><td>

Workplace Service Delivery Enterprise

</td><td>

1.7.8

</td><td>

2026-07-09

</td></tr><tr><td>

Workplace Service Delivery for Mobile

</td><td>

1.17.5

</td><td>

2026-06-16

</td></tr><tr><td>

Workplace Service Delivery integration with Microsoft Places

</td><td>

1.2.8

</td><td>

2026-03-12

</td></tr><tr><td>

Workplace Service Delivery Professional

</td><td>

1.4.9

</td><td>

2026-07-09

</td></tr><tr><td>

Workplace Service Delivery Suite

</td><td>

2.17.12

</td><td>

2026-07-09

</td></tr><tr><td>

Workplace Services Kiosk

</td><td>

1.5.6

</td><td>

2026-07-09

</td></tr><tr><td>

Workplace Space Management

</td><td>

1.20.21

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Space Mapping

</td><td>

1.20.10

</td><td>

2026-09-10

</td></tr><tr><td>

Workplace Stack Plan

</td><td>

1.5.12

</td><td>

2026-06-16

</td></tr><tr><td>

Workspace App Shell

</td><td>

29.2.0

</td><td>

2026-06-16

</td></tr><tr><td>

Workspace Builder for App Engine

</td><td>

28.2.0

</td><td>

2025-12-11

</td></tr><tr><td>

Workspace Inspector

</td><td>

20.1.1

</td><td>

2025-05-01

</td></tr><tr><td>

Workspace navigation and experience demo

</td><td>

27.1.2

</td><td>

2026-06-16

</td></tr><tr><td>

Wrike Spoke

</td><td>

1.3.0

</td><td>

2025-09-10

</td></tr><tr><td>

WSD - Advanced

</td><td>

1.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

WSD - Foundation

</td><td>

1.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

WSD - Prime

</td><td>

1.0.2

</td><td>

2026-06-16

</td></tr><tr><td>

X Spoke

</td><td>

2.4.0

</td><td>

2026-06-16

</td></tr><tr><td>

YouTube Spoke

</td><td>

1.0.5

</td><td>

2025-07-10

</td></tr><tr><td>

Zendesk Spoke

</td><td>

1.9.0

</td><td>

2026-06-16

</td></tr><tr><td>

Zero Copy Connector for ERP

</td><td>

10.6.0

</td><td>

2026-09-10

</td></tr><tr><td>

Zero Copy Connector Hub

</td><td>

3.2.2

</td><td>

2026-08-07

</td></tr><tr><td>

Zero Copy Connectors

</td><td>

3.1.0

</td><td>

2026-04-09

</td></tr><tr><td>

Zero Copy Connectors Primary

</td><td>

2.3.0

</td><td>

2026-08-07

</td></tr><tr><td>

Zero Touch Service Desk

</td><td>

3.3.3

</td><td>

2026-10-08

</td></tr><tr><td>

Zoom extension for Omnichannel Callback

</td><td>

1.3.7

</td><td>

2026-03-12

</td></tr><tr><td>

Zoom Spoke

</td><td>

4.8.1

</td><td>

2026-08-07

</td></tr></tbody>
</table>**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/release-notes/available-versions.md)

