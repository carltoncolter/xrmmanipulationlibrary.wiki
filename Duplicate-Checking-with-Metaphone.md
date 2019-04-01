## Duplicate Checking with Metaphone
### Modifying the Account Entity
1. Click Settings in the left navigation
1. Click Customization, then Customize Entities
1. Double-click Account
1. Click Attributes on the left navigation
1. Click New
1. Add a new attribute to the account called Metaphone.  It does not need to be searchable.
1. ![Metaphone Attribute](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_AccountAttribute.png?raw=true)
1. Click Save and Close
1. Click Save, then Click Actions, Publish

### Creating the Metaphone Workflow
1. Create a new workflow called Account Metaphone Codification
![Metaphone Workflow](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_Workflow.png?raw=true)
1. Check the box for Record attributes change
1. Click Select, Check the box for the Account Name, and click Ok
1. Add the Codify (Metaphone) Workflow Step and configure it as follows:
![Metaphone Account Parameters](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_AccountParams.png?raw=true)
1. Add an Account Update Step, and put the Codify Result into the Metaphone Field (which should be on the Additional Fields Tab)
1. Save and Publish the Workflow

### Configuring Duplication Checking
1. Click Settings in the left navigation
1. Click Data Management, then Duplication Detection Rules
1. Click New
1. Setup a Duplicate Check like the following:

![Metaphone Duplicate Check](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_DuplicateCheck.png?raw=true)

 
