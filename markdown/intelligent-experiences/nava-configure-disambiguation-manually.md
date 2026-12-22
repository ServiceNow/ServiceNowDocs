---
title: Configure disambiguation
description: Configure the disambiguation property or attribute that controls when the assistant asks clarifying questions before responding to a ServiceNow Otto for Virtual Agent or ServiceNow Otto panel user request.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/nava-configure-disambiguation-manually.html
release: brazil
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [clarifying question, clarify, clarification, disambiguation]
breadcrumb: [Configuring plugins and skills in AI Admin Hub, AI Admin Hub, Generative AI skills, Enable AI Experiences]
solution_area: Platform
solution_area_id: SOLU014
---

# Configure disambiguation

Configure the disambiguation property or attribute that controls when the assistant asks clarifying questions before responding to a ServiceNow Otto for Virtual Agent or ServiceNow Otto panel user request.

## Before you begin

Role required: admin

## About this task

Disambiguation is when ServiceNow Otto for Virtual Agent or ServiceNow Otto panel asks clarification questions so that the assistant can handle situations where the user's request is ambiguous. Rather than returning an overwhelming list of results, the assistant evaluates the request using a confidence scoring system and asks clarifying questions if needed.

## Procedure

1.  In the filter navigator field, enter `sys_properties.list`.

2.  In the selection fields, select **Name** from the drop-down list and enter `sn_aia.type_2_disamb` in the **Search** field.

3.  Configure the disambiguation property:

    Use this configuration if you have any of the following products:

    -   ServiceNow Otto for Virtual Agent standard chat
    -   ServiceNow Otto for Virtual Agent enhanced chat
    -   ServiceNow Otto panel standard chat
    -   ServiceNow Otto panel enhanced chat
<table id="table_pkn_sn1_53c"><thead><tr><th>

Property

</th><th>

Possible values

</th><th>

Default value

</th><th>

Definition

</th></tr></thead><tbody><tr><td>

sn\_aia.type\_2\_disamb

</td><td>

off/low/high

</td><td>

off

</td><td>

-   off - clarification is disabled. The assistant responds directly to all queries without asking follow-up questions.
-   low - clarification is triggered for highly ambiguous queries.
-   high - clarification is triggered more frequently, covering a broader range of ambiguous queries.


</td></tr></tbody>
</table>4.  To view the disambiguation data, in the filter navigator field, enter `sys_generative_ai_log`.

5.  If you have ServiceNow Otto for Virtual Agent premium chat or ServiceNow Otto panel premium chat, configure the disambiguation attribute per assistant.

    1.  In the filter navigator field, go to the Now Assist Deployment Config Attributes \[`sys_now_assist_deployment_config_attributes.list`\] table.

    2.  Select and hold \(or right-click\) the assistant that you want to edit disambiguation for and select **Show Matching**.

        This filters the deployment configuration to only that assistant.

    3.  Search for the `disambiguation_enabled` attribute, and then select that attribute.

    4.  Select **To edit this record click here** to edit the read-only fields.

    5.  Edit the **Value** field to either `false` to `true` depending on your disambiguation preference for the assistant.

        **Note:** Disambiguation is on by default for premium chat assistants. Even if you have premium chat turned on and then turn it off, but decide to turn premium chat back on, disambiguation defaults to on.


**Parent Topic:**[Configuring plugins and skills in AI Admin Hub](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/configuring-na-landing.md)

