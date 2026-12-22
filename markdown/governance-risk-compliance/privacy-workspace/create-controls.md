---
title: Create or manage a control on a processing activity
description: Add new controls or manage the controls that are automatically added to the processing activity from the assessment responses. Adding controls ensures that the appropriate regulations are applied to the processing activity.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/governance-risk-compliance/privacy-workspace/create-controls.html
release: brazil
product: Privacy Workspace
classification: privacy-workspace
topic_type: task
last_updated: "2026-09-10"
reading_time_minutes: 2
breadcrumb: [Use, Privacy Management, Governance, Risk, and Compliance]
solution_area: Security and Risk
solution_area_id: SOLU048
---

# Create or manage a control on a processing activity

Add new controls or manage the controls that are automatically added to the processing activity from the assessment responses. Adding controls ensures that the appropriate regulations are applied to the processing activity.

## Before you begin

Role required: sn\_privacy.analyst who owns the processing activity or sn\_privacy.manager

## About this task

You can add or manage controls to a processing activity in the following ways:

-   Selecting control objectives: You can add existing control objectives to a processing activity. When you add a control objective to a processing activity, the controls associated with that particular control objective are added to the processing activity.
-   Creating controls: You can create controls and add them to the processing activity.
-   Selecting from the recommended controls: This option enables you to choose from a list of recommended controls based on the information object that is mapped to a processing activity. If an information object is mapped to one or more control objectives, and the same information object is mapped to a processing activity, the system recommends the corresponding control objectives.
-   Managing the automatically added controls: You can manage the controls that are automatically created based on the assessment responses.
-   Applying controls from entities: You can apply privacy-related controls on the processing activity from the related entity.
-   Adding common controls: You can add common controls to a processing activity so that the privacy teams can be notified of control failures and avoid duplicate common control attestation process. For more information on common controls, refer to [Testing common control and implementing results](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/grc-compliance-management-workspace/common-controls-multiple-rel-entities.md).

**Note:**

## Procedure

1.  Navigate to **All** &gt; **Privacy Workspace** &gt; **Processing activities** &gt; **All processing activities**.

2.  Select and open the processing activity to which you want to add controls.

3.  Click the Controls related list.

4.  To add a control to the processing activity, do one of the following.

<table id="choicetable_ijw_qcj_qpb"><thead><tr><th align="left" id="d283515e127">

Option

</th><th align="left" id="d283515e130">

Description

</th></tr></thead><tbody><tr><td id="d283515e136">

**To create a control**

</td><td>

Click **New** and fill in the form.For details see, [Create a control](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/policy-and-compliance-management/c_GRCControls.md).

</td></tr><tr><td id="d283515e158">

**To add a control by using the existing control objectives**

</td><td>

1.  Click **Add controls by control objective**.
2.  Select the control objectives that you want to add.
3.  Click **Add**.


</td></tr><tr><td id="d283515e185">

**To select a control from the list of recommended controls**

</td><td>

1.  From the **Add controls by control objective** list, select **Recommend controls**.
2.  Click **Add**.
 **Note:** If a control has already been added to a processing activity, then it does not appear in the list of recommendations.

</td></tr></tbody>
</table>
## Result

The mitigating controls are added to the processing activity.

-   **[Delete a control from a processing activity](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/delete-controls.md)**  
Delete the controls that are no longer required in the processing activity.

**Parent Topic:**[Using Privacy Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/governance-risk-compliance/privacy-workspace/using-privacy-mgmt.md)

