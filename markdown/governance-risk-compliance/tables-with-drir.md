---
title: Tables installed with Digital resilience incident reporting
description: The tables installed with Digital resilience incident reporting are listed in this section.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/tables-with-drir.html
release: brazil
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Digital resilience incident reporting reference, Reference, Operational Resilience, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Tables installed with Digital resilience incident reporting

The tables installed with Digital resilience incident reporting are listed in this section.

## Tables for Digital resilience incident reporting

<table id="table_z2r_zhl_ydc"><thead><tr><th>

Table name

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Action task \[sn\_grc\_case\_mgmt\_case\_task\]

</td><td>

Action tasks associated with the case.

</td></tr><tr><td>

Digital Resilience Incident \[sn\_grc\_inc\_rptg\_case\_task\]

</td><td>

Incident reporting case task.

 The 'Regulatory reporting status' field on this table holds the Reportable/Not reportable/Potentially reportable classification used to determine whether a report is generated.

 **Note:** The "Reporting status" field is now shown on the Details panel of the case form \(or in the Regulation Mappings related list\) and not in a separate "Reporting status" section in the Workspace view of the case.

</td></tr><tr><td>

Impacted area \[sn\_grc\_case\_mgmt\_impacted\_area\]

</td><td>

Impacted area for the case.

</td></tr><tr><td>

Related area \[sn\_grc\_case\_mgmt\_related\_area\]

</td><td>

Related area for the case.

</td></tr><tr><td>

Entities \[sn\_grc\_inc\_rptg\_entities\]

</td><td>

Entities used for Incident reporting.

</td></tr><tr><td>

Entities \[sn\_grc\_inc\_rptg\_sir\_entities\]

</td><td>

Entities used for Security incident reporting \(SIR\).

</td></tr><tr><td>

Due date configuration \[sn\_reg\_body\_mgmt\_agency\_profile \]

</td><td>

Due date configuration for regulatory agency profile.

</td></tr><tr><td>

Action Task Configuration \[sn\_reg\_body\_mgmt\_template\_configuration\]

</td><td>

Action task configuration for template configuration.

</td></tr><tr><td>

Legal entity \(DORA\) \[sn\_dora\_accel\_entity\]

</td><td>

DORA-accelerator legal-entity table. The DRI questionnaire's 'Name/LEI/Type of the entity submitting the report' reference questions read from this table. Maintained as part of Digital resilience third-party registers \(DRTPR\).

</td></tr><tr><td>

ICT third-party service provider \(DORA\) \[sn\_dora\_accel\_third\_party\]

</td><td>

Holds ICT third-party provider records. DRI third-party questions reference this table.

</td></tr></tbody>
</table>