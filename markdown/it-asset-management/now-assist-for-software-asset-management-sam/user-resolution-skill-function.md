---
title: SaaS user resolution skill
description: The SaaS user resolution skill uses ServiceNow Otto to match each subscription’s User Principal Name \(UPN\) to a user, then creates the matching rule for you. Linking subscriptions to users, departments, and costs supports license compliance, cost allocation, license reclamation, and clearer software spend reporting.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-asset-management/now-assist-for-software-asset-management-sam/user-resolution-skill-function.html
release: brazil
product: Now Assist for Software Asset Management \(SAM\)
classification: now-assist-for-software-asset-management-sam
topic_type: concept
last_updated: "2026-11-17"
reading_time_minutes: 4
breadcrumb: [Software Asset Management, IT Asset Management, Asset Management]
solution_area: IT
solution_area_id: SOLU055
---

# SaaS user resolution skill

The SaaS user resolution skill uses ServiceNow Otto to match each subscription’s User Principal Name \(UPN\) to a user, then creates the matching rule for you. Linking subscriptions to users, departments, and costs supports license compliance, cost allocation, license reclamation, and clearer software spend reporting.

## What is the user resolution skill

When Software Asset Management \(SAM\) pulls subscriptions from a SaaS application, each subscription comes with a User Principal Name \(UPN\), such as a login name or email address. SAM needs to match that UPN to a user in your ServiceNow user table. Until it does, the subscription shows as **Unresolved** and can’t be tied to a person, a department, or a cost.

The SaaS user resolution skill uses ServiceNow Otto to work out how to match the two, and then creates the matching rule for you. This saves an administrator from setting up the rule by hand.

## When does the user resolution skill run

The skill checks whether to run after every successful SaaS subscription pull. This applies to every integration profile and every pull. The skill runs only when all three of these conditions are true:

-   The skill is enabled. Both the ServiceNow Otto for SAM and ServiceNow Otto Admin plugins must be active. An administrator must have enabled the SaaS user resolution skill.
-   At least 10% of active subscriptions for that integration profile have no matched user.
-   No earlier run for the same application type is still in progress.

If any condition is not met, the skill does nothing, and the pull finishes as normal. After the first successful run, it runs again only if either of the conditions are met:

-   a new text or email field has been added to the user table since the last run.
-   the last run didn't create a rule and the number of users has grown by more than 10%.

Skipped or failed runs don't count. The skill starts again from scratch on the next pull.

## How a user resolution rule is created

\[Omitted image "user-resolution-skill-creation.png"\] Alt text: Flowchart showing how a user resolution rule is created

The skill works in the following seven stages:

1.  Check for change: If the skill has run before and nothing relevant has changed, it stops.
2.  Ask AI for suspects: AI reviews the text and email columns and picks those that could identify a person. Examples include user ID, employee number, or an alternate email address. Job title and department are left out, because many people share them.
3.  Remove weak suspects: The skill checks the real data and drops any column where two people share the same value. Such a column can't reliably identify one person.
4.  Collect samples: The skill takes up to 10,000 recent unmatched UPNs from your subscriptions. For some applications, it uses only part of the login: the part before the @, or the name in brackets for Jira and Confluence.
5.  Test the suspects: The skill tests the remaining columns against the samples in two rounds. The quick round uses 100 samples. The thorough round uses all of them. The column that matches the most samples wins.
6.  Create the rule: The skill creates a new user resolution rule that uses the winning column. It marks the rule as created by AI. If a suitable rule already exists, the skill adds the application type to that rule instead of creating a duplicate.
7.  Apply and explain: If the rule is active, the skill fills in matching users on the unmatched subscriptions immediately. A note on the rule explains how the column was chosen.

## State of the user resolution rule: active or inactive

The state of the rule depends on whether the matching column is indexed. An unindexed column can make subscription pulls very slow, so the rule is created inactive.

|Situation|Result|
|---------|------|
|The matching column is indexed|The rule is active and users are matched immediately.|
|The matching column is not indexed|The rule is created inactive. After an administrator indexes the column and activates the rule, it applies from the next pull onward.|

## Skill run outcomes and their meanings

Each run ends with one of four outcomes.

|Outcome|Meaning|
|-------|-------|
|Completed, rule created|A new rule was created, or an existing rule was extended.|
|Completed, no rule created|A matching rule already exists, or no column matched the users.|
|Skipped|Nothing has changed since the last run, no suitable columns were found, or there were no unmatched UPNs to test.|
|Failed|The AI call or the rule save did not work. The skill tries again on a later pull.|

You can view every run, with its status and any message, in the User Resolution Rule Log.

**Note:**

-   If the skill doesn’t run, first check whether it’s enabled in ServiceNow Otto Admin.
-   If a rule was created but inactive, index the column and then activate the rule.
-   Review or change any AI-created rule at any time. AI-created rules are marked with the source **AI**, so you can find them easily.

**Parent Topic:**[Software Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-asset-management/software-asset-management/c_SoftwareAssetMgmt.md)

