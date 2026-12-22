---
title: Predictive Intelligence for User Reported Phishing
description: This feature assists security analysts in triaging and prioritizing user reported phishing emails.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/security-management/security-incident-response/cj-sir-ml-urp.html
release: brazil
product: Security Incident Response
classification: security-incident-response
topic_type: concept
last_updated: "2026-09-10"
reading_time_minutes: 1
keywords: [Predictive Intelligence phishing, triage phishing emails, prioritize reported phishing, phishing verdict machine learning]
breadcrumb: [Manage Predictive Intelligence for User Reported Phishing, Security Incident Response, Enterprise security case management applications, Security Operations]
solution_area: Security and Risk
solution_area_id: SOLU048
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Predictive Intelligence for User Reported Phishing

This feature assists security analysts in triaging and prioritizing user reported phishing emails.

The Predictive Intelligence framework provides solutions to train the system to predict, recommend, and organize data outcomes. For more details on predictive intelligence, see [Predictive Intelligence](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/intelligent-experiences/predictive-intelligence-landing.md). Using this framework, you can build models to automatically predict whether a user reported phishing email is suspicious or legitimate.

Using historical User Reported Phishing security incident data \(email headers, email body and triage results captured through the security incident close codes\), security analysts can train the system to classify the incoming user reported phishing submissions as ones that need to be further triaged \(likely suspicious\) and ones that are legitimate submissions.

By triaging incoming emails automatically, security analysts can easily prioritize the incident queue and focus on incidents that are likely to represent a risk to the organization first and foremost and spend less effort on emails that are very likely to be false positives. The prediction result also provides a confidence score on the classification to enable granular prioritization.

