---
title: Zurich Patch 14
description: The Zurich Patch 14 release contains important problem fixes.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/zurich/release-notes/zurich-patch-14.html
release: zurich
topic_type: reference
last_updated: "2026-12-22"
reading_time_minutes: 26
breadcrumb: [Patches and hotfixes]
---

# Zurich Patch 14

The Zurich Patch 14 release contains important problem fixes.

-   **Zurich Patch 14 was released on December 22, 2026.**
    -   Build date: 12-17-2026\_1421
    -   Build tag: glide-zurich-07-01-2025\_\_patch14-12-02-2026

**Important:** For more information about how to upgrade an instance, see .

For more information about the release cycle, see the [ServiceNow Release Cycle](https://support.servicenow.com/kb_view.do?sysparm_article=KB0547244).

**Note:** This ServiceNow AI Platform® major family release is now available in ServiceNow's Regulated Market environments. For more information about services available in isolated environments, see [KB0743854](https://support.servicenow.com/kb_view.do?sysparm_article=KB0743854).

Zurich Patch 14 includes 351 problem fixes in various categories. The chart below shows the top 10 problem categories included in this patch.

\[Omitted image "prb-chart-zp14.png"\] Alt text: Fixed issues grouped by problem categories bar chart

## Security-related fixes

Zurich Patch 14 includes fixes for security-related problems that affected certain ServiceNow® applications and the ServiceNow AI Platform®. We recommend that customers upgrade to this release for the most secure and up-to-date features. For more details on security problems fixed in Zurich Patch 14, refer to [KB3241248](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241248).

## Changes in Zurich Patch 14

-   **[Available system properties](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/platform-administration/r_AvailableSystemProperties.md)**
    -   **com.snc.documentviewer.attachment\_redaction.enabled**

        Set to **false** to hide the Redact PDF button and menu item for plain attachments in Document Viewer. Document Management documents aren't affected.

        -   Type: Boolean
        -   Default value: true
        -   Location: System Property \[sys\_properties\] table
-   **[Redact sensitive data from documents](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/servicenow-platform/data-redaction-documents.md)**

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

Email Notifications

 PRB2100646

 [KB3227521](https://hi.service-now.com/kb_view.do?sysparm_article=KB3227521)

</td><td>

ServiceNow-owned SMTP email accounts fail ServerIdentity checks

</td><td>

Email accounts provisioned for ServiceNow-owned SMTP servers may fail the server identity check during certificate validation. When this happens, the email accounts are not active and operational, so outbound email from the instance may not be delivered. The failure is caused by a certificate validation issue in the email configuration.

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

AI Experience Framework - Glide

 PRB2137903

</td><td>

TransactionID and transaction stats snapshot aren't exposed to serverscript

</td><td>

 

</td><td>

1.  Create any widget with a server script.
2.  Add it to a page.
3.  Open devtools using 'inspect widget'.

 In the 'Server script' section, see that there's not a transactionID for the server-script execution.

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2141571

</td><td>

'Advanced' checkbox and **Script** fields aren't displayed on the ACL form for the aiux\_experience ACL type

</td><td>

 

</td><td>

1.  Log in as an admin.
2.  Open **System Security** &gt; **Access Control \(ACL\)** &gt; **New**.
3.  Set 'Type' to 'aiux\_page'.
4.  Set 'Operation' to 'read'.
5.  The 'Advanced' checkbox displays.
6.  Change 'Type' to 'aiux\_widget'.
7.  The 'Advanced' checkbox displays.
8.  Change 'Type' to 'aiux\_experience' with 'Operation' as 'read'.

 Expected behavior: 'Advanced' displays, the same as for aiux\_page and aiux\_widget. Selecting it shows the **Script** field.

 Actual behavior: The 'Advanced' checkbox is hidden, and the **Script** field never appears.

</td></tr><tr><td>

AI Experience Framework - Glide

 PRB2152094

</td><td>

True-up version for the sn\_aixf Store app

</td><td>

 

</td><td>

 

</td></tr><tr><td>

AI Search

 PRB1895430

</td><td>

SPSearchResultActions client callable scriptable is not available to unauthenticated users

</td><td>

 

</td><td>

Attempt to navigate to a suggested result in a public portal with an unauthenticated session.

 Observe that no navigation occurs.

</td></tr><tr><td>

AI Security and Privacy Backend

 PRB2129231

</td><td>

Fix the true up version for excessive Now Assist consumption

</td><td>

This issue is related to PRB2093989.

</td><td>

1.  Install the AI Security and Privacy app version 6.0.10.
2.  Verify the AICT Security Threat Analyzer agent state.

 Expected behavior: It should be inactive.

 Actual behavior: It is active.

</td></tr><tr><td>

CMDB Identification and Reconciliation

 PRB2140076

 [KB3234619](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234619)

</td><td>

An upgrade can stall in the fix script sys\_​script\_​fix\_​ 63fb4f7d47 c7431078 d1f43c7 36d43c2 on instances with a large sys\_audit

</td><td>

Some upgrades may take a long time when processing CMDB identification comparison records. On instances that have IRE comparison data \(created when static vs. dynamic identification comparison is enabled\), the upgrade may appear stuck. This is most likely when the audit history is large. During the upgrade, a CMDB fix script fills in new display fields on existing comparison records. On instances with large audit history for the related configuration items, this step can run for many hours or days and delay the upgrade.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Code Signing

 PRB2146895

</td><td>

Signatures generated after 2026-10-20 use the expired Washington certificate and fail verification

</td><td>

Every new signature from a post-expiry Zurich build is invalid. Users see log noise; enforcing paths \(global RCA, MID Secure Package Access\) can block.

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
5.  Check that reconcile\_​duplicate \_​related\_​table\_​config has no row for the incident with 'ignore errors' on.
6.  Remediate the task.
7.  Select **Server A** for the main CI.
8.  In related items, select only **incidents**.
9.  For the duplicate action, select **Delete.**

 Expected behavior: The FAIL incident still points to Server B. The work notes report a related-items merge error. The delete is aborted, so Server B still exists. The task ends in closed-pending / complete-with-error.

 Actual behavior: The work notes say 'Successfully merged related items'. Server B is deleted. The FAIL incident points to a CI that no longer exists. The task closes as complete.

</td></tr><tr><td>

Configuration Management Database \(CMDB\)

 PRB2119178

 [KB3234971](https://hi.service-now.com/kb_view.do?sysparm_article=KB3234971)

</td><td>

CMDB Certification tasks are not being generated when the certification policy is executed

</td><td>

In CMDB Data Manager, there's an issue that results in tasks not being generated for Data Manager Certification Policies, especially on subsequent executions. Certification policies typically generate tasks when they find matching records. When the policies are run again, they continue to identify the same records and add them to new tasks for review. However, due to a recent regression, rerunning a certification policy does not generate new tasks as expected. The processor erroneously skips any record that is part of an existing task, preventing those records from being attached to a new task.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Cost Management

 PRB2077395

</td><td>

'TO' expense lines are missing task and asset after GlideRecordSecure change in Expense​Management​Utils. ​fetch​Values\(\)​

</td><td>

A change was made to GlideRecord to GlideRecordSecure in Expense​Management​Utils.​ fetch​Values\(\)​ that introduced an unhandled null dot-walk in the task branch. In Lines 87 and 93 of fetchValues\(\): asset = gr.cmdb\_ci.asset; cost\_center = gr.cmdb\_ci.cost\_center; GlideRecord returns an empty GlideElement for empty reference fields does dot-walking safely returns empty. GlideRecordSecure returns null and dot-walking throws a RhinoEcmaError. The 'TO' line tasks \(alm\_transfer\_order\_line\_task\) don't have cmdb\_ci populated. When fetchValues\(\) runs for a 'TO' line task source, gr.cmdb\_ci is null and gr.cmdb\_ci.asset throws: 'RhinoEcmaError: Cannot read property 'asset' from null'. This crashes the function before it returns task = gr.sys\_id. Calling the 'Set source allocation fields' business rule \(BR\) never gets the task set on the expense line. The downstream BR 'Set Asset value from task or CI' then skips because its condition requires the task to be non-nil. As a result, the asset is never populated.

</td><td>

1.  Open any instance with Hardware Asset Management installed.
2.  Ensure that an active 'Transfer Order' rate card exists with use\_time\_worked=false.
3.  Create a transfer order with a 'TO' line and 'TO' line task.
4.  Navigate to the 'TO' line task and use 'Record Time' to log time worked.
5.  Close the 'TO' Line Task \(state = Closed Complete\).
6.  Check fm\_expense\_line record created for the task — task and asset fields are empty.
7.  Check syslog for 'Cannot read property 'asset' from null' on ExpenseManagementUtils fetchValues line 87.

 Expected behavior: The expense line has the task = the closed 'TO' line task, asset = the 'TO' line's asset.

 Actual behavior: The expense line has an empty task and an empty asset due to a null dot-walk crash.

</td></tr><tr><td>

Customer Service Core

 PRB2111692

</td><td>

customer\_contact and customer\_account are created without parent tables \(sys\_user, core\_company\) and in the Sales and Service API Core scope instead of Global

</td><td>

The customer\_contact and customer\_account tables are created without their correct parent tables \(sys\_user and core\_company respectively\). This occurs intermittently during installation of the conditional Customer Service Base Entities \(com.snc.cs\_base\) content on the Sales and Service API Core \(sn\_tmt\_core\) plugin, because the order of the conditional plugin content is unreliable. The tables are created in the Sales and Service API Core scope instead of Global and lack inherited fields, which breaks relationships for processes that rely on them, including order processing.

</td><td>

1.  Provision an instance with the Sales and Service API Core \(sn\_tmt\_core\) plugin installed in an instance where the Customer Service plugin loads after it. Customer Service installs Customer Service Base Entities \(com.snc.cs\_base\) as conditional content.
2.  Open the Dictionary \(sys\_db\_object\) record for customer\_contact.

Observe that 'extends table' is empty or does not show sys\_user, and that the table resides in Sales and Service API Core instead of Global.

3.  Open the Dictionary \(sys\_db\_object\) record for customer\_account.

Observe that 'extends table' is empty or does not show core\_company, and that the table resides in Sales and Service API Core instead of Global.

4.  The issue is intermittent because the order of the conditional plugin content is unreliable.

</td></tr><tr><td>

Document Viewer

 PRB2127290

</td><td>

The **Redact PDF** button appears when the document is viewed using the Document Viewer

</td><td>

There is inconsistent visibility of the **Redact PDF** button in the Next Experience Document Viewer.

</td><td>

Select the **View** option for any attached pdf document.

 Observe the **Redact PDF** button.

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

Horizontal Portal Capabilities for Customer Service

 PRB1918820

</td><td>

Login page sessions should be excluded from guest usage metrics

</td><td>

Users question how portal visits are counted in their ServiceNow instance, specifically when they have Customer Service Management licensed but aren't actively using the Customer Portal. Instead, their portal visits are from internal users accessing the HR portal, and they believe these shouldn't be counted according to the product definition. The user points out that their order form states: 'A Visit is a period of activity on the Customer Portal, including a Community visit,' but since they aren't using the Customer Portal, they feel the measurement definition isn't accurate for their product usage.

</td><td>

 

</td></tr><tr><td>

HR Service Delivery

 PRB2068391

</td><td>

The HRSD AI agent run-as user has no configuration to bypass COE security policies

</td><td>

The run-as user of the HRSD AI agent and has no way to bypass COE security policies, so HR case rows are stripped at runtime and the agentic workflow returns no similar records.

</td><td>

1.  Create a COE Security Policy \(sn\_​hr\_​core\_​coe\_​security\_​policy,​ Type = Read\) covering some existing HR cases.
2.  Impersonate the agent and list sn\_hr\_core\_case.
3.  Observe that the rows are gated by the policy are not returned.
4.  Run the 'Predict service and transfer HR Cases' agentic workflow test against one of those HR cases.

 Observe this results in no similar HR cases being returned.

</td></tr><tr><td>

Multi-Instance Framework - Client

 PRB2148286

</td><td>

Multi-Instance Framework \(MIF\) v3.3.2 backport

</td><td>

SR - PCF - Multi-Instance Framework - Client - v3.3.2 is the current Zurich release of the MIF user app \(sn\_mif\). It ships existing MIF fixes to users, with no new features. The fixes cover REST/event-queue message delivery, source and target eligibility checks, manager confirmation and rejection, trust-profile sync, vtable change handling, and Hermes error handling. The app was released as 3.3.3, with the same code as 3.3.2; the bump was needed because of a duplicate artifact registration. These same fixes are already backported to Australia and Brazil, and trued up there with app version 5.0.1. This release brings Zurich to the same level.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2097654

</td><td>

Excessive sn\_um\_instance\_status messages are published for Multi-Instance Framework \(MIF\) vTable changes after the Australia upgrade

</td><td>

After instances upgrade to Australia, upgrade management publishes a high volume of sn\_um\_instance\_status messages for MIF vTable changes. Analysis so far shows the messages coming from the topic at a much higher rate than expected. A related behavior is also covered here: a single failure causes the message to be sent to all recipients. There's unnecessary load on the MIF/Hermes messaging pipeline, which may add to cluster resource pressure.

</td><td>

1.  Take an instance on the pre-Australia release that is connected to MIF.
2.  Upgrade it to Australia through Upgrade Management.
3.  During and after the upgrade, monitor the messages published to \[topic\] for sn\_um\_instance\_status records.
4.  Compare the message count with the actual number of status changes on the instance.

Observe that many more messages are published than real status changes occurred.

5.  Optional: trigger a single delivery failure and observe that the message is re-sent to all recipients.

 Expected behavior: One sn\_um\_instance\_status message per real status change, sent only to the intended recipients.

 Actual behavior: Repeated sn\_um\_instance\_status messages are published for MIF vTable changes after the upgrade, and a single failure fans out to all recipients.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2097690

</td><td>

Stop Multi-Instance Framework \(MIF\) from treating a Hermes topic-lookup timeout as 'topic not found', which triggered an unnecessary createTopic call on an already struggling cluster

</td><td>

MIFTopicManager. topicExists\(\) treats HermesInvalid TopicException as 'topic doesn't exist' and immediately calls createTopic. Glide​Hermes​Topic​Manager .​get​Topic​Metadata\(\)​ wrapped every lookup failure in that same exception, including a client-side timeout waiting on describeTopics\(\). Timeouts are most likely when the cluster is slow or unhealthy, so MIF sent extra admin load at exactly the incorrect time.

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

Release Ops currently uses the Async MIF API, which relies on Hermes. This depends on the MIF cluster being highly available. This tracks replacing that job-based flow with an event-driven model. Instead of Async Hermes, it uses peer-to-peer REST, orchestrated by sysevent. This also covers the architectural change. Because the change touches the path used by many user instances, rollout has to be staged and coordinated with Release Ops and the MIF team.

</td><td>

 

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2099416

</td><td>

MIFUtils.​is​MIFV2​Eligible​To​Run\(\)​ treats Hermes as usable when it is only configured, but when hermes.kafka.disabled=true, MIFConsumerJob logs a SEVERE HermesIllegalStateException on every run

</td><td>

isMIFV2EligibleToRun\(\) is the gate every Multi-Instance Framework \(MIF\) v2 entry point must pass. Its Hermes step only asks whether a Hermes cluster is configured for the MIF service. It never checks whether Hermes is enabled \(hermes.kafka.disabled\). On an instance where Hermes is configured but turned off, the gate returns true; MIF goes on to call Hermes; and the Hermes client throws HermesIllegalStateException straight away. The consumer job logs a full SEVERE stack trace on every scheduled run, and the send path fails on every message.

</td><td>

1.  Use an instance with a valid KAA profile, MIF v2 app/capability installed, and a hermes\_cluster\_config row for the MIF-Hermes service. isMIFV2EligibleToRun\(\) should return true.
2.  Set the sys\_property hermes.kafka.disabled = true.
3.  Let the MIF 'Consumer' job run \(or run it on demand\).
4.  Check the node log.
    1.  The SEVERE HermesIllegalStateException appears on every run.
    2.  The background script new SNC.​MIFUtils\(\)​ .​is​MIFV2​Eligible​To​Run\(\)​ \(or the scriptable equivalent\) returns true.
5.  Send any MIF message.

 Observe that it fails in the producer instead of returning a 'Not eligible' receipt.

</td></tr><tr><td>

Multi-Instance Framework - Core

 PRB2100753

</td><td>

MIFVTableChangeProcessor changes for excessive Multi-Instance Framework \(MIF\) vTable change broadcasts

</td><td>

For script include sn\_​mif.​MIFVTable​Change​Processor,​ delete change-status rows when no instance is trusted for the table, without broadcasting. getFailedInstances\(receipts, recipients\) replaces isBroadcastSuccessful\(\). Also, a table with a failed recipient stays pending with no time limit.

</td><td>

1.  On a MIF-eligible instance, have a tracked vTable with an sn\_mif\_vtable\_operation but no instance trusted for it.
2.  Write to the tracked vTable or its source table.

MIFVTableListener inserts a row into sn\_mif\_vtable\_change\_status.

3.  Let the MIF VTable Change Job run \(every 30s\), or call sn\_​mif.​ MIFVTable​Change​Processor .​process\(\)​ from a background script.

 Expected behavior: The rows are deleted. There's nobody to notify.

 Actual behavior: BroadcastAsync returns an empty receipt list, isBroadcastSuccessful\(\[\]\) is false, so the rows are kept and the table is re-broadcast every 30 seconds indefinitely, with change-status rows accumulating for as long as the table keeps being written to.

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

Some trusting\_me rows are missing.

4.  Re-run the create only.

Rows remain missing.

5.  Delete the instance's trusting\_me rows and re-create.

Rows are restored.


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

Hermes​Producer​Client.​get​Hermes​Cluster​Info\(\)​ calls the peer instance's hermes\_cluster\_info Scripted REST API and reads only the response body, never the HTTP status code. Its only guard is a substring test for the literal text 'error'. An HTTP 401 with an empty body passes that guard, reaches the deserializer, and fails there. Because the resulting exception extends IOException, the authentication rejection is finally reported as an I/O error on the local instance, which is the incorrect subsystem and the incorrect instance. There's two gaps. The guard only recognises failures whose body happens to contain the word 'error', so an empty or blank body slips through to line 224. And if getBody\(\) returns null rather than empty, this line throws NullPointerException before any diagnostic is emitted at all - that NPE lands in the generic catch at line 172 rather than the IOException catch at line 169, so the response is never described in the log under any code path. MismatchedInputException extends IOException, so the rejection is categorised and logged as an I/O error. The status code, available at line 217 and sufficient on its own to identify the problem, was discarded four frames earlier and cannot be recovered here. For contrast, the inner response class in the same file already performs the defensive check the outer code omits: Cluster​Info​Response.​get​Cluster​Infos\(\)​ at lines 251-254 guards its result field against null and returns an empty set. Null and blank handling is present one layer in and missing at the layer that talks to the network.

</td><td>

1.  On an instance with MIF configured, make the peer instance reject the inbound mutual auth.
2.  Trigger any async MIF operation to that peer.

 See that the node log reports 'I/O error while ensuring topic location for instance &lt;name&gt;: No content to map due to end-of-input' instead of an authentication failure.

</td></tr><tr><td>

PAXE Record Experience

 PRB2094633

</td><td>

The Now Assist email drafting icon intermittently doesn't appear for Reply, Reply All, or Forward

</td><td>

 

</td><td>

1.  Log in to a Zurich instance.
2.  Navigate to CSM workspace.
3.  Access the case record with channel as email.
4.  Open the form for the case with channel as email.
5.  Try to reply, reply all, or forward.
6.  Select on the text area to view the **Sparkle** icon.

 Observe that the 'Email recommend context' menu \(the **Sparkle** icon\) is occasionally not visible.

</td></tr><tr><td>

PAXE Record Experience

 PRB2136091

 [KB3235328](https://hi.service-now.com/kb_view.do?sysparm_article=KB3235328)

</td><td>

Correcting 'replace\_on\_upgrade=false' for certain records that were updated from ServiceNow's end as part of other fixes

</td><td>

The fix script pushed had an issue: sys\_update\_xml doesn't have a short\_description field. However, the script checks short\_description instead of the payload field. There's a system property, glide.​invalid\_​query.​ returns\_​no\_​rows=​true,​ whose default value is false. If a user sets it to true, the invalid query prevents the script from executing. When the property is false, the invalid short\_description query is skipped, and the corresponding update XML record is deleted. Since the latest update to this record is a write audit, only write audit files are deleted. Ideally, there should not be any customizations on these records. The fix is to replace the short\_description column with payload in the fix script.

</td><td>

Refer to the listed KB article for details.

</td></tr><tr><td>

Platform Runtime

 PRB1952655

</td><td>

Prevent inserting empty macronames into the sys\_allowlist\_macro\_template table

</td><td>

Table 'sys\_allowlist\_macro\_template' has records inserted with macroname as empty. While loading the login page, this entry causes a nullpointer exception.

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


 Expected behavior: The Wizard should evaluate the Advanced Redirect script and navigate to the configured destination.

 Actual behavior: The redirect fails with a KittyScript syntax error and an associated ClassCastException in Expert​Panel​Redirect​URL.​generate​Redirect.​

</td></tr><tr><td>

Survey Management

 PRB2139157

</td><td>

In a 'Dissatisfactory' survey, an incident information message isn't displayed for users

</td><td>

 

</td><td>

 

</td></tr><tr><td>

Telemetry Glide Infrastructure

 PRB2136283

</td><td>

Users can't Mosaic topics on instances where Next Wave isn't enabled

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

1.  Create the com.​glide.​ui\_​actions\_​require\_​auth\_​when\_​no\_​roles system property and set it to 'false'.
2.  Open a new incognito window and navigate to the instance login page without logging in.
3.  Open the browser inspector console and send a POST request to the /api/now/sp/uiaction/&lt;sys\_id&gt; endpoint to run the UI action that creates a table from the v\_table\_creator table. Include only a table label and name in the request \(for example, 'KX Guest Tbl' and 'u\_kx\_guest\_1'\).

 Expected behavior: The response contains a business rule error because the request doesn't declare any fields for the table, which shows that the UI action started running.

 Actual behavior: The response doesn't contain the business rule error, which shows that the UI action didn't run.

</td></tr><tr><td>

Upgrade Center

 PRB2057189

</td><td>

Running the 'Migrate Zip Sys Attachments to AES' migration job gets a 'ClassUtil - class not found' error

</td><td>

An error displays: '\*\*\* ERROR \*\*\* ClassUtil - class not found: com.​glide.​app\_​ store.​io.​Sys​Attachment ​Zip​Migration​Glide​Job \*\*\* ERROR \*\*\* Cannot load job class: com.​glide.​app\_ ​store.​io.​Sys​Attachment​Zip​ Migration​Glide​Job,​ job cannot be run'.

</td><td>

1.  Run the 'Migrate Zip Sys Attachments to AES' migration job.
2.  After sys\_trigger was executed, check the localhost log for an error.

 Expected behavior: The localhost has 'Sys​Attachment​Zip​ Migration​Glide​Job Sys Attachment Zip migration is successful'.

 Actual behavior: An error occurs.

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

Virtual Agent

 PRB2057885

</td><td>

Feedback icons don't show in AI Agent chat messages

</td><td>

When the user hovers over the message bubble, the 'Thumbs Up' and **Thumbs Down** buttons aren't present.

</td><td>

1.  Configure an AI Agent which uses show\_output\_to\_user tool as the first tool.
2.  Run the agent in playground or Now Assist Portal.
3.  Hover over the message bubble.

 Observe that the **Thumbs Up** and **Thumbs Down** buttons aren't present.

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

Zero Copy Connectors \(Glide\)

 PRB2057259

</td><td>

The sys\_id field displays 'VARCHAR Data type is not supported' during Data Fabric table field mapping, blocking sys\_id import for records

</td><td>

While creating/editing a Data Fabric table and mapping fields from the ServiceNow Remote Instance connector on an instance, the sys\_id field displays the message 'VARCHAR Data type is not supported' and the mapping option is grayed out — preventing the sys\_id from being selected or imported.

</td><td>

1.  Log in to an instance.
2.  Navigate to the Workflow Data Fabric hub.
3.  Open the CCOE to instance connection in the established connection via the ServiceNow Remote Instance connector.
4.  Attempt to map the **sys\_id** field.

 Observe the 'VARCHAR Data type is not supported' message appears and the sys\_id mapping option is grayed out.

</td></tr></tbody>
</table>## Fixes included

Unless any exceptions are noted, you can safely upgrade to this release version from any of the versions listed below. These prior versions contain PRB fixes that are also included with this release. Be sure to upgrade to the latest listed patch that includes all of the PRB fixes you are interested in.

-   [Zurich Patch 13 W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241326)
-   [Zurich Patch 13 W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3239777)
-   [Zurich Patch 13 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238352)
-   [Zurich Patch 13 W48 Hotfix 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-13-w48-hf-1-PO.md)
-   [Zurich Patch 13 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237318)
-   [Zurich Patch 13 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235222)
-   [Zurich Patch 13 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233406)
-   [Zurich Patch 13 W45](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3230611)
-   [Zurich Patch 13 W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228389)
-   [Zurich Patch 13 W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225356)
-   [Zurich Patch 13](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-13.md)
-   [Zurich Patch 12m W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241325)
-   [Zurich Patch 12m W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3239776)
-   [Zurich Patch 12m W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238350)
-   [Zurich Patch 12m W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237312)
-   [Zurich Patch 12m W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235221)
-   [Zurich Patch 12m W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233405)
-   [Zurich Patch 12m W45](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3230608)
-   [Zurich Patch 12m W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228387)
-   [Zurich Patch 12m W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225351)
-   [Zurich Patch 12m W41](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3222558)
-   [Zurich Patch 12b W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241324)
-   [Zurich Patch 12b W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3239774)
-   [Zurich Patch 12b W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238349)
-   [Zurich Patch 12b W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237317)
-   [Zurich Patch 12b](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3231197)
-   [Zurich Patch 12a W51](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3241323)
-   [Zurich Patch 12a W50](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3239772)
-   [Zurich Patch 12a W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238347)
-   [Zurich Patch 12a W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237314)
-   [Zurich Patch 12a W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235220)
-   [Zurich Patch 12a W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233404)
-   [Zurich Patch 12a W45](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3230607)
-   [Zurich Patch 12a W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228388)
-   [Zurich Patch 12a](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3223337)
-   [Zurich Patch 12 W49](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3238344)
-   [Zurich Patch 12 W48](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3237308)
-   [Zurich Patch 12 W47](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3235217)
-   [Zurich Patch 12 W46](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3233402)
-   [Zurich Patch 12 W45](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3230606)
-   [Zurich Patch 12 W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3228357)
-   [Zurich Patch 12 W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225355)
-   [Zurich Patch 12 W36 Hotfix 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-12-W36-hf-1-PO.md)
-   [Zurich Patch 12](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-12.md)
-   [Zurich Patch 11 Hotfix 3 W45](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3229298)
-   [Zurich Patch 11](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-11.md)
-   [Zurich Patch 10 Hotfix 9](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-10-hf-9-PO.md)
-   [Zurich Patch 10 Hot Fix 4b W44](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3231175)
-   [Zurich Patch 10 Hotfix 4b W42](https://support.servicenow.com/kb?id=kb_article_view&sysparm_article=KB3225360)
-   [Zurich Patch 10](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-10.md)
-   [Zurich Patch 9](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-9.md)
-   [Zurich Patch 8](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-8.md)
-   [Zurich Patch 7](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-7.md)
-   [Zurich Patch 6](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-6.md)
-   [Zurich Patch 5](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-5.md)
-   [Zurich Patch 4](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-4.md)
-   [Zurich Patch 3](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-3.md)
-   [Zurich Patch 2](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-2.md)
-   [Zurich Patch 1](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-patch-1.md)
-   [Zurich security and notable fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-security-notables.md)
-   [All other Zurich fixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/zurich-all-other-fixes.md)

**Parent Topic:**[Patches and hotfixes](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/zurich/markdown/zurich/release-notes/available-versions.md)

