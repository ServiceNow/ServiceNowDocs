---
title: Create AI connection for Copilot
description: Create an AI connection for Copilot in Super Intelligence Control Tower using the  AI Service Graph Connector for Microsoft.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/intelligent-experiences/ai-control-tower/create-ai-connection-for-copilot.html
release: brazil
product: AI Control Tower
classification: ai-control-tower
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 1
breadcrumb: [Microsoft, Service Graph Connectors for AI Control Tower, Enterprise AI discovery: Unlock Visibility, Governance &amp; Value, Exploring \(legacy\), Super Intelligence Control Tower \(legacy\), Establishing AI governance, Enable AI Experiences]
---

# Create AI connection for Copilot

Create an AI connection for Copilot in Super Intelligence Control Tower using the  AI Service Graph Connector for Microsoft.

## Before you begin

Role required: sn\_ai\_disc.discovery\_admin and n\_cmdb\_int\_util.sgc\_admin

## Procedure

1.  Navigate to **Super Intelligence Control Tower** &gt; **Configurations** &gt; **AI connections**.

2.  Select **Add**.

3.  Select **AI connector for Microsoft** from all the available connectors.

4.  Click **Create connection**.

5.  Select the Microsoft Copilot check box.

6.  Review setup instructions page displays.

    **Note:** Verify to follow all the prerequisite steps.

7.  Expand Create Copilot connection section.

8.  Click **Continue**.

9.  Setup page appears

10. **Configure and test Copilot connection**

    1.  Enter the **Connection name**.

    2.  Enter the **Connection URL** \(https://&lt;provider-domain-name&gt;.com\).

    3.  Enter the **OAuth client ID**.

    4.  Enter the OAuth client secret.

    5.  Enter the OAuth token URL \(Tenant id\).

    6.  Click **Create and test connection**

    7.  Click **Continue**.

11. **Configure import schedule**

    1.  Ensure that both the parent-scheduled jobs, Discovery and Execution are active as they’re shipped out of the box inactive.

        Ensure to execute the Discovery-scheduled job first.

    2.  Set the run frequency.

    3.  To run frequency by demand, select Execute now to run.

        **Note:** This is an optional step as the schedule imports run according to the schedule.

    4.  Click **Continue**.

    5.  Click **View all connections** to view the newly created connection.


## Result

AI connection is created for Copilot.

