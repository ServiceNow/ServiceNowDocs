---
title: Train and test your NLU model in Assistant Designer Asset library
description: Use the NLU Intent tab to train and try a Natural Language Understanding \(NLU\) model that is mapped to a topic without leaving Assistant Designer Asset library.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/conversational-interfaces/virtual-agent/train-test-publish-nlu-model-vad.html
release: australia
product: Virtual Agent
classification: virtual-agent
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 1
breadcrumb: [Testing NLU/Keyword topics, Getting started with the Asset library in Assistant Designer, Build and deploy, Virtual Agent, Conversational Interfaces]
category: translation-type:source
---

# Train and test your NLU model in Assistant Designer Asset library

Use the **NLU Intent** tab to train and try a Natural Language Understanding \(NLU\) model that is mapped to a topic without leaving Assistant Designer Asset library.

## Before you begin

Role required: virtual\_agent\_admin or admin

## About this task

As you make changes to a topic's intent, train the model so that your updates are incorporated. Then try and test the model to review prediction results based on the latest changes. Continue to test and refine your model until you're satisfied with your changes.

## Procedure

1.  Navigate to **All** &gt; **Conversational Interfaces** &gt; **Assistant Designer**.

2.  Select the **Asset library** tab.

3.  Set the discovery type toggle switch to **NLU/Keyword**.

4.  Open a topic and view the **NLU Intent** tab.

5.  Select **Train model**.

    A message indicates that the model was successfully trained.

6.  Select **Try model**.

    In the Try model panel, manually enter an utterance to test. The prediction results display in the panel.

    \[Omitted image "nlu-publish-model.png"\] Alt text: The Try model panel showing results of testing an utterance manually.

    If prediction confidence score results meet or surpass the confidence threshold you established for the model, the results appear under Top prediction\(s\). In this example, the threshold value is 65%.

    The default value of the **com.glide.cs.intent\_confidence\_threshold** property is **0.7**.

    The default value of the **com.glide.cs.entity\_confidence\_threshold** property is **0.5**.

    **Note:** You can compare the draft NLU model to its most recent published version. For more information, see [Compare draft and published versions of your NLU model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/compare-draftmodel-to-last-published-version.md).

7.  When you're satisfied with the prediction results, publish the model from NLU Workbench or select **Publish** in the topic Header bar and select **NLU Model**.


## What to do next

You can publish the model at the same time as the Virtual Agent topic if the model meets publication criteria. Make sure your model has passed through all phases of development and is ready to publish. For more information, see [Model management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/model-management-phases.md).

For more information on providing feedback using thumbs icons in the results, see [Test panel feedback](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/intelligent-experiences/test-model-panel-feedback.md).

**Parent Topic:**[Testing NLU/Keyword topics](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/conversational-interfaces/virtual-agent/va-designer-testing.md)

