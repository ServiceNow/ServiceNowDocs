---
title: Change request and change task forms
description: The change request forms enable you to request a change.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/australia/telecom-network-inventory/telecommunications-network-inventory/change\_request\_forms.html
release: australia
product: Telecommunications Network Inventory
classification: telecommunications-network-inventory
topic_type: reference
last_updated: "2026-03-12"
reading_time_minutes: 18
breadcrumb: [Reference, Telecommunications Network Inventory]
---

# Change request and change task forms

The change request forms enable you to request a change.

<table id="table_lh3_c13_1yb"><thead><tr><th>

Change model

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Add cable

</td><td>

Change model to create a change task for adding a card. To learn more, see the add card form in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

</td></tr><tr><td>

Add Card

</td><td>

Change model to create a change request for adding an interface card. To learn more, see the add card form in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

</td></tr><tr><td>

Create inventory equipment

</td><td>

Change model to create a change request for creating inventory equipment. To learn more, see the create equipment form in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).**Note:** To see the compute and create logical connection form, see [Compute and Create Logical Connection form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/compute-and-create-logical-connection-form.md).

</td></tr><tr><td>

Create logical connection

</td><td>

Change model to create a change request for creating a logical connection. To learn more, see the [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).**Note:**

-   To update or revise a logical connection CI, see [Revise a configuration item using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/revise-a-configuration-item.md).
-   To modify logical connection endpoints, see [Modify logical connection endpoints model](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-a-change-request-by-using-modify-logical-connection-endpoints-model.md).

</td></tr><tr><td>

Create physical connection

</td><td>

Change model to create a change request for creating a physical connection. To learn more, see [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).**Note:**

-   To update or revise a physical connection CI, see [Revise a configuration item using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/revise-a-configuration-item.md).
-   To modify physical connection endpoints, see [Modify physical connection endpoints](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create-a-change-request-by-using-modify-physical-connection.md).

</td></tr><tr><td>

Create Rack/Cabinet

</td><td>

Change model to create a change request for creating and visualizing a rack or cabinet. To learn more, see [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

**Note:**

1.  For creating a rack or cabinet, ensure that the following exist:

    -   A model in equipment holder model with **Model categories** as **Equipment Rack**.
    -   A relationship in network model relationships with the **Relationship type** as **Rack to Slot**.
    -   A template in the inventory template where the **inventory model** has a rack model.
A rack is created based on the selected rack model in the template, and the rack slots are created based on the rack template.

2.  To add equipment to a rack, see [Create a change request from Network Inventory Workspace](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/create_a_change_request_in_tni.md).

</td></tr><tr><td>

Add equipment to Rack/cabinet

</td><td>

Change model to add a new or existing equipment to a rack. To learn more, see [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

</td></tr><tr><td>

Add/Remove Multiple Equipment to Rack Slot Along with Shelf

</td><td>

Change model to add a shelf to a rack and place multiple equipment on it, or to place or remove equipment on a shelf that is already in the rack. A shelf is a horizontal platform or tray mounted inside a server or network rack to hold equipment. To learn more, see [Add or modify multiple equipment in a rack space](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/add-equipment-shelf-rack-slot.md).

</td></tr><tr><td>

Remove Equipment or Shelf from Rack/Cabinet

</td><td>

Change model to remove an equipment or a shelf from a rack or cabinet slot. To learn more, see [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).**Note:** Shelf cannot be removed if it is related to any equipment.

</td></tr><tr><td>

IP address allocation

</td><td>

Change model to create a change request for IP address allocation. To learn more, see the IP address allocation form in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

</td></tr><tr><td>

Phone number allocation

</td><td>

Change model to create a change request for a phone number allocation. To learn more, see the Manage phone number form in [Change request and change task forms](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/change_request_forms.md).

</td></tr></tbody>
</table>|Fields|Description|
|------|-----------|
|Model|Change model that is associated with the Telecommunications Network Inventory change request.|
|Customer Site|Network site.|
|ONT equipment template|Equipment template.|
|Splitter|Equipment.|
|Splitter port|Port interface.|
|Pon Network Path|Pon logical connection.|
|ISPN VLAN|ISPN VLAN logical connection.|
|ISP EVPN VPWS|ISP EVPN VPWS logical connection.|
|IP Version|IP version.|
|Number of IP Addresses|Total number of IP addresses.|
|Start IP Address|Starting IP address.|

<table id="table_kcb_vqp_wxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Change request number.

</td></tr><tr><td>

Requested by

</td><td>

User who has requested the change. This field is available in the Change Requests list view so that you can see who requested a particular change.

</td></tr><tr><td>

Category

</td><td>

Category of this change request. Select **Other** if your category isn’t in the list.

</td></tr><tr><td>

Service

</td><td>

Business service that you want to make available for this change request.

</td></tr><tr><td>

Service offering

</td><td>

Service option that consists of one or more service commitments that uniquely define the level of service. You can select the different levels of performance and features for a service through service offerings. You must select a service to filter the available service offerings.

</td></tr><tr><td>

Configuration item

</td><td>

Configuration item \(CI\) that the change applies to.

</td></tr><tr><td>

Priority

</td><td>

Priority of this change request.

</td></tr><tr><td>

Risk

</td><td>

Risk level for the change.Select one of the following options:

-   **High**
-   **Moderate**
-   **Low**

</td></tr><tr><td>

Impact

</td><td>

Measure of the effect of a change on the business processes.

</td></tr><tr><td>

Short description

</td><td>

Summary of the change.

</td></tr><tr><td>

Description

</td><td>

Description of the change in detail.

</td></tr><tr><td>

Model

</td><td>

Change model that is associated with the Telecommunications Network Inventory change request. After selecting the change model tile, the associated model appears in this field. You can also manually select one of the following options:

 -   **Add Interface Card**

Change model that is used to add an interface card in an equipment slot.

-   **Create Inventory Equipment**

Change model that is used to add equipment when using an inventory template in a site or equipment holder.

-   **Create Logical Connection**

Change model that is used to create a logical connection between two network interfaces.

-   **Create Physical Connection**

Change model that is used to create a physical connection between two network interfaces.

-   **Emergency**

Change model that is used for the Telecom Network Inventory emergency changes.

-   **GPON Broadband Service**

Change model that is used to fulfill a Gigabyte Passive Optical Network \(GPON\) broadband order request.

-   **Normal**

Change model that is used for the Telecommunications Network Inventory normal changes.


 **Note:** These change models are available in the **Changes** &gt; **All** &gt; **New** window.

</td></tr><tr><td>

State

</td><td>

Current state of this change request, New, or closed.

</td></tr><tr><td>

Assignment group

</td><td>

Group working on the change request.

</td></tr><tr><td>

Assigned to

</td><td>

User that the change is assigned to. If an assignment rule applies, the change is automatically assigned to the appropriate user or group.-   New
-   Design In Progress
-   Design Review
-   Design Complete

</td></tr></tbody>
</table>|Field|Description|
|-----|-----------|
|Planned start date|Projected start date for the implementation. The planned start date can be the current date or a future date. The default value for this field is the current date. To change the planned start date, select the calendar icon \[Omitted image "calendar-icon.png"\] Alt text: Calendar icon. and select a new date.|
|Planned end date|Projected end date for the implementation. The planned end date must be after the planned start date. The default value for this field is one day after the planned start date. To change the planned end date, select the calendar icon \[Omitted image "calendar-icon.png"\] Alt text: Calendar icon. and select a new date.|
|CAB required|Option that designates if this change request requires a Change Advisory Board \(CAB\) approval before implementation.|
|CAB date|CAB approval date for the implementation.|
|Actual start date|Actual start date for the implementation. The actual start date can be on or before the planned start date.|
|Actual end date|Actual end date for the implementation. The actual end date can be before the planned start date but not before the actual start date.|
|CAB delegate|User who attends the Change Advisory Board \(CAB\) meeting to describe the change.|
|CAB recommendation|Notes or recommendations that are related to the CAB meeting.|

|Field|Description|
|-----|-----------|
|Watch list|User who gets the notifications about the change request. Add the names of the users who receive notifications and can view the watch topic.|
|Additional comments \(Customer visible\)|Option that designates if the work notes need to be shared with the user who requested the change.|
|Work notes|Work notes for the change request.|
|Work notes list|Users who can get the notification about the work notes.|

<table id="table_bf4_xqp_wxb"><thead><tr><th>

Field

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Close code

</td><td>

Close code that best describes the reason you’re closing this change request. Select one of the following options:-   **Successful**
-   **Unsuccessful with issues**
-   **Unsuccessful**

</td></tr><tr><td>

Close notes

</td><td>

Any additional notes that describe the outcome of closing this change request.

</td></tr></tbody>
</table><table id="table_ubz_xqp_wxb"><thead><tr><th>

Fields

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Number

</td><td>

Change task identification number.

</td></tr><tr><td>

Change request

</td><td>

Change request number under which this change task was created.

</td></tr><tr><td>

Configuration item

</td><td>

Configuration item \(CI\) that the change is applied to.

</td></tr><tr><td>

Request type

</td><td>

Request type. Depending on your selection, the record producer form under the task attributes gets updated. This field represents the type of change request. Select any one of the following:-   **Revise CI**

This type of request definition enables you to select a CI that you want to revise and clones the selected CI details and related items. The **Configuration item** field is automatically updated with the cloned CI name having suffix as revised.

All the changes made to the CI are now applied to the cloned CI. Also, both original and duplicated CIs can be found under **Affected CIs** tab. To customize the cloning process, see [https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/clone-and-revise-a-ci.md](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/clone-and-revise-a-ci.md).

-   **Add cable**

This type of request definition enables you to create a cable record.

-   **Add Card**

This type of request definition enables you to select a site and equipment model when you add interface cards. To learn more about equipment instantiation, see [Design and assign]().

-   **Create equipment**

This type of request definition enables you to select a network site and an inventory template for equipment instantiation. If you want to place your equipment inside a rack, you can select an equipment holder.

-   **Create Physical Connection and Create Logical Connection**

These types of request definitions have similar sets of site and equipment selection fields for the physical or logical connections between your start \(A\) and end \(Z\) locations. You can only select those interfaces that are associated with the designated equipment model for the A-start and Z-end interfaces.

For the instantiation of physical or logical connections, you must select a physical connection model or a logical connection model, depending on the type of connection that you want to create between the two sites. For a logical connection, this internal code creates a CI record, and additional path elements.

-   **Logical connection - Path compute**

This type of request definition has a set of site and equipment fields for start and end locations.

For initiation of the path compute of the logical connection, you must select logical connection model. To learn more, see [Compute and Create Logical Connection form](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/compute-and-create-logical-connection-form.md).

-   **Modify members of a topology**

This type of request definition enables you to create a cable record. o learn more about modifying a network topology record, see [Add or remove a member to network topology record](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/modify-network-topology-record-design-assign.md).

-   **IP Address Allocation**

This type of request definition enables you to create an IP Address Block, create an IP Network Subnet, or convert the CIDR of an IP Network Subnet to Allocated IP addresses. To learn more, see IP address allocation form in [Change request and change task forms]().

-   **Phone Number Allocation**

This type of request definition enables you to instantiate a phone number allocation. You can allocate, de-allocate, and create numbers that are provided externally. To learn more, see the Manage phone number form in [Change request and change task forms]().


</td></tr><tr><td>

Short description

</td><td>

Short description for this order task.

</td></tr><tr><td>

Description

</td><td>

Description of this order task.

</td></tr><tr><td>

State

</td><td>

State of this change task. Select one of the following options:-   **Pending**

Task is waiting for an action from the user.

-   **Open**

No action is taken on this task yet.

-   **In Progress**

Task processing is in progress.

-   **Closed**

Change task is complete.

-   **Canceled**

Change task has been canceled.


</td></tr><tr><td>

Assignment group

</td><td>

Name of the group that is responsible for this task. Select the search icon \(\[Omitted image "search.png"\] Alt text: Search icon.\) to select a group from the list.

</td></tr><tr><td>

Assigned to

</td><td>

Depending on the selected group, the users who are assigned to the list are shown. Select the search icon \(\[Omitted image "search.png"\] Alt text: Search icon.\) to see the list of users.

</td></tr><tr><td>

Work notes

</td><td>

Free-form work order note text.

</td></tr><tr><td>

Update

</td><td>

Option to save changes that you made to the order task.

</td></tr><tr><td>

Close Task

</td><td>

Option to change the state of the order task to **Closed**.

</td></tr><tr><td>

Delete

</td><td>

Option to delete this order task.

</td></tr></tbody>
</table><table id="table_tsw_yl4_ktb"><thead><tr><th>

Fields

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Inventory template

</td><td>

Name of the inventory template for the equipment model. The instantiation process uses it to generate a network asset instance in the designated network site.**Note:**

-   Depending on the selected inventory template, a list of the optional templates appears at the bottom of the form.
-   When you select an optional template, the current template values are overwritten.
-   This field is applicable only for Create inventory equipment.

</td></tr><tr><td>

Equipment holder

</td><td>

Name of the telco equipment holder. Select a rack or a cabinet where the equipment can be installed.**Note:**

-   The **Telco equipment holder** field lists all racks and cabinets.
-   This field is applicable only for Create inventory equipment.

</td></tr><tr><td>

Network site

</td><td>

Name of the network site in which the process is instantiating the equipment.

</td></tr><tr><td>

Rack/Cabinet template

</td><td>

Template name of the rack template where you want to add all the slots to.

**Note:**

-   Based on the selected **Rack template**, **Stockroom location**, and **Asset** the slots, network sites, and related network sites are added.
-   This field is applicable only for Create rack.

</td></tr><tr><td>

Rack Slot Sequence

</td><td>

Direction in which the rack units of the new rack or cabinet are numbered in the rack view. Select **Bottom to top** or **Top to bottom**. If you leave the field empty, the rack or cabinet uses the RU numbering direction of its rack model. This field is applicable only for Create Rack/Cabinet.

</td></tr><tr><td>

Stockroom Location

</td><td>

Name of the stockroom location where the asset is located.

 To learn more, see [Telecommunications Network Inventory integration with Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/integration-with-hardware-asset-management.md).

</td></tr><tr><td>

Asset

</td><td>

Name of the asset that is associated with this record.

 To learn more, see [Telecommunications Network Inventory integration with Hardware Asset Management](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/integration-with-hardware-asset-management.md).

</td></tr></tbody>
</table>The **Operation Type** field offers the following options: **Create IP Address Block** \(the default\), **Create IP Network Subnet**, and **Convert IP Network Subnet CIDR to Allocated IP**. The fields on the form depend on the operation that you select. An asterisk \(\*\) marks a required field.

|Field|Description|
|-----|-----------|
|Operation Type|Option that creates a top-level IP Address Block. This option is selected by default.|
|Address Block Name\*|Name of the IP Address Block.|
|CIDR\*|CIDR of the block. IPv4 prefixes from /1 to /32 and IPv6 prefixes from /1 to /128 are supported.|
|Managed Network|Managed Network that the block belongs to. The system checks the uniqueness of the CIDR within this Managed Network.|
|Description|Description of the block.|
|Life Cycle Stage|Life cycle stage of the block. Default: **Operational**.|
|Life Cycle Stage Status|Status for the selected life cycle stage. Default: **In Use**.|

|Field|Description|
|-----|-----------|
|Operation Type|Option that creates an IP Network Subnet under a parent IP Address Block or IP Network Subnet.|
|Parent\*|Parent IP Address Block or IP Network Subnet. The parent must be active.|
|Subnet name\*|Name of the subnet.|
|CIDR\*|CIDR of the subnet. It must be within the range of the parent.|
|Managed Network|Managed Network of the subnet. If the parent has a Managed Network, the field is filled in from the parent and is read-only. Otherwise, you can select a Managed Network.|
|DNS Domain|Optional. DNS domain of the new IP Network Subnet. The system saves it in the **DNS Domain** field of the subnet record.|
|Description|Description of the subnet.|
|Life Cycle Stage|Life cycle stage of the subnet. Default: **Operational**.|
|Life Cycle Stage Status|Status for the selected life cycle stage. Default: **In Use**.|
|Create IP Address Record|When selected, the system also creates one IP Address record that uses the subnet CIDR and is related to the subnet by a Contains relationship.|

|Field|Description|
|-----|-----------|
|Operation Type|Option that creates an Allocated IP record for each address in the CIDR of an existing IP Network Subnet.|
|IP Network Subnet\*|Subnet to convert. The subnet must be active and must not already have Allocated IP addresses.|

<table id="table_rgv_w4f_4xb"><thead><tr><th>

Fields

</th><th>

Description

</th></tr></thead><tbody><tr><td>

Action

</td><td>

Action that you can select:-   **Allocate**: Allocates the numbers from a block
-   **De-allocate**: De-allocates the numbers. The status of the numbers is changed to Quarantine.

**Note:** When you select this action, you must select an allocation or the selected numbers that you want to deallocate. This action results in changing the status to Quarantine.

-   **Ported-in**: Includes the numbers that are moved from another operator. The numbers are stored in a telephone number allocation of telephone numbers only.

**Note:** Multiple allocations get created if the numbers aren’t in a series of numbers. Also, by default, the numbers are changed to the assigned or the ported-in status.

-   **Create**: Creates the phone number allocation for the numbers that are assigned to an external telephone block. You’re assigning the numbers to a network inventory-based phone number allocation.

</td></tr><tr><td>

Service

</td><td>

Service for these numbers. The selected service gets assigned to the numbers.**Note:** Ensure that you’ve created a service for this phone number. To learn more, see [Manage your network functions](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/services.md).

</td></tr><tr><td>

Quantity

</td><td>

Total number of required phone numbers.**Note:** This field disappears for a deallocated action.

</td></tr><tr><td>

Phone number allocation

</td><td>

Available number allocations that are based on the provided information that you enter. You can select a phone number allocation for your line number.

</td></tr><tr><td>

Line number

</td><td>

Enter your required line number in xxxx-xxxx or xxx-xxx or xxx, xxx-xxx format.**Note:** Multiple telephone number allocations are created if the line number isn’t in a series of numbers. Also, the status of these numbers gets updated to either assigned or ported-in and the availability is No.

</td></tr></tbody>
</table>**Parent Topic:**[Telecommunications Network Inventory reference](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/telecommunications-network-inventory-reference.md)

**Related topics**  


[Instantiating your network inventory by using design and assign](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/australia/markdown/australia/telecom-network-inventory/telecommunications-network-inventory/instantiate-asset-using-template-relationship-model.md)

