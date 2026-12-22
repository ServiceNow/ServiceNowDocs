---
title: Troubleshooting Group Action Framework
description: Troubleshoot common errors associated with configuring GAF, such as a failed action strategy job trigger or a scheduled job that fails to execute.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/intelligent-experiences/troubleshooting-gaf.html
release: australia
topic_type: concept
last_updated: "2026-12-11"
reading_time_minutes: 4
keywords: [group action framework, gaf]
breadcrumb: [Reference, AI Agent Studio, Enable AI experiences]
---

# Troubleshooting Group Action Framework

Troubleshoot common errors associated with configuring GAF, such as a failed action strategy job trigger or a scheduled job that fails to execute.

## Identifying Group Action Framework script executions and logs

Review records on the Group Action Framework \(GAF\) scheduled script executions \[sn\_gaf\_sysauto\_script\] table to verify whether the script ran. The interval between script runs to refresh the clusters isn't configurable and may vary between different skills, AI agents, or agentic workflows. The default is 90 days for the ITSM GAF Grouping and CSM GAF Grouping jobs.

To find logs where GAF is used on your instance, go to the Generative AI Log \[sys\_generative\_ai\_log\] table and filter the **Metadata Table** field for `sn_gaf`. Actions performed by skills, AI agents, and agentic workflows that use GAF all generate logs.

## First steps

The following problems account for the most common issues encountered during GAF setup. If problems persist after you complete these checks, contact Now Support.

<table><thead><tr><th>

Problem

</th><th>

How to tell

</th></tr></thead><tbody><tr><td>

Offline flow not completed

</td><td>

Check the `sn_gaf_sysauto_script` table and find the GAF - Run Offline Flow record. The **GAF Job Trackers** status must read `offline_job_complete`.

</td></tr><tr><td>

Not enough records after the grouping filter is applied

</td><td>

Open the Grouping skill config, read the filter, and count what matches. Record count should be at least 2,000 records.

</td></tr><tr><td>

Model file too large for default embedding

</td><td>

Over 150MB fails; over 100MB risks node restarts. Possible resolutions include: -   Adjusting the embedding. See the [Avoiding file size failures by changing the embedding model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/troubleshooting-gaf.md) section for instructions on changing the embedding.
-   Enabling optimized prediction. This requires setting up AI Search. See [Set up AI Search for Group Action Framework](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/intelligent-experiences/setup-ai-search-gaf.md) for instructions.
-   Changing the maximum attachment size by updating the **com.glide.attachment.max\_size** system property.

</td></tr><tr><td>

AI Search source missing or unmapped

</td><td>

Look on the AI Search Search Profile \[ais\_search\_profile\] table for the search profile with label containing "GAF." Review the Search Source Mapping. Frequently empty on cloned instances.

</td></tr><tr><td>

Cloned instance drift

</td><td>

Compare the GAF job's `instance_id` against `stats.do`. Check whether the trained solution predates the current data.

</td></tr><tr><td>

Permissions \(for example, works for users with the admin role, but not for users with the itil role\)

</td><td>

If only admin works, it's an access issue that requires adjusting an access control list \(ACL\).

</td></tr></tbody>
</table>## Error messages and resolution steps

You can encounter certain error messages when configuring GAF if the skills or scheduled job aren't configured correctly. Common error messages, their causes, and potential solutions are described as follows.

-   **`Action strategy job trigger failed. The topic is not generated for any group.`**

    Resolution steps:

    -   Verify your large language model \(LLM\) provider \(OpenAI, Anthropic, and so on\) has valid credentials and available token quota. Check the LLM provider configuration in your instance.
    -   Verify that the GAF record group \[sn\_gaf\_record\_group\] table contains records. If empty, the grouping skill may have failed. Check the ML Solution \[ml\_solution\] table for error details.
    -   Verify that the Action Strategy Group table field in your Grouping Skill Config is empty. The GAF setup job populates the field automatically because the Group table refers to the table where the grouped records are, not the source table. If this field is populated before you run the script, the GAF job fails. Clear the field and retry.
    -   Verify you have at least 2,000 records in your source table. If fewer, add more data or adjust your filters.
-   **`Scheduled job did not execute` or job status shows as "Waiting"**

    Resolution steps:

    -   Navigate to **All** &gt; **System Definition** &gt; **Scheduled Jobs**, search for the prerequisite job \(for example, "HR service GAF grouping job"\), and verify that the **Active** field is set to true and the **Class** field is populated.
    -   Verify you have the sn\_aia.admin role to run background scripts.
    -   If the job is in "Waiting" status, the system may be busy. Wait a few minutes and check again.
-   **`Failed to initialize pipeline: Failed to load message_content dataset. No columns to parse from file.`**

    You might not have the right role to run the scripts required to populate the GAF tables. There must be an ml\_platform read ACL for GAF to be configured.

    Resolution: If the read ACL isn't present, create it and grant the appropriate role access, such as admin, ml\_admin, or sn\_aia.admin.


## Avoiding file size failures by changing the embedding model

When you set up GAF, it converts text into numerical representations called embeddings, so that it can compare records. By default, GAF uses a multilingual embedding model. In some environments, the files generated with the default model are large enough to cause failures.

To use an alternative model that generates smaller files, set the **sn\_gaf.embedding\_model** system property to `minilm`. Before you change the property, review the following considerations:

-   The alternative model doesn't support multiple languages. If you switch to it, GAF no longer supports multilingual content.
-   You must rerun the GAF scripts after changing the embedding.
-   If the property is empty or set to any value other than `minilm`, GAF uses the default multilingual model.

To return to the default model, set the property to `mpnet` and run GAF again.

