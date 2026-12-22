---
title: Tables installed with Twilio Direct driver
description: Review the tables that the Twilio Direct driver installs, such as the callback processor table that handles Twilio callback payloads.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/servicenow-platform/notify/tables-twilio.html
release: australia
product: Notify
classification: notify
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Components installed with Twilio Direct driver, Notify reference, Notify, Manage service capabilities, Extend ServiceNow AI Platform capabilities]
---

# Tables installed with Twilio Direct driver

Review the tables that the Twilio Direct driver installs, such as the callback processor table that handles Twilio callback payloads.

<table id="table_qcf_3bp_1kb"><thead><tr><th>

Table

</th><th>

Description

</th></tr></thead><tbody><tr><td>

\[sn\_twilio\_direct\_callback\_processor\]

</td><td>

Extends the application file. Contains scripts which process callback payloads from Twilio and generate appropriate response XML or TwiML document.**Note:** Use caution when editing, deleting or adding new Callback Processor scripts because they are one of the key core components of the driver.

</td></tr><tr><td>

\[sn\_twilio\_direct\_twilio\_config\]

</td><td>

Extends the application file. Contains configuration option values for the driver.

</td></tr><tr><td>

\[sn\_twilio\_direct\_basic\_auth\]

</td><td>

Extends the basic auth credentials. The Account SID and Auth token are stored in this table.

</td></tr><tr><td>

\[sn\_twilio\_direct\_callback\_test\]

</td><td>

Stores the history of callback test runs.

</td></tr></tbody>
</table>**Parent Topic:**[Components installed with Twilio Direct driver](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/servicenow-platform/notify/installed-with-twilio.md)

