## Duplicate Checking with Metaphone
### Modifying the Account Entity
# Click Settings in the left navigation
# Click Customization, then Customize Entities
# Double-click Account
# Click Attributes on the left navigation
# Click New
# Add a new attribute to the account called Metaphone.  It does not need to be searchable.
# ![Metaphone Attribute](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_AccountAttribute.png?raw=true)
# Click Save and Close
# Click Save, then Click Actions, Publish

### Creating the Metaphone Workflow
# Create a new workflow called Account Metaphone Codification
# ![Metaphone Workflow](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_Workflow.png?raw=true)
# Check the box for Record attributes change
# Click Select, Check the box for the Account Name, and click Ok
# Add the Codify (Metaphone) Workflow Step and configure it as follows:
# ![Metaphone Account Parameters](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_AccountParams.png?raw=true)
# Add an Account Update Step, and put the Codify Result into the Metaphone Field (which should be on the Additional Fields Tab)
# Save and Publish the Workflow

### Configuring Duplication Checking
# Click Settings in the left navigation
# Click Data Management, then Duplication Detection Rules
# Click New
# Setup a Duplicate Check like the following:
# ![Metaphone Duplicate Check](https://github.com/carltoncolter/xrmmanipulationlibrary/blob/master/wiki/Duplicate%20Checking%20with%20Metaphone_Metaphone_DuplicateCheck.png?raw=true)

 
