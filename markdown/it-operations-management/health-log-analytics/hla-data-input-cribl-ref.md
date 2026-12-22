---
title: Cribl data input configuration fields
description: Description of the fields on the Cribl data input configuration form.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/health-log-analytics/hla-data-input-cribl-ref.html
release: brazil
product: Health Log Analytics
classification: health-log-analytics
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Data input configuration fields, Health Log Analytics reference, Health Log Analytics, ITOM AIOps, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# Cribl data input configuration fields

Description of the fields on the Cribl data input configuration form.

<table id="table_uwp_g5n_sdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Data input name

</td><td>

Name of the new data input. This field is required.

</td></tr><tr><td>

Description

</td><td>

Optional description of the data input.

</td></tr><tr><td>

MID server

</td><td>

The MID Server to which the Cribl logs are streamed. This field is required.

</td></tr><tr><td>

Port

</td><td>

The port on the MID Server used for listening to logs. This field is required.**Important:** Enter a unique port that no other application on the MID Server uses. Ask your security team to allow traffic on this port between the MID Server and the log sources.

</td></tr></tbody>
</table><table id="table_wjp_m5n_sdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Cribl instance URL

</td><td>

The URL of the Cribl instance. HLA uses this URL to establish the connection with the Cribl instance.

</td></tr><tr><td>

Cribl API token

</td><td>

The Cribl API token HLA uses to authenticate with Cribl and make API calls.

</td></tr></tbody>
</table><table id="table_xxk_r5n_sdc"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Cribl route

</td><td>

The Cribl route that directs log data to a specific destination. This field is required.This field is auto-populated with a drop-down list of all available routes, each configured with a default destination. You must select the desired route from this list.

</td></tr><tr><td>

Cribl destination

</td><td>

The created Cribl destination. This field is read-only. The Cribl destination points to the MID Server host and port configured in the data input.

</td></tr></tbody>
</table>**Parent Topic:**[Data input configuration fields](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/health-log-analytics/hla-data-input-config-fields.md)

