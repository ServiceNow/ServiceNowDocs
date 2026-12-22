---
title: Accessibility skill in Build Agent and Autonomous Engineer
description: Build Agent and Autonomous Engineer support an accessibility skill that directs them to apply accessibility practices when they create or change user interface code. The accessibility skill is enabled by default.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/application-development/ba-accessibility-skill.html
release: brazil
topic_type: concept
last_updated: "2026-12-09"
reading_time_minutes: 1
keywords: [accessibility, skills, build agent, user interface, ServiceNow Otto, AI Agents, generative AI, agentic AI]
breadcrumb: [Explore, Build Agent, Build, AI Workflow Factory Prime, Agentic app development, Building applications]
solution_area: Platform
solution_area_id: SOLU014
---

# Accessibility skill in Build Agent and Autonomous Engineer

Build Agent and Autonomous Engineer support an accessibility skill that directs them to apply accessibility practices when they create or change user interface code. The accessibility skill is enabled by default.

The skill directs Build Agent and Autonomous Engineer to plan and build new projects with accessibility from the start.

Build Agent and Autonomous Engineer use the skill automatically, so you don't need to call it by name. They apply the skill in situations such as the following:

-   A request about accessibility or ARIA patterns
-   A request to create or fix a user interface
-   Interactive elements that lack keyboard support or screen reader semantics
-   Dynamic content changes that aren't announced to assistive technologies
-   An interface that needs focus management, live regions, or form validation feedback

When you ask Build Agent or Autonomous Engineer to build or change a user interface, the skill directs it to apply practices such as the following:

-   Support operation with a keyboard, including visible focus and a logical focus order.
-   Provide accessible names, roles, and states for screen readers.
-   Announce dynamic changes, such as saved records and errors, to assistive technologies.
-   Label form fields and associate validation messages with them.
-   Keep layouts usable on narrow screens without horizontal scrolling.
-   Support high-contrast display modes.

**Note:** The accessibility skill helps Build Agent and Autonomous Engineer apply accessibility practices, but it doesn't guarantee that the created user interface meets any accessibility standard. Test the generated user interface, including with a keyboard and a screen reader.

**Parent Topic:**[Exploring Build Agent](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/application-development/exploring-build-agent.md)

