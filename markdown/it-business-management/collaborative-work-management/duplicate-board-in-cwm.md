---
title: Duplicate a Board in CWM
description: Save time by duplicating an existing Board to copy all the task and collaborator details without having to copy the information manually in the Collaborative Work Management workspace.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-business-management/collaborative-work-management/duplicate-board-in-cwm.html
release: brazil
product: Collaborative Work Management
classification: collaborative-work-management
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Manage work using Boards, Use, Collaborative Work Management \(CWM\), Strategic Portfolio Management]
solution_area: IT
solution_area_id: SOLU055
---

# Duplicate a Board in CWM

Save time by duplicating an existing Board to copy all the task and collaborator details without having to copy the information manually in the Collaborative Work Management workspace.

## Before you begin

[Create a Board in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/create-boards-in-cwm.md).

Role required: sn\_cwm.cwm\_user

## Procedure

1.  Navigate to **Workspaces** &gt; **Collaborative Work Management**.

2.  Navigate to the Space that your Board is in.

3.  From the **More actions** menu of the Board, select **Duplicate**.

    \[Omitted image "cwm-duplicate-board.png"\] Alt text: Duplicate Board in CWM.

4.  Provide a name for the new Board in the **Board name** field.

    The default name given is in the format of **\(Copy\) &lt;Original Board name&gt;**.

5.  Select **Duplicate**.


## Result

-   The new Board is added to the same Space as the original Board.
-   If your original Board was in a folder, the new Board is added to the same folder.
-   If necessary, you can move it to a different Space or a different position in the same Space.
-   The states of all the copied tasks are reset to the default \(open\) state in the new Board.
-   All the assigned tasks are reset to unassigned.
-   The start date for the tasks shift to the current date.
-   Any custom columns in the original Board are copied to the new Board.

**Parent Topic:**[Managing work using Boards in CWM](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-business-management/collaborative-work-management/cwm-boards.md)

