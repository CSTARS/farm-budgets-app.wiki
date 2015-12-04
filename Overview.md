Welcome to the farm-budgets-app!

# Budget Overview

Budgets have three things
 - Metadata, includes:
  - location
  - authority
  - budget name
  - farm name
  - farm size
 - Operations
 - Material List

Operations contain a list of materials as well as a schedule.  The budget is calculated by (totaling all materials in a operation) X (number of times the operation is scheduled).  Then summing all of the operations.  Operations are unique to a budget, so they cannot be shared from one budget to another.  However, you can create a reference budget which will use all of the same operations as the reference (parent) budget, but allows you to change the materials.  Reference budgets are good for creating the same budget in different locations.

The materials list is, as it says, is a list of materials.  Operations define their require material by name.  The budget then looks for a material in the materials list with this same name.  This soft linking allows for the swapping and sharing of materials between budgets.   Materials can be simple, having a price and units or complex, having a list of other materials.

# Materials

Materials always have the following three things:
 - name
 - authority
 - location

And while budgets have a list of materials they are using, materials are not tied to a budget.  So when a user creates a new material for a budget, any other budget, owned by any other authority can use that material.  When creating a new budget you should always look to import an existing material first if one meets your needs and you trust the authority, to avoid duplication.

Complex materials are a list of other required materials.  Complex materials can have other complex materials in their required materials list.  When you add a material to a complex materials list, you need to include the amount of the required material needed to perform the complex material.  Example: If the complex material is a tractor and is defined pre acre and has a required material labor which is defined per hour, you need to define how many hours of labor you need per acre of tractor'in.

# Authorities

All budgets and materials have authorities.  These authorities are shown throughout the application so a user knows who's backing the data being represented in a budget.  You must be a member of an authority to change any budget or material owned by that authority. Basic access control.  However a budget can use any number of other authorities materials.  A list of what authorities are being used at what locations is provided on the overview page of a budget.  Each operation lists it's material authorities as well.

If you do not belong to an authority, you can always set yourself (your username) as the authority.  You will always see your username in the dropdown list of available authorities.  You can clone any budget you don't have access to if you wish to make changes.

## Becoming a Member

To become a member of an authority, you must be added by someone already in the authority.  So ping a member and let them know to add you.

# Locations

Every budget and material has a list of locations.  This will look something like: 'California', 'Davis', '95616'.  The user is free to provide any location information they wish.  These location parts can be used to help people understand where the data is for.  Let's say you need labor for Davis CA, but don't have any data for Davis, you may search and see there is a labor material provided for 'California' by a different authority.  You can then use this labor and update later, when more accurate data is available.

The list of authorities for the budget and a budgets operations is always broken down by location.  So you can always see who is backing the data and where the data is for.

# Units

All units need to be specified in [THE UNIFIED CODE FOR UNITS OF MEASURE](http://unitsofmeasure.org) or UCUM.  A complete list of unit formats and descriptions can be found [here](http://unitsofmeasure.org/ucum.html).

# Sources

All materials allow you to provide source information.  Please do!  Links, descriptions, anything.  Let people know where the data came from!  The source information can use [markdown formatting](https://help.github.com/articles/markdown-basics/).

# Login

Currently a Google account is required to login to the farm budgets app.  If you don't have an farm budgets account associated with your Google account, you will be redirect to the account creation page on login.  Here you will create a farm budgets username.  Once you have a username you will be allowed to login to the farm budgets application.

# Saving Information

By default, all information is saved locally to your browser.  Material changes will always try to save back to the server when you click 'save' in the material editor window.  Budgets changes, changing budget metadata or operations, do not automatically save back to the server.  You will see a button at the top to save the budget updates back to the server.  There will be a notification in the bottom right of the screen as well.

When you have unsaved changes to a budget, the save button has a small down arrow to the right of it.  This arrow has more options including
 - Save
 - Save As New Budget
 - Discard all changes

# Reporting Bugs/Issues

Please report all bugs here: https://github.com/CSTARS/farm-budgets-app/issues