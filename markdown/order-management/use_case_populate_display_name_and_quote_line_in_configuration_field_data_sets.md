---
title: Populate display names and quote lines in Configuration Field Data Set objects
description: Set up custom objects and Apex triggers in Salesforce to populate the display names of ServiceNow CPQ fields and the quote lines in Configuration Field Data Set objects.
locale: en-US
canonical_url: https://www.servicenow.com/docs/r/order-management/use\_case\_populate\_display\_name\_and\_quote\_line\_in\_configuration\_field\_data\_sets.html
release: brazil
topic_type: task
last_updated: "2026-03-12"
reading_time_minutes: 7
breadcrumb: [Use cases, Using ServiceNow CPQ, Configure, price, quote apps, Use, Sales Customer Relationship Management]
solution_area: CRM and Industry
solution_area_id: SOLU001
---

# Populate display names and quote lines in Configuration Field Data Set objects

Set up custom objects and Apex triggers in Salesforce to populate the display names of ServiceNow CPQ fields and the quote lines in Configuration Field Data Set objects.

## Before you begin

The **Push Config Data to CPQ Salesforce Object** setting must be enabled in the Admin Settings. This setting starts creating Configuration Field Data Set objects in Salesforce.

\[Omitted image "cpq-admin-settings-push-config-data.png"\] Alt text: Admin settings

**Note:** The creation of these Configuration Field Data Sets occurs every time a configuration is saved from ServiceNow CPQ, even if the quote itself isn't saved. This can lead to a lot of data being created in your Salesforce org. If you don't have a use case for pulling every field used by the Blueprint into Salesforce, it's best to keep this setting disabled and rely on the Extended Information property in the BOM Data.

Role required: None

## About this task

As part of the ServiceNow CPQ Managed Package, the Configuration Field Data Set object in Salesforce returns the following after every save from the ServiceNow CPQ configurator: the Configuration ID of the configuration, every field variable name used by the blueprint, the value of that field, and the label of that value.

\[Omitted image "cpq-configuration-field-data-sets-1.png"\] Alt text: Field Data list

Your organization might need extra information about the configuration in ServiceNow CPQ for downstream processes, beyond the fields that the Managed Package creates. For instance, you might want to populate the display names of the ServiceNow CPQ fields, or jump to the Quote Line of the associated Configuration Field Data objects for an easy connection to the BOM.

\[Omitted image "cpq-configuration-field-data-sets-2.png"\] Alt text: Field data list

After you set up custom objects and Apex triggers in Salesforce, these fields populate automatically every time a configuration is saved.

## Procedure

1.  Create the LGK Label custom object to hold the field variable names and field label names.

    The LGK Label object is where you host the Field Variable Name and Field Label Name in Salesforce. The labels aren't imported automatically. You import them in a later step, and you update or reimport them periodically to reflect changes and additions to the Fields in CPQ Admin.

    1.  In Salesforce Setup, navigate to **Setup** &gt; **Object Manager**.

    2.  Create a custom object named LGK Label with the following attributes.

        -   **Record Name**: CPQ Label
        -   **Data Type**: Auto Number
        -   **Display Format**: LGKLB-\{0000\}
        -   **Allow Search**: Checked
        -   **Launch New Custom Tab Wizard after saving this custom object**: Checked
    3.  Leave the remaining values at their defaults and select **Save**.

    4.  On the New Custom Object Tab page, select any style in the **Tab Style** field.

    5.  Select **Next**, select **Next** again, and then select **Save**.

    6.  On LGK Label, select **Fields &amp; Relationships**, and then select **New**.

    7.  Create a field with the following attributes.

        -   **Data Type**: TextArea
        -   **Field Label**: label
        -   **Field Name**: label
    8.  Select **Next**, select **Next** again, and then select **Save**.

    9.  Select **New** and create a field with the following attributes.

        -   **Data Type**: TextArea
        -   **Field Label**: variablename
        -   **Field Name**: variablename
    10. Select **Next**, select **Next** again, and then select **Save**.

2.  Add a Display Name field and an Apex trigger to the Configuration Field Data object so that it populates display names.

    1.  In Object Manager, search for Configuration Field Data.

    2.  Select **Fields &amp; Relationships**, and then select **New**.

    3.  Create a field with the following attributes.

        -   **Data Type**: TextArea
        -   **Field Label**: Display name
        -   **Field Name**: Display\_Name
    4.  Select **Next**, select **Next** again, and then select **Save**.

    5.  Select **Triggers**, and then select **New**.

    6.  Paste the following code into the Apex code block.

        ```
        trigger UpdateConfigurationLabels on LGK__ConfigurationFieldData__c (before insert) {
        	// Step 1: Collect FieldKeys from records to be inserted
        	Set<String> fieldKeys = new Set<String>();
        	for(LGK__ConfigurationFieldData__c confData : Trigger.new) {
        		fieldKeys.add(confData.LGK__FieldKey__c);
        	}
        	
        	// Step 2: Query LGK_Label__c based on collected FieldKeys
        	Map<String, LGK_Label__c> labelMap = new Map<String, LGK_Label__c>();
        	for(LGK_Label__c label : [SELECT label__c, variablename__c FROM LGK_Label__c WHERE variablename__c IN :fieldKeys]) {
        		labelMap.put(label.variablename__c, label);
        	}
        	
        	// Step 3: Loop through records to be inserted and update Display_Name__c
        	for(LGK__ConfigurationFieldData__c confData : Trigger.new) {
        		LGK_Label__c matchedLabel = labelMap.get(confData.LGK__FieldKey__c);
        		if(matchedLabel != null) {
        			confData.Display_Name__c = matchedLabel.label__c;
        		} else if(confData.LGK__ValueLabel__c != null) {
        			confData.Display_Name__c = confData.LGK__ValueLabel__c;
        		}
        	}
        ```

    7.  Add the Display Name field to the Configuration Field Data Set layout.

    The framework is complete. The only remaining task is to import the field label names into the LGK Label objects.

3.  Import the field label names into the LGK Label objects by using one of the following methods.

    The method that works best depends on how you use ServiceNow CPQ Fields.

    -   **Manual ServiceNow CPQ label creation**

        Pros:

        -   Good if you have a low number of fields for which you need the display name
        -   Allows you to customize the field label names to be different than how they appear in the ServiceNow CPQ Admin and the Layout
        Con: Can be a tedious process for a large number of fields

    -   **Bulk import from exporting all ServiceNow CPQ fields**

        Pros:

        -   Good for a large number of fields
        -   Global fields used across Blueprints are labeled consistently in Salesforce
        Cons:

        -   Set field label names, partner fields, and system fields aren't imported by this method, so the display name defaults to the value of the field
        -   These fields can be manually added as LGK Label objects using the manual label creation method
    -   **Bulk import from exporting the Blueprint Layout**

        Pros:

        -   Good for a large number of fields
        -   Populates the display name in the layout for all fields, including set fields, system fields, and partner fields
        Cons:

        -   Only fields that are used in the layout populate the display name. Fields that are only associated with the Blueprint still create Configuration Field Data Set objects whose labels are null
        -   Fields that are used in multiple Blueprints only populate the display name field with the first field label imported this way
    -   Manual ServiceNow CPQ label creation:

        1.  Create a CPQ Label object from the LGK Labels tab.
        2.  In the **variablename** field, enter a value that exactly matches the ServiceNow CPQ variable name.
        3.  In the **label** field, enter any label you want.
    -   Bulk import from exporting all ServiceNow CPQ fields:

        1.  From the ServiceNow CPQ Admin Fields tab, select **Export**.
        2.  Open the CSV file and delete all data except columns B and C.
        3.  Rename the headers to label and variablename, and save the file.
        4.  In Salesforce, go to the LGK Label tab and select **Import**.
        5.  Select **LGK Labels**.
        6.  Select **Add new records**.
        7.  Select your saved CSV file.
        8.  Upload the file.
    -   Bulk import from exporting the Blueprint Layout:

        1.  From the ServiceNow CPQ Blueprint you want to use, go to your Layout and select **Export**.
        2.  Open the CSV file.
        3.  Filter column A by field.
        4.  Delete all data except columns A, D, and E.
        5.  Copy columns D and E to a new CSV file, renaming any field labels you want.
        6.  In Salesforce, go to the LGK Label tab and select **Import**.
        7.  Select **LGK Labels**.
        8.  Select **Add new records**.
        9.  Select your saved CSV file.
        10. Upload the file.
4.  Add a Quote Line field to the Configuration Field Data object and an Apex trigger to the Quote Line object so that the quote line populates.

    1.  In Salesforce Setup, navigate to **Setup** &gt; **Object Manager**.

    2.  Search for Configuration Field Data.

    3.  Select **Fields &amp; Relationships**, and then select **New**.

    4.  Create a field with the following attributes.

        -   **Data Type**: Lookup Relationship
        -   **Related to**: Quote Line
        -   **Field Label**: Quote Line
        -   **Field Name**: Quote\_Line
    5.  Select **Next**, select **Next** again, and then select **Save**.

    6.  In Object Manager, search for Quote Line.

    7.  Select **Triggers**, and then select **New**.

    8.  Paste the following code into the Apex code block.

        ```
        trigger PopulateConfigFieldData on SBQQ__QuoteLine__c (after insert, after update) {
        	// Step 1: Collect the Configuration Ids from the new Quote Lines
        	Set<String> configIds = new Set<String>();
        	Map<String, Id> quoteLineMap = new Map<String, Id>(); // Mapping Configuration UUID to Quote Line Id
        
        	for (SBQQ__QuoteLine__c ql : Trigger.new) {
        		if (String.isNotBlank(ql.LGK__ConfigurationId__c)) {
        			configIds.add(ql.LGK__ConfigurationId__c);
        			quoteLineMap.put(ql.LGK__ConfigurationId__c, ql.Id); // Storing Quote Line Id
        		}
        	}
        	
        	if (configIds.isEmpty()) {
        		return;
        	}
        	
        	// Step 2: Query the Configuration Field Data records
        	List<LGK__ConfigurationFieldData__c> confFieldsToUpdate = [SELECT Id,LGK__ConfigurationId__c FROM LGK__ConfigurationFieldData__c WHERE LGK__ConfigurationId__c IN:configIds];
        
        	// Step 3: Update the Field Data records
        	for (LGK__ConfigurationFieldData__c cf : confFieldsToUpdate) {
        		Id quoteLineId = quoteLineMap.get(cf.LGK__ConfigurationId__c);
        		if (quoteLineId != null) {
        			cf.Quote_Line__c = quoteLineId; // Assigning the Quote Line Id
        		}
        	}
        
        	update confFieldsToUpdate;
        ```

    9.  Add the Quote Line field to the Configuration Field Data Sets layout so that you can see it in the tab.


## Result

Display names populate in Configuration Field Data Set objects every time a configuration is saved. Every time a Quote is saved in Salesforce, the Quote Line of the Parent Configurable Product populates into the Configuration Field Data Set.

**Note:** Configuration Field Data Sets are created immediately after you select **Save** in the ServiceNow CPQ Configurator. When you enter the Quote Line Editor, the Quote Line field isn't populated because it hasn't been created or updated yet. The quote line appears in the field only after you save from the Editor.

## What to do next

To show a different display name for a field than the one you imported, edit the LGK Label object for that field. The new label populates the Configuration Field Data Sets after the update.

**Parent Topic:**[Use cases](https://raw.githubusercontent.com/ServiceNow/ServiceNowDocs/brazil/markdown/order-management/use-cases.md)

