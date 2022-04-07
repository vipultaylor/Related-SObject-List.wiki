Welcome to the Related-SObject-List wiki!

For the purposes of this document, we will use the following terms
* **Child Object** - This refers to the SObject whose records you are trying to display using this component
* **Parent Object** - This refers to the SObject on whose lightning record page you are trying to display this component and who is related to the _Child SObject_ using either Lookup or Master-Detail relationship

## Permissions
You can assign the permission set `SObjectList Component Access` to the appropriate users / permission set groups to ensure the component can be accessed

## Creating a new Component

For creating a new component, select the `SObject Related List` Component from the component pane. Please note that the component only works with _lightning__RecordPage_ at the moment

![New Component](https://github.com/vipultaylor/Related-SObject-List/blob/master/images/new-component.png)

## Setting Component Properties
The following options are available for setting up the component

#### Title
The title which is used for the related list component. You can use Custom Labels in the format `{!$Label._customLabelName_}`

#### Icon Name
The icon that is used with the title of the component instance. You can use any icons from [SLDS Icons](https://www.lightningdesignsystem.com/icons/) in the format `standard:app`

#### SObject Name
The API Name of the Child SObject for which the records will be displayed. For example, if you want to display a list of Projects on the Account Record Page, you will use the SObject Name as `Project__c` (assuming Project is a custom object that has a lookup/master-detail field to the Account object)

#### Record Types
Comma separated list of recordtypes that will be used to filter the records for the Child SObject you want the component to display. The component supports inactive recordtypes as well for display (for any historical records that may have been created using previously active recordtypes)

If you want to display All Recordtypes, you can use the keyword `ALL_RECORDTYPES`

The recordtypes selected in this list are also used when the user clicks the New button on the component. Only the mentioned recordtypes are included in the modal for the user to select while creating a new record for the Child SObject.

![Select Recordtype](https://github.com/vipultaylor/Related-SObject-List/blob/master/images/select-recordtype.png)

#### Field Set for SObject
The Fieldset API name associated with the Child SObject that will be used to display the columns in the table for this component.

Please note that the component respects field level permissions and if the current user does not have access to certain fields in the field set, these fields will not be displayed.

#### Relationship Field Names
Comma separated field names on the Child SObject which refer to the relationship with the Parent SObject. For example - if there are two fields on the Project__c object which are related to the Account object, let's say _Customer_Account__c_ and _Partner_Account__c_. You can use the value `Customer_Account__c,Partner_Account__c` for this field to ensure that any Projects that are associated with the "parent" Account using any of the two relationships will be included in the list.

#### Additional Query Condition
You can provide any additional query condition for filtering the records. For example `Status__c <> 'Closed'`

Please note that you need to provide any text literals in single quotes

#### Record Limit
How many Child SObject records should be displayed by default. _Max value: 10_

#### Sorting Statement
How the records should be sorted. For example `End_Date__c DESC, Start_Date__c ASC`

#### Show New Button?
Whether the new button should be displayed or not.

Please note that the component respects the object level permissions. And if the current user does not have create permission to the Child SObject, the new button will not be displayed despite this setting

#### Primary Relationship Field Name
When creating a new Child SObject record using the New button on this component, you can populate the Parent SObject recorded by providing the fieldname in this setting. For example, use the value `Customer_Account__c` if you want the Customer Account to be pre-populated when clicking the New button

#### Z-Index
To ensure the custom popovers for record link hovers work correctly, ensure that the z-index value is set. If you have multiple components of this type on the page, ensure that the z-index value is progressively decreasing. For example - for the first component set the value at 100, for the second - set it at 99 and so on