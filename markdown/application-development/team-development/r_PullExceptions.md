---
title: Pull exceptions
description: A pull exception occurs when a version is excluded or skipped during a pull operation.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/team-development/r\_PullExceptions.html
release: brazil
product: Team Development
classification: team-development
topic_type: reference
last_updated: "2026-12-07"
reading_time_minutes: 1
breadcrumb: [Explore, Team Development, Application planning, Classic app development, Building applications]
---

# Pull exceptions

A pull exception occurs when a version is excluded or skipped during a pull operation.

|Issue|Description|
|-----|-----------|
|Matched an exclusion policy|An exclusion policy helps prevent pulling changes for records matching the policy conditions. The pull identifies the changes but does not include versions for these records.|
|Private properties|A private property is excluded from all Update Sets and pulls.|
|Collisions|A collision is detected when the pulled version and the current local version both include modifications to the same record. You must resolve all collisions before you can pull.|
|Previously resolved collisions|When you resolved a collision by accepting either the pulled version or local version of a record, the pull retains the decision and accepts the version that you indicated as a **previously resolved collision**.|
|Skipped|Pulls skip versions where there is a problem with the version record such as a corrupt or missing version.|

