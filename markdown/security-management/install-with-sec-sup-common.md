---
title: Components installed with Security Support Common
description: Several types of components are installed with Security Support Common. They provide common functionality for use across the various security applications, such as Security Incident Response.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/install-with-sec-sup-common.html
release: brazil
topic_type: reference
last_updated: "2026-11-16"
reading_time_minutes: 14
breadcrumb: [Security Operations common functionality, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Components installed with Security Support Common

Several types of components are installed with Security Support Common. They provide common functionality for use across the various security applications, such as Security Incident Response.

**Note:** The Application Files table lists the components that are installed with this application. For instructions on how to access this table, see [Find components installed with an application](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/platform-administration/find-components.md).

## View filtered lists for components installed with an application

Filter the Applications Files table so that only the roles, scheduled jobs, and tables that are installed with an application are displayed. The application you want to view these components for should be installed so that its files are loaded onto the instance and into the metadata table. Follow these steps to view filtered lists from the Applications Files table.

1.  In the filter navigator, enter **sys\_metadata.list** to navigate to the metadata table.
2.  Select the condition builder \(filter icon\), and select, **Application** &gt; **is** followed by the name of your application.
3.  In the condition builder, to add a second filter, click **AND**, then select, **Class** &gt; **is a** and choose one of the following classes from the list: **Role**, **Scheduled job**, or **Table**.
4.  Select **Run**.

The results for the class you selected are displayed in a filtered list.

## Roles installed with Security Support Common

<table id="table_roles_secops_cmn"><thead><tr><th>

Role title \[name\]

</th><th>

Description

</th><th>

Contains roles

</th></tr></thead><tbody><tr><td>

Security Operations Administrator\[sn\_sec\_cmn.admin\]

</td><td>

Full administrative control over all Security Support Common data, including configuration, integrations, classification rules, background jobs, and approval rules.

</td><td>

-   sn\_sec\_cmn.calc\_write
-   sn\_sec\_cmn.cap\_email\_write
-   sn\_sec\_cmn.config\_admin
-   sn\_sec\_cmn.int\_write
-   sn\_sec\_cmn.manage\_approval\_rules
-   sn\_sec\_cmn.manage\_background\_job
-   sn\_sec\_cmn.manage\_classification\_rules
-   sn\_sec\_cmn.write
-   sn\_sec\_core.read\_dictionary
-   sn\_sec\_int.admin

</td></tr><tr><td>

Security Operations Writer\[sn\_sec\_cmn.write\]

</td><td>

Write access to Security Support Common data.

</td><td>

sn\_sec\_cmn.read

</td></tr><tr><td>

Security Operations Reader\[sn\_sec\_cmn.read\]

</td><td>

Read-only access to Security Support Common data.

</td><td>

-   cmdb\_read
-   sn\_sec\_cmn.read\_background\_job
-   sn\_sec\_cmn.read\_classification\_rules

</td></tr><tr><td>

Configuration Administrator\[sn\_sec\_cmn.config\_admin\]

</td><td>

Administer security operations configuration settings, including email parsers, ingestion rules, and integration authentication.

</td><td>

N/A

</td></tr><tr><td>

API Writer\[sn\_sec\_cmn.api\_write\]

</td><td>

Create records within the Security Operations applications through the external-facing API.

</td><td>

sn\_sec\_cmn.api\_read

</td></tr><tr><td>

API Reader\[sn\_sec\_cmn.api\_read\]

</td><td>

Read records within the Security Operations applications through the external-facing API.

</td><td>

sn\_sec\_cmn.read

</td></tr><tr><td>

Integration Writer\[sn\_sec\_cmn.int\_write\]

</td><td>

Write access to security data integration records.

</td><td>

sn\_sec\_cmn.int\_read

</td></tr><tr><td>

Integration Reader\[sn\_sec\_cmn.int\_read\]

</td><td>

Read access to security data integration records.

</td><td>

N/A

</td></tr><tr><td>

Calculator Writer\[sn\_sec\_cmn.calc\_write\]

</td><td>

Write access to security calculator data, including risk score weights and calculator groups.

</td><td>

sn\_sec\_cmn.calc\_read

</td></tr><tr><td>

Calculator Reader\[sn\_sec\_cmn.calc\_read\]

</td><td>

Read access to security calculator data.

</td><td>

N/A

</td></tr><tr><td>

CI Manager\[sn\_sec\_cmn.ci\_manager\]

</td><td>

Manage re-classification of unmatched configuration items \(CIs\) discovered through security integrations.

</td><td>

sn\_sec\_cmn.reclassify\_unmatch\_ci

</td></tr><tr><td>

Reclassify Unmatched CI\[sn\_sec\_cmn.reclassify\_unmatch\_ci\]

</td><td>

Reclassify unmatched configuration items discovered through security integrations.

</td><td>

N/A

</td></tr><tr><td>

Email Capability Writer\[sn\_sec\_cmn.cap\_email\_write\]

</td><td>

Write access to email search and delete capabilities.

</td><td>

sn\_sec\_cmn.cap\_email\_read

</td></tr><tr><td>

Email Capability Reader\[sn\_sec\_cmn.cap\_email\_read\]

</td><td>

Read access to email search and delete capabilities.

</td><td>

N/A

</td></tr><tr><td>

Manage Classification Rules\[sn\_sec\_cmn.manage\_classification\_rules\]

</td><td>

Define, update, and manage security classification rules and groups.

</td><td>

sn\_sec\_cmn.read\_classification\_rules

</td></tr><tr><td>

Read Classification Rules\[sn\_sec\_cmn.read\_classification\_rules\]

</td><td>

View security classification rules.

</td><td>

N/A

</td></tr><tr><td>

Manage Background Jobs\[sn\_sec\_cmn.manage\_background\_job\]

</td><td>

Create, edit, cancel, and manage background jobs.

</td><td>

sn\_sec\_cmn.read\_background\_job

</td></tr><tr><td>

Read Background Jobs\[sn\_sec\_cmn.read\_background\_job\]

</td><td>

View background job records and their status.

</td><td>

N/A

</td></tr><tr><td>

Cancel Background Job\[sn\_sec\_cmn.cancel\_background\_job\]

</td><td>

Cancel running background jobs.

</td><td>

N/A

</td></tr><tr><td>

Manage Approval Rules\[sn\_sec\_cmn.manage\_approval\_rules\]

</td><td>

Manage the Approval Rules module, including creating and editing approval configurations and rules.

</td><td>

N/A

</td></tr><tr><td>

Read Approval Rules\[sn\_sec\_cmn.read\_approval\_rules\]

</td><td>

View approval rules.

</td><td>

N/A

</td></tr><tr><td>

TLP:WHITE\[sn\_sec\_cmn.tlp\_white\]

</td><td>

Traffic Light Protocol \(TLP\) classification. Users with this role can view records classified as TLP:WHITE \(unrestricted sharing\).

</td><td>

N/A

</td></tr><tr><td>

TLP:GREEN\[sn\_sec\_cmn.tlp\_green\]

</td><td>

Traffic Light Protocol \(TLP\) classification. Users with this role can view records classified as TLP:GREEN \(community sharing\).

</td><td>

N/A

</td></tr><tr><td>

TLP:AMBER\[sn\_sec\_cmn.tlp\_amber\]

</td><td>

Traffic Light Protocol \(TLP\) classification. Users with this role can view records classified as TLP:AMBER \(limited distribution\).

</td><td>

N/A

</td></tr><tr><td>

TLP:RED\[sn\_sec\_cmn.tlp\_red\]

</td><td>

Traffic Light Protocol \(TLP\) classification. Users with this role can view records classified as TLP:RED \(named recipients only\).

</td><td>

N/A

</td></tr><tr><td>

Workspace User\[sn\_sec\_cmn.ws\_user\]

</td><td>

Access to the Security Operations workspace.

</td><td>

N/A

</td></tr><tr><td>

Field Transform User\[field\_transform\_user\]

</td><td>

Legacy role for field transforms. No access control in Security Support Common references this role.

</td><td>

N/A

</td></tr><tr><td>

Security Operations Field Mapping User\[secops\_field\_mapping\_user\]

</td><td>

Legacy role for field mappings. No access control in Security Support Common references this role.

</td><td>

N/A

</td></tr></tbody>
</table>## Scheduled jobs installed with Security Support Common

|Scheduled job|Description|
|-------------|-----------|
|Process Capability Implementations|Runs capability implementation execution flows for active security integrations. Manages the life cycle of integration capability executions.|
|Process Scan Queue|Processes queued scan requests for security integrations. Scan queue entries are created when integrations submit scan jobs.|
|Scheduled Security Data Integration timeout checker|Checks for security data integration runs that have exceeded their maximum allocated processing time and marks them as timed out.|
|Scheduled Security Data Integration Data Source Processor|Processes integration data sources for security data integrations.|
|Security data trigger next integration|Triggers the next queued security data integration run.|
|Evaluate WatchDog conditions|Evaluates watchdog monitoring conditions and generates alerts when thresholds are exceeded.|
|Scheduled Background Job Manager|Manages and schedules background jobs. Distributes work across available background job processor pools.|
|Background Job Processor 1 through 10|Ten parallel background job processors that execute queued background jobs. The number of concurrent jobs is controlled by the `sn_sec_cmn.background_job_max_concurrency` property.|
|Scheduled Job Processor 1 through 10|Ten parallel processors that run queued jobs through the background job manager.|
|Clean emails and email events|Cleans email data and email events based on the retention policy defined by the `sn_sec_cmn.max_event_days` property \(default: 30 days\).|
|Handle non-running background jobs|Identifies background jobs that have timed out and handles them.|
|Close the parent background job|Closes parent background job records when all child jobs have completed.|
|State management of the background job run|Manages state transitions for background job runs, including completion, error, and cancellation states.|
|Re-apply CI Lookup Rules on the Changed Discovered items|Re-runs CI lookup rules when discovered items are modified, ensuring CMDB mappings remain current.|
|Refresh Cloud Asset Tags|Refreshes the tags on discovered cloud assets from the configuration item key-value records. This job is inactive by default.|
|Migrate the background jobs|Assigns a background job configuration to incomplete background jobs that were created before configurations were introduced, such as reconcile unmatched discovered items and reapply CI lookup rules.|
|Fix Discovered item state for Cloud|Sets matched discovered items in the Cloud Resource class to unmatched when they come from an integration that uses the identification and reconciliation engine \(IRE\).|
|Remapping to generic resource type|Remaps cloud discovered items to a generic cloud resource type. The job runs once and then deactivates itself.|

## Tables installed with Security Support Common

<table id="table_tables_secops_cmn"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td colspan="2">

**Email processing tables**

</td></tr><tr><td>

Ingestion Rule\[sn\_sec\_cmn\_email\_action\]

</td><td>

Defines email ingestion rules that control how incoming emails are processed and used to create security incidents.

</td></tr><tr><td>

Email Parser\[sn\_sec\_cmn\_email\_transform\]

</td><td>

Defines email parsing and transformation rules for extracting structured data from incoming email submissions.

</td></tr><tr><td>

Field Transform\[sn\_sec\_cmn\_email\_field\]

</td><td>

Defines field-level transform mappings for email parsing.

</td></tr><tr><td>

Security Email Events\[sn\_sec\_cmn\_email\_event\]

</td><td>

Stores tracked email events processed by ingestion rules.

</td></tr><tr><td>

Email Search\[sn\_sec\_cmn\_email\_search\]

</td><td>

Stores email server search definitions used for searching and deleting emails across configured email servers.

</td></tr><tr><td>

Email Search Criteria\[sn\_sec\_cmn\_email\_search\_criteria\]

</td><td>

Defines search criteria for email server searches.

</td></tr><tr><td>

Email Search Result\[sn\_sec\_cmn\_email\_search\_result\]

</td><td>

Stores results from email server searches.

</td></tr><tr><td>

Email Search Result Entry\[sn\_sec\_cmn\_email\_search\_result\_entry\]

</td><td>

Stores each email returned by an email server search, including the sender, recipients, receipt date, and whether the email was deleted.

</td></tr><tr><td colspan="2">

**Integration and capability tables**

</td></tr><tr><td>

Security Data Integration\[sn\_sec\_cmn\_integration\]

</td><td>

Defines security data integrations. Extends the scheduled script \(sysauto\_script\) table to support integration scheduling.

</td></tr><tr><td>

Integration Data Source\[sn\_sec\_cmn\_int\_data\_src\]

</td><td>

Defines data sources for security data integrations.

</td></tr><tr><td>

Integration Authentication Configuration\[sn\_sec\_cmn\_int\_auth\_config\]

</td><td>

Stores authentication settings for security integrations, including credentials and connection parameters.

</td></tr><tr><td>

Integration Run\[sn\_sec\_cmn\_integration\_run\]

</td><td>

Tracks individual integration execution runs, including status, start time, and error information.

</td></tr><tr><td>

Integration Process\[sn\_sec\_cmn\_integration\_process\]

</td><td>

Tracks integration data processing activities.

</td></tr><tr><td>

Capability\[sn\_sec\_cmn\_capability\]

</td><td>

Defines integration capabilities such as Isolate Host, Block Request, Email Search and Delete, Sightings Search, and Publish to Watchlist.

</td></tr><tr><td>

Capability Implementation\[sn\_sec\_cmn\_capability\_implementation\]

</td><td>

Defines implementations of capabilities by specific third party integrations.

</td></tr><tr><td>

Capability Execution\[sn\_sec\_cmn\_capability\_execution\]

</td><td>

Tracks capability execution requests and their results.

</td></tr><tr><td>

Capability Implementation Execution\[sn\_sec\_cmn\_capability\_implementation\_execution\]

</td><td>

Tracks individual capability implementation execution records, including status, error messages, and results.

</td></tr><tr><td>

Integration Capability\[sn\_sec\_cmn\_integration\_capability\]

</td><td>

Defines integration capabilities and the workflow that runs each capability.

</td></tr><tr><td>

Integration Capability Implementation\[sn\_sec\_cmn\_integration\_capability\_implementation\]

</td><td>

Defines how a specific integration implements a capability, including its order, concurrency limit, and workflow.

</td></tr><tr><td>

Integration Capability Execution\[sn\_sec\_cmn\_integration\_capability\_execution\]

</td><td>

Tracks the state and results of integration capability execution requests.

</td></tr><tr><td>

Capability Field Validation\[sn\_sec\_cmn\_capability\_field\_validation\]

</td><td>

Stores the scripts that validate input fields for a capability or capability implementation.

</td></tr><tr><td>

Capability Implementation Runtime Option\[sn\_sec\_cmn\_capability\_implementation\_runtime\_option\]

</td><td>

Defines the input options that users provide when they run a capability implementation.

</td></tr><tr><td>

Capability Implementations Additional Information\[sn\_sec\_cmn\_st\_capability\_implementations\_supported\]

</td><td>

Stores the observable types that each integration source supports for a capability.

</td></tr><tr><td>

Mapped Execution Records\[sn\_sec\_cmn\_m2m\_capability\_execution\_record\]

</td><td>

Links capability execution records to the records that they run against.

</td></tr><tr><td>

Simple REST Integration\[sn\_sec\_cmn\_rest\_integration\]

</td><td>

Defines integrations that call a REST message or endpoint. Extends the Security Data Integration table.

</td></tr><tr><td>

Integration Data Source Import Queue Entry\[sn\_sec\_cmn\_ds\_import\_q\_entry\]

</td><td>

Queues integration data source imports for processing and tracks their status and the last record processed.

</td></tr><tr><td>

Scheduled Import Pool\[sn\_sec\_cmn\_sched\_import\_pool\]

</td><td>

Lists the scheduled import sets that are available for processing integration data.

</td></tr><tr><td>

Rate Limit\[sn\_sec\_cmn\_rate\_limit\]

</td><td>

Defines rate limits that control how fast queued requests are processed.

</td></tr><tr><td>

Scanner Rate Limit\[sn\_sec\_cmn\_scanner\_rate\_limit\]

</td><td>

Applies a rate limit threshold to a scanner.

</td></tr><tr><td colspan="2">

**CI lookup and discovery tables**

</td></tr><tr><td>

Lookup Rule\[sn\_sec\_cmn\_ci\_lookup\_rule\]

</td><td>

Defines rules for looking up configuration items \(CIs\) in the CMDB based on security data.

</td></tr><tr><td>

CI Lookup Field\[sn\_sec\_cmn\_ci\_identifier\_rule\]

</td><td>

Defines fields used for CI identification during lookup rule evaluation.

</td></tr><tr><td>

CI Identifier Rules\[sn\_sec\_cmn\_ci\_identifier\_rules\]

</td><td>

Defines CI identifier rules for matching discovered items to CMDB records.

</td></tr><tr><td>

Discovered item\[sn\_sec\_cmn\_src\_ci\]

</td><td>

Stores discovered configuration items from security integration scans and data imports.

</td></tr><tr><td>

Unmatched CI\[sn\_sec\_cmn\_unmatched\_ci\]

</td><td>

Stores CIs that can't be matched to an existing CMDB record. Extends cmdb\_ci\_hardware.

</td></tr><tr><td>

CI Identification Table\[sn\_sec\_cmn\_ci\_id\_table\]

</td><td>

Defines the tables and fields that are used to locate a configuration item.

</td></tr><tr><td>

CI Identifier Query\[sn\_sec\_cmn\_ci\_identifier\_query\]

</td><td>

Stores the queries that look up configuration items in a table.

</td></tr><tr><td>

CI Lookup Type Script\[sn\_sec\_cmn\_ci\_lookup\_type\_script\]

</td><td>

Stores the scripts that lookup rules use for each lookup type.

</td></tr><tr><td colspan="2">

**Classification and security tag tables**

</td></tr><tr><td>

Security Classification Rule\[sn\_sec\_cmn\_classification\_rule\]

</td><td>

Defines security classification rules for categorizing security records.

</td></tr><tr><td>

Security Classification Group\[sn\_sec\_cmn\_classification\_group\]

</td><td>

Groups classification rules for organized rule evaluation.

</td></tr><tr><td>

Security Tag\[sn\_sec\_cmn\_security\_tag\]

</td><td>

Defines security tags that can be applied to records for classification and access control.

</td></tr><tr><td>

Security Tag Group\[sn\_sec\_cmn\_security\_tag\_group\]

</td><td>

Groups security tags for organized management.

</td></tr><tr><td>

Security Tag Rule\[sn\_sec\_cmn\_security\_tag\_rule\]

</td><td>

Defines rules for automatic application of security tags to records.

</td></tr><tr><td>

Applied Security Tag\[sn\_sec\_cmn\_applied\_security\_tag\]

</td><td>

Tracks security tags applied to individual records.

</td></tr><tr><td>

Security Tag Rule Audit\[sn\_sec\_cmn\_security\_tag\_rule\_audit\]

</td><td>

Stores an audit record of changes to security tag rules.

</td></tr><tr><td colspan="2">

**Background job and scanning tables**

</td></tr><tr><td>

Background Job\[sn\_sec\_cmn\_background\_job\]

</td><td>

Defines background job configurations for long-running security operations tasks.

</td></tr><tr><td>

Background job run\[sn\_sec\_cmn\_background\_job\_run\]

</td><td>

Tracks individual background job execution runs.

</td></tr><tr><td>

Background Job Configuration\[sn\_sec\_cmn\_background\_job\_configuration\]

</td><td>

Stores configuration settings for background jobs.

</td></tr><tr><td>

Scanner\[sn\_sec\_cmn\_scanner\]

</td><td>

Defines scanner configurations for security data scanning.

</td></tr><tr><td>

Scan\[sn\_sec\_cmn\_scan\]

</td><td>

Tracks scan execution records.

</td></tr><tr><td>

Scan Queue Entry\[sn\_sec\_cmn\_scan\_q\_entry\]

</td><td>

Queued scan requests waiting for processing.

</td></tr><tr><td>

Background Job Category\[sn\_sec\_cmn\_background\_job\_category\]

</td><td>

Defines categories of background jobs.

</td></tr><tr><td>

Background Job Processor Pool\[sn\_sec\_cmn\_background\_job\_processor\_pool\]

</td><td>

Assigns scheduled jobs to a pool of background job processors for each background job category.

</td></tr><tr><td colspan="2">

**Risk, enrichment, and MITRE tables**

</td></tr><tr><td>

Risk Score Weight\[sn\_sec\_cmn\_risk\_score\_weight\]

</td><td>

Defines weights used in risk score calculations for security records.

</td></tr><tr><td>

Risk Score Audit\[sn\_sec\_cmn\_risk\_score\_audit\]

</td><td>

Audit trail for risk score changes.

</td></tr><tr><td>

Enrichment Data\[sn\_sec\_cmn\_enrichment\]

</td><td>

Stores enrichment data collected from security integrations.

</td></tr><tr><td>

Sightings Search Configuration\[sn\_sec\_cmn\_sightings\_search\_config\]

</td><td>

Defines sightings search configurations for searching SIEMs and log stores for observable instances.

</td></tr><tr><td>

MITRE Tactic\[sn\_sec\_cmn\_mitre\_tactic\]

</td><td>

Stores MITRE ATT&amp;CK tactic definitions.

</td></tr><tr><td>

MITRE Technique\[sn\_sec\_cmn\_mitre\_technique\]

</td><td>

Stores MITRE ATT&amp;CK technique definitions.

</td></tr><tr><td>

Security Calculator\[sn\_sec\_cmn\_calculator\]

</td><td>

Defines calculator rules that set values on records based on conditions.

</td></tr><tr><td>

Security Calculator Group\[sn\_sec\_cmn\_calculator\_group\]

</td><td>

Groups calculators that apply to the same table and target field.

</td></tr><tr><td>

Enrichment Data Base\[sn\_sec\_cmn\_enrichment\_data\_base\]

</td><td>

Base table for enrichment data. Other enrichment tables, such as the Whois tables, extend it.

</td></tr><tr><td>

Configuration Item Enrichment\[sn\_sec\_cmn\_ci\_enrichment\_result\]

</td><td>

Stores enrichment results for configuration items. Extends the Enrichment Data Base table.

</td></tr><tr><td>

Compromised Data Type\[sn\_sec\_cmn\_breach\_type\]

</td><td>

Stores the types of data that are compromised in a data breach. Extends the Enrichment Data Base table.

</td></tr><tr><td>

Whois Entry\[sn\_sec\_cmn\_whois\_entry\]

</td><td>

Stores Whois registration details for a domain. Extends the Enrichment Data Base table.

</td></tr><tr><td>

Whois Contact\[sn\_sec\_cmn\_whois\_contact\]

</td><td>

Stores the contacts in a Whois entry. Extends the Enrichment Data Base table.

</td></tr><tr><td>

Whois Host IP\[sn\_sec\_cmn\_whois\_host\_ip\]

</td><td>

Stores the host IP addresses in a Whois entry. Extends the Enrichment Data Base table.

</td></tr><tr><td>

Whois Name Server\[sn\_sec\_cmn\_whois\_name\_server\]

</td><td>

Stores the name servers in a Whois entry. Extends the Enrichment Data Base table.

</td></tr><tr><td>

Sightings Search Parameters\[sn\_sec\_cmn\_sightings\_search\_config\_param\]

</td><td>

Defines the substitution variables and separators that a sightings search configuration uses for each observable type.

</td></tr><tr><td>

Owasp\[sn\_sec\_cmn\_owasp\]

</td><td>

Stores OWASP identifiers, names, and versions.

</td></tr><tr><td colspan="2">

**Filter, trigger, and orchestration tables**

</td></tr><tr><td>

Filter Condition\[sn\_sec\_cmn\_filter\_condition\]

</td><td>

Defines conditions that determine when a capability or capability implementation applies to a record.

</td></tr><tr><td>

Filter Group\[sn\_sec\_cmn\_filter\_group\]

</td><td>

Defines groups of records that are selected by a condition, network address, or subnet.

</td></tr><tr><td>

Manually Added CI\[sn\_sec\_cmn\_m2m\_filter\_group\_ci\]

</td><td>

Links configuration items that are added manually to a filter group.

</td></tr><tr><td>

Additional Filter Group Condition\[sn\_sec\_cmn\_m2m\_filter\_group\_condition\]

</td><td>

Links additional conditions and their operators to a filter group.

</td></tr><tr><td>

Manually Added Record\[sn\_sec\_cmn\_m2m\_filter\_group\_manual\]

</td><td>

Links records that are added manually to a filter group.

</td></tr><tr><td>

Manually Added Task\[sn\_sec\_cmn\_m2m\_filter\_group\_task\]

</td><td>

Links tasks that are added manually to a filter group.

</td></tr><tr><td>

Flow Designer Triggers\[sn\_sec\_cmn\_fd\_trigger\]

</td><td>

Defines the conditions on a table that start Flow Designer flows.

</td></tr><tr><td>

Flow Designer Triggers Flow\[sn\_sec\_cmn\_m2m\_flow\_fd\_trigger\]

</td><td>

Links Flow Designer triggers to the flows that they start.

</td></tr><tr><td>

Workflow Triggers\[sn\_sec\_cmn\_workflow\_trigger\]

</td><td>

Defines the conditions on a table that start workflows.

</td></tr><tr><td>

Workflow Triggers Workflow\[sn\_sec\_cmn\_m2m\_workflow\_workflow\_trigger\]

</td><td>

Links workflow triggers to the workflows that they start.

</td></tr><tr><td>

On Demand Orchestration\[sn\_sec\_cmn\_on\_demand\_orchestration\]

</td><td>

Defines workflows or scripts that users with specific roles can run on demand against records in a table.

</td></tr><tr><td>

Operating System Group\[sn\_sec\_cmn\_os\_group\]

</td><td>

Defines groups of records that share an operating system, selected by a condition or filter group.

</td></tr><tr><td>

Operating System Related Script\[sn\_sec\_cmn\_os\_script\]

</td><td>

Stores the processing scripts and execution templates that apply to an operating system group.

</td></tr><tr><td colspan="2">

**Field mapping and transform tables**

</td></tr><tr><td>

Field Mapping\[sn\_sec\_cmn\_field\_mapping\]

</td><td>

Defines mappings from fields in a source table to fields in a target table.

</td></tr><tr><td>

Field Mapping Field\[sn\_sec\_cmn\_field\_mapping\_field\]

</td><td>

Defines how individual source fields, static values, or lookups populate fields in a field mapping.

</td></tr><tr><td>

Field Value Transform\[sn\_sec\_cmn\_value\_transform\]

</td><td>

Defines transforms that replace field values.

</td></tr><tr><td>

Field Value Transform Entry\[sn\_sec\_cmn\_value\_trans\_entry\]

</td><td>

Defines the search and replace values for a field value transform.

</td></tr><tr><td>

Duplication Rule\[sn\_sec\_cmn\_duplication\_rule\]

</td><td>

Defines rules that identify duplicate records in a table by using identifying fields.

</td></tr><tr><td>

Duplication Action\[sn\_sec\_cmn\_duplication\_action\]

</td><td>

Defines the action that a duplication rule takes on a field when it finds a duplicate record.

</td></tr><tr><td>

Enrichment Data Mapping\[sn\_sec\_cmn\_enrichment\_data\_mapping\]

</td><td>

Defines how enrichment data in a given input format maps to a target table.

</td></tr><tr><td>

Enrichment Data Mapping Field\[sn\_sec\_cmn\_enrichment\_data\_mapping\_field\]

</td><td>

Defines how individual properties in enrichment data map to fields in the target table.

</td></tr><tr><td>

Host Import Map\[sn\_sec\_cmn\_src\_cmdb\_map\]

</td><td>

Maps source fields from imported host data to fields in a target table.

</td></tr><tr><td colspan="2">

**Cloud and asset tables**

</td></tr><tr><td>

Cloud Region\[sn\_sec\_cmn\_cloud\_region\]

</td><td>

Stores the regions of a cloud service provider.

</td></tr><tr><td>

Cloud Resource Type\[sn\_sec\_cmn\_cloud\_resource\_type\]

</td><td>

Stores the cloud resource types of a cloud service provider.

</td></tr><tr><td>

Cloud Resource Type Mapping\[sn\_sec\_cmn\_cloud\_resource\_type\_mapping\]

</td><td>

Maps resource identifiers from an integration source to cloud resource types.

</td></tr><tr><td>

Resource tag\[sn\_sec\_cmn\_host\_tag\]

</td><td>

Stores tags that are applied to hosts and cloud resources.

</td></tr><tr><td>

Asset category\[sn\_sec\_cmn\_asset\_category\]

</td><td>

Defines asset categories and the scripts that create configuration items for them.

</td></tr><tr><td>

Asset Attributes\[sn\_sec\_cmn\_asset\_attr\]

</td><td>

Stores security attributes of a configuration item, such as internet exposure, encryption, and access to sensitive data.

</td></tr><tr><td colspan="2">

**Other tables**

</td></tr><tr><td>

Security Operations Application\[sn\_sec\_cmn\_application\]

</td><td>

Registers security operations applications.

</td></tr><tr><td>

Approval Rule\[sn\_sec\_cmn\_approval\_rule\]

</td><td>

Defines approval workflow rules for security operations actions.

</td></tr><tr><td>

Approval Configuration\[sn\_sec\_cmn\_approval\_config\]

</td><td>

Stores approval configuration settings.

</td></tr><tr><td>

Data Breach Entry\[sn\_sec\_cmn\_breach\_entry\]

</td><td>

Stores data breach records for tracking security incidents involving data exposure.

</td></tr><tr><td>

WatchDog\[sn\_sec\_cmn\_watch\_dog\]

</td><td>

Defines watchdog monitoring conditions for alerting on security operations thresholds.

</td></tr><tr><td>

Domain Separated Property\[sn\_sec\_cmn\_property\]

</td><td>

Stores domain-separated property values for multi-domain instances.

</td></tr><tr><td>

Security Annotation\[sn\_sec\_cmn\_security\_annotation\]

</td><td>

Stores security annotations applied to CIs, users, and observables.

</td></tr><tr><td>

Cloud Account\[sn\_sec\_cmn\_cloud\_account\]

</td><td>

Stores cloud service provider account information.

</td></tr><tr><td>

Cloud Service Provider\[sn\_sec\_cmn\_cloud\_service\_provider\]

</td><td>

Defines cloud service providers for cloud security integrations.

</td></tr><tr><td>

Approver Level\[sn\_sec\_cmn\_approver\_level\]

</td><td>

Defines the approver levels in an approval rule or approval configuration, including the users, groups, or roles that approve.

</td></tr><tr><td>

Entitlement Cache\[sn\_sec\_cmn\_entitlement\_cache\]

</td><td>

Caches entitlement values for security operations applications.

</td></tr><tr><td>

Escalation\[sn\_sec\_cmn\_escalation\]

</td><td>

Stores the initial group and escalation group for an escalated record.

</td></tr><tr><td>

Exception Management Configuration\[sn\_sec\_cmn\_exception\_config\]

</td><td>

Stores the settings for requesting exceptions and marking false positives, including related questionnaires.

</td></tr><tr><td>

Questionnaire Configuration\[sn\_sec\_cmn\_questionnaire\_config\]

</td><td>

Defines questionnaires and the conditions and approval rules that apply to them.

</td></tr><tr><td>

Projects\[sn\_sec\_cmn\_projects\]

</td><td>

Stores projects from integrations, including their business unit and integration instance.

</td></tr><tr><td>

Watch Log\[sn\_sec\_cmn\_watch\_log\]

</td><td>

Stores log entries that WatchDog generates when a condition is met.

</td></tr><tr><td>

User Breach Entry\[sn\_sec\_cmn\_m2m\_user\_breach\_entry\]

</td><td>

Links users to data breach entries.

</td></tr><tr><td>

Security Operations Widgets\[sn\_sec\_cmn\_widgets\]

</td><td>

Defines the widgets that display security operations data.

</td></tr><tr><td>

User\[sys\_user\]

</td><td>

Existing table that Security Support Common extends with the Business criticality field.

</td></tr></tbody>
</table>**Parent Topic:**[Security Operations common functionality](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/security-management/sec-ops-common-functionality.md)

