---
title: DEX Desktop Assistant
description: DEX Desktop Assistant provides quick access to self-service and diagnostic tools, notifications about outages and announcements, and support resources.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/it-operations-management/digital-end-user-experience-dex/use-dex-desktop-exp.html
release: brazil
product: Digital End-User Experience \(DEX\)
classification: digital-end-user-experience-dex
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 2
keywords: [desktop assistant, dex desktop assistant, network test, device health check card, it notifications, outage notifications, home page sections, desktop assistant cards]
breadcrumb: [Solve issues, Digital End-User Experience, IT Operations Management]
solution_area: IT
solution_area_id: SOLU055
---

# DEX Desktop Assistant

DEX Desktop Assistant provides quick access to self-service and diagnostic tools, notifications about outages and announcements, and support resources.

The DEX Desktop Assistant provides a dedicated communication interface for employees, enabling access to self-service options, IT notifications, and support resources.

Desktop Assistant enables employees to perform network diagnostics, access IT catalogs, use the ServiceNow® Employee Center, and interact with virtual agents for assistance. IT teams can use the tool to issue outage notifications or critical announcements.

<table id="table_r2b_mxq_lwb"><thead><tr><th>

Components

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Header

</td><td>

The Desktop Assistant header includes the following:

-   Application name
-   Virtual agent or chat icon \[Omitted image "icon-virtual-agent.png"\] Alt text:: Selecting this icon opens a chat-based Virtual Agent interface that uses ServiceNow Otto to provide help, answers, and support.
-   Notification icon \[Omitted image "icon-notification-bell.png"\] Alt text:: This icon displays a red dot with a number to indicate the number of new notifications. Selecting the icon displays the list of notifications.
-   User profile icon \[Omitted image "icon-user-login.png"\] Alt text:: Selecting this icon enables you to log out of Desktop Assistant.

</td></tr><tr><td>

Sections

</td><td>

Sections help you search for items by arranging them sequentially and in logical groups. By default, ServiceNow provides the My resources and Quick links sections.

 Desktop Assistant administrators can configure additional sections for the home page. For more information, see [Add a section to the Desktop Assistant home page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/add-home-page-section.md).

</td></tr><tr><td>

Cards

</td><td>

Desktop Assistant provides the following cards with the base system:-   Device health check: Monitor and self-resolve common device health issues. For more information, see [Check device health using Desktop Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/check-your-device-s-health-using-desktop-assistant.md).
-   Network test: Run network diagnostic tests. For more information, see [Test network connectivity of your device](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/test-internet-connection.md).
-   Employee Center: Access the Employee Center portal. For more information, see [Open Employee Center from Desktop Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/open-employee-center.md).
-   Outages: View outages on Employee Center. For more information, see [View outages from Desktop Assistant](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/open-outages.md).

By default, the Device health check card and the Network test card are mapped to the My resources section. The Employee Center card and the Outages card are mapped to the Quick links section. Desktop Assistant administrators can map cards to any section or remove cards from any section on the home page. To map a card to a section, see [Map a card to a section](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/map-card-section.md). To remove a card, see [Delete a card from the Desktop Assistant home page](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/it-operations-management/digital-end-user-experience-dex/delete-card.md).

</td></tr></tbody>
</table>**Note:** If you experience issues with Desktop Assistant, troubleshoot them by accessing the logs at these locations:

-   macOS: `Users/[username]/Library/Application Support/desktop_assistant_app/logs`
-   Windows: `Users\[username]\AppData\Roaming\desktop_assistant_app\logs`

