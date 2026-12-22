---
title: View a list of questions and create a case
description: View questions that can potentially be converted to cases, the community portal provides a page with a list of questions created by contacts or consumers.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/customer-service-management/communities/case-mgmt-integration-view-list.html
release: brazil
product: Communities
classification: communities
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 4
breadcrumb: [Using communities, Communities, Customer Service Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# View a list of questions and create a case

View questions that can potentially be converted to cases, the community portal provides a page with a list of questions created by contacts or consumers.

## Before you begin

Role required: sn\_customerservice\_manager, sn\_customerservice\_agent, sn\_customerservice.consumer\_agent, sn\_communities.admin, or proxy\_case\_creator

**Important:**

Starting with the Brazil release, Communities is being prepared for future deprecation. It will be hidden and no longer installed on new instances but will continue to be supported. For details, see the [Deprecation Process \[KB0867184\]](https://support.servicenow.com/kb_view.do?sysparm_article=KB0867184) article in the Now Support Knowledge Base.

## About this task

This page displays questions from the forums to which the user has access.

## Procedure

1.  From the community portal, select **Community** &gt; **Questions to Case** to open the list of questions.

    This list includes questions that have been posted by a contact or a consumer and for which a case has not yet been created.

2.  Use the filters on this page to filter the question list:

    -   View questions for all forums or for the selected forum
    -   View questions posted within the selected time frame: 7, 15, or 30 days
    -   Sort by the most recent questions or older questions
    -   Sort by the question status: all, solved, unsolved, or unreplied
3.  To create a case from one of the questions in the list, select a question to open the question page.

4.  Select the overflow icon \(**...**\) and then select **Create Case** to open a Create Case form.

    The **Create Case** action is available if a case has not yet been created from a question. Once a case has been created, this action is no longer available.

    **Note:** The **Create Case** option is available for the question posted by an external user.

    Information from the question is mapped to the fields on the case.

5.  Enter any additional information in the fields on the Create Case form.

    For example, add **Description** for the case.

6.  If necessary, attach a file to the case.

7.  Select **Submit**.

    You are returned to the question content page. The case number appears in the question header after the case is created. The question author, the customer service agent or consumer service agent, or any user with the proxy\_case\_creator role can see the case number.

    The contact or consumer who posted the question can also view the case by navigating to **My Cases** on the Customer Service Portal or Consumer Service Portal.


**Parent Topic:**[Using communities](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/customer-service-management/communities/using-communities.md)

**Related topics**  


[Community homepage features for logged in users]()

[Navigating the activity feed]()

[Navigating the forum homepage]()

[Community homepage features for non-logged in users]()

[Self-register to a community]()

[Search the community]()

[Use a community profile]()

[Community subscriptions]()

[Request membership to a forum]()

[Accept an invitation to join a forum]()

[Post and respond to content in the community]()

[Report inappropriate community content]()

[Add featured content in a community]()

[Email a community user]()

[Gamification]()

