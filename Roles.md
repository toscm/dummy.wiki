Roles define the capabilities and properties of [[Actors|Actors]]. Each role used by IMLUI is described using the following attributes:

- __Title__: a short sentence, describing the role
- __Description__: at least one sentence, describing the role in more detail
- __Classes__: a comma separated list of single words, denoting the classes of the objects that are used in the program code to represent / interact-with that Actor. If an Actor is modeled / represented through multiple objects with different classes, *classes* is a list. If an Actor is not modeled / represented in the code at all, *classes* is omitted.
- __Number__: a mathematical expression describing the amount of actors possessing the role. The expression can consist and integers and variables representing integers. Variables have the format `#<role>` where `<role>` can be any other existing role.

**Example:** assuming the role *User* has the following properties

* __Title__: App user
* __Description__: A person who wants to user the app
* __Classes__: `reactiveValues`
* __Number__: *#User* = *#New_User* + *#Known_User* + *#Admin_User*

Then this should be interpreted as:

* Each actor with role *User* is a *App user*, i.e., *A person who wants to use the app*
* Each *Users* is represented in code through objects of class `reactiveValues`
* The amount of actors with role *User* is *#User*. This equals *#New_User* + *#Known_User* + *#Admin_User*.

See below subsection for a list roles used in IMLUI.



