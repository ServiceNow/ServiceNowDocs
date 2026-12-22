---
title: Knowledge Graph URL destinations
description: Record links in ServiceNow Otto for Virtual Agent responses open the record or list in a destination that depends on the record type and the link that you select.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/now-assist-in-virtual-agent/c\_knowledge\_graph\_url\_destination.html
release: australia
product: Now Assist in Virtual Agent
classification: now-assist-in-virtual-agent
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [Knowledge Graph, ServiceNow Otto for Virtual Agent, record links, View all, portal]
breadcrumb: [Premium chat, Using ServiceNow Otto for Virtual Agent, ServiceNow Otto for Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Knowledge Graph URL destinations

Record links in ServiceNow Otto for Virtual Agent responses open the record or list in a destination that depends on the record type and the link that you select.

## Expected URL Knowledge Graph destinations

Knowledge Graph responses in ServiceNow Otto for Virtual Agent can include links to records, such as incidents, people, and assets. When you select a link, the portal opens the record or the list of matching records.

Responses may contain two types of links: a link to an individual record, and a **View all** link that opens the full list of matching records.

The URL destination depends on the record type and on the link you select. The expected behavior for each situation is described in the following table.

<table id="table_jtg_2gv_mlc"><thead><tr><th>

Portal situation

</th><th>

Example

</th><th>

Selection

</th><th>

Expected behavior

</th></tr></thead><tbody><tr><td>

Incidents

</td><td>

`Show me incident 12345`

</td><td>

Individual incident number

</td><td>

A new browser tab opens and displays the incident in the portal.

</td></tr><tr><td>

Incidents

</td><td>

`Incidents assigned to me?`

</td><td>

**View assigned incidents**

</td><td>

A new browser tab opens that shows the matching incidents in the portal.

</td></tr><tr><td>

People

</td><td>

`Show me users whose first name is John`

</td><td>

Individual user or **View Profile**

</td><td>

The user opens in the chat window's interactive view.To open the profile page in the portal, select the Open a new window \[Omitted image "nass-open-new-tab-icon.png"\] icon.

</td></tr><tr><td>

People

</td><td>

`Show me users whose first name is John`

</td><td>

**View users named &lt;name&gt;**

</td><td>

A new browser tab opens and displays the matching users in the portal page.

</td></tr><tr><td>

People

</td><td>

`Who is Abel Tuter?`

</td><td>

**View org chart**

</td><td>

The organizational chart opens in the chat window's interactive view.

</td></tr><tr><td>

Assets

</td><td>

`Show me Abel Tuter's assets`

</td><td>

Individual asset

</td><td>

A new browser tab opens and displays the read-only asset form in the portal.

</td></tr><tr><td>

Assets

</td><td>

`Show me Abel Tuter's assets`

</td><td>

**View &lt;name&gt; assets**

</td><td>

A new browser tab opens with a list of the assets in the portal.

</td></tr></tbody>
</table>