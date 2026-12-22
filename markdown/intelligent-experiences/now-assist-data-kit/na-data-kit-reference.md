---
title: AI Data Kit reference
description: Reference topics for AI Data Kit.Provides read-only access to AI Data Kit, plus the ability to enter and save ground truth values.Provides access to all AI Data Kit features, including everything that the analyst role allows.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/now-assist-data-kit/na-data-kit-reference.html
release: brazil
product: Now Assist Data Kit
classification: now-assist-data-kit
topic_type: reference
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [sn\_data\_kit.analyst, Now Assist Data Kit, sn\_data\_kit.admin, Now Assist Data Kit]
breadcrumb: [AI Data Kit, Managing data for AI, Enable AI Experiences]
---

# AI Data Kit reference

Reference topics for AI Data Kit.

## AI Data Kit analyst \(sn\_data\_kit.analyst\)

Provides read-only access to AI Data Kit, plus the ability to enter and save ground truth values.

### Contains Roles

List of roles contained within the role.

-   canvas\_user
-   snc\_required\_script\_writer\_permission

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

The sn\_data\_kit.admin role contains this role, so anyone with the admin role also has analyst access.

## AI Data Kit admin \(sn\_data\_kit.admin\)

Provides access to all AI Data Kit features, including everything that the analyst role allows.

### Contains Roles

List of roles contained within the role.

-   canvas\_user
-   fd\_read\_operations
-   global\_tags\_creator
-   sn\_data\_kit.analyst
-   sn\_diagram\_builder.db\_read
-   sn\_udc.basic\_read
-   sn\_workflow\_studio.workflow\_studio\_read
-   snc\_required\_script\_writer\_permission

### Groups

List of groups this role is assigned to by default.

None.

### Special considerations

-   This role doesn't include AI Skill Kit roles. To evaluate skills with data collections, assign the required AI Skill Kit roles separately.
-   This role doesn't grant read access to instance tables. To add records from a table as a dataset, you also need a role that can read that table.

