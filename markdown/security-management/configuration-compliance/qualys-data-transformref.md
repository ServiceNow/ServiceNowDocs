---
title: Data transformation for the Qualys Policy Compliance integration
description: Learn how the results that Qualys returns for Policy Compliance controls are loaded into an import table and written to test results in your instance.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/configuration-compliance/qualys-data-transformref.html
release: brazil
product: Configuration Compliance
classification: configuration-compliance
topic_type: reference
last_updated: "2026-11-18"
reading_time_minutes: 5
breadcrumb: [Qualys, Integrate, Configuration Compliance, Unified Security Exposure Management, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Data transformation for the Qualys Policy Compliance integration

Learn how the results that Qualys returns for Policy Compliance controls are loaded into an import table and written to test results in your instance.

## Qualys Policy Compliance results import

Imported results are first loaded into the Qualys PCRS Results Import \[sn\_vul\_qualys\_pcrs\_results\_import\] table. A script then writes each result to the Test Results \[sn\_vulc\_result\] table.

The following integrations write test results: **Qualys PC Results**, **Qualys Comprehensive PC Results**, **Qualys PCRS Test Results Integration**, and **Qualys comprehensive PCRS Test Results Integration**. The PCRS integrations use the import table described here. The **PC Results** integrations load results into the Qualys PC Result Import \[sn\_vul\_qualys\_pc\_result\_import\] table and set the same First seen, Last seen, and Last pass dates.

The following table lists how the fields in the import table map to test result fields.

|Source field|Table|Target field|Description|
|------------|-----|------------|-----------|
|id|sn\_vulc\_result|source\_id|Unique identifier of the result in Qualys.|
|hostId|sn\_vulc\_result|cmdb\_ci, src\_ci|Identifier of the host in Qualys. The integration uses it to find the matching configuration item and discovered item. If no configuration item matches, the result is ignored.|
|controlId|sn\_vulc\_test|source\_id|Identifier of the control that was evaluated. The test result is linked to the matching control, which is created if it doesn’t exist.|
|policyId|sn\_vulc\_policy|source\_id|Identifier of the policy that contains the control. If the policy isn’t found, the result is ignored.|
|technologyId|sn\_vulc\_result|technology|Technology that the control was evaluated against.|
|instance|sn\_vulc\_result|instance|Instance of the technology on the host, for example a database instance.|
|status|sn\_vulc\_result|result|Result of the control evaluation, converted to the corresponding test result value.|
|remediation|sn\_vulc\_result|remediation|Steps to fix a failed control.|
|evidence\_expectedValues|sn\_vulc\_result|expected\_values|The value that the policy expects for the setting.|
|evidence\_actualValues, evidence\_currentValues, causeOfFailure|sn\_vulc\_result|actual\_values|The values found on the host, followed by the cause of failure.|
|firstFailDate|sn\_vulc\_result|first\_seen, first\_found\_dt\_tm|Date and time the control first failed on the host. The value is set only when the status is Failed or Error. If the control has never failed, the field is empty.|
|lastEvaluatedDate|sn\_vulc\_result|last\_seen, last\_found\_dt\_tm|Date and time Qualys last evaluated the control on the host, whether it passed or failed.|
|lastPassDate|sn\_vulc\_result|last\_pass|Date and time the control last passed on the host. The field is empty until the control passes for the first time.|

## Qualys Policy Compliance policies import

The **Qualys PC Policies** integration loads the policy list into the Qualys PC Policy List Import \[sn\_vul\_qualys\_pc\_policy\_list\_import\] table. A script writes each policy and its controls to the Policies \[sn\_vulc\_policy\] and Tests \[sn\_vulc\_test\] tables. Policies that Qualys doesn’t return in the list are marked inactive.

|Source field|Table|Target field|Description|
|------------|-----|------------|-----------|
|ID|sn\_vulc\_policy|source\_id|Unique identifier of the policy in Qualys.|
|TITLE|sn\_vulc\_policy|short\_description|Title of the policy.|
|CREATED &gt; DATETIME|sn\_vulc\_policy|source\_created|Date and time the policy was created in Qualys.|
|CREATED &gt; BY|sn\_vulc\_policy|source\_created\_by|User who created the policy in Qualys.|
|LAST\_MODIFIED &gt; DATETIME|sn\_vulc\_policy|source\_updated|Date and time the policy was last modified in Qualys.|
|LAST\_MODIFIED &gt; BY|sn\_vulc\_policy|source\_updated\_by|User who last modified the policy in Qualys.|
|STATUS|sn\_vulc\_policy|active|Set to true when the status in Qualys is active.|
|IS\_LOCKED|sn\_vulc\_policy|locked|Set to true when the policy is locked in Qualys.|
|Control ID|sn\_vulc\_test|source\_id|Unique identifier of a control in the policy.|
|Control STATEMENT|sn\_vulc\_test|short\_description|Statement that describes the control.|
|Control CRITICALITY|sn\_vulc\_test|source\_criticality|Criticality of the control in Qualys.|
|Control STATUS|sn\_vulc\_test|active|Set to true when the control status in Qualys is active.|

## Qualys Policy Compliance policy detail import

The **Qualys PC Policies Detail** integration loads policy details into the Qualys PC Policy Import \[sn\_vul\_qualys\_pc\_policy\_import\] table. A script updates the policy and its controls.

|Source field|Table|Target field|Description|
|------------|-----|------------|-----------|
|TITLE|sn\_vulc\_policy|short\_description|Title of the policy.|
|COVER\_PAGE|sn\_vulc\_policy|description|Cover page text of the policy.|
|TECHNOLOGIES|sn\_vulc\_policy|technologies|Technologies that the policy covers. A technology record is created for each technology if it doesn’t exist.|
|Control CRITICALITY|sn\_vulc\_test|source\_criticality|Criticality of the control in Qualys.|
|Control IS\_CONTROL\_DISABLE|sn\_vulc\_test|active|Set to true when the value in Qualys is 0, which means the control isn’t disabled in the policy.|
|Control TECHNOLOGIES|sn\_vulc\_test|technologies, description|Technologies that the control applies to. The description is built from the technology names and their descriptions.|

## Qualys Policy Compliance controls import

The **Qualys PC Controls** integration loads controls into the Qualys PC Control Import \[sn\_vul\_qualys\_pc\_control\_import\] table. A script writes each control, its technologies, and its authoritative sources and citations.

|Source field|Table|Target field|Description|
|------------|-----|------------|-----------|
|ID|sn\_vulc\_test|source\_id|Unique identifier of the control in Qualys.|
|CATEGORY|sn\_vulc\_test|source\_category|Category of the control.|
|SUB\_CATEGORY|sn\_vulc\_test|source\_sub\_category|Subcategory of the control.|
|STATEMENT|sn\_vulc\_test|short\_description|Statement that describes the control.|
|IS\_ACTIVE|sn\_vulc\_test|active|Set to true when the value in Qualys is 1.|
|CRITICALITY|sn\_vulc\_test|source\_criticality|Criticality of the control in Qualys.|
|CREATED\_DATE|sn\_vulc\_test|source\_created|Date and time the control was created in Qualys.|
|UPDATE\_DATE|sn\_vulc\_test|source\_updated|Date and time the control was last updated in Qualys.|
|TECHNOLOGY &gt; ID, NAME|sn\_vulc\_technology|source\_id, name|Technology that the control applies to.|
|TECHNOLOGY &gt; RATIONALE|sn\_vulc\_test\_technology|description|Rationale for the control on that technology.|
|FRAMEWORK &gt; ID, NAME|sn\_vulc\_auth\_src|source\_id, short\_description|Compliance framework that the control belongs to.|
|REFERENCE &gt; SECTION|sn\_vulc\_citation|section|Section of the framework that the control cites.|
|REFERENCE &gt; COMMENTS|sn\_vulc\_citation|section\_name|Comments for the cited section.|

## Qualys Policy Compliance policy host import

The **Qualys PCRS Policy Host Integration** and **Qualys comprehensive PCRS Policy Host Integration** integrations load the hosts that each policy applies to into the Qualys PCRS Policy Host Import \[sn\_vul\_qualys\_pcrs\_policy\_host\_import\] table. A script writes one record for each host to the Qualys Policy Host ID \[sn\_vul\_qualys\_policy\_host\_id\] table and marks it for refresh. The test results integrations use these records to decide which results to retrieve.

|Source field|Table|Target field|Description|
|------------|-----|------------|-----------|
|policyId|sn\_vul\_qualys\_policy\_host\_id|policy\_id|Identifier of the policy in Qualys.|
|subscriptionId|sn\_vul\_qualys\_policy\_host\_id|subscription\_id|Identifier of the Qualys subscription.|
|hostIds|sn\_vul\_qualys\_policy\_host\_id|host\_id|Identifier of each host that the policy applies to. One record is created for each host.|

