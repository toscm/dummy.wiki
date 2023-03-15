In this manual, the word *actor* will be used in the following sense: an actor can be anything that is relevant for the program flow, e.g. a person, a file, a database or a process. Every actor has a [role](#roles), which defines its capabilities and properties.

# Roles

Roles define the capabilities and properties of [[Actors]]. If a role is embodied by multiple actors, the corresponding actor names will be `<role>_<ID>`. If a role is embodied by a single actor only, actor-name and role-name will be equal. This scheme makes it easy to infer the role of any actor directly from its name.

# Example: roles with multiple actors

There might be multiple actors with role `Admin-User`. In this case the actors will have names like as `Admin-User-X` and `Admin-User-Y`.

# Example: roles with a single actor

There is only actor with role `Host-Machine`, i.e. the corresponding actors' name is also `Host-Machine`.

# Description of role attributes

Each role used by IMLUI is described in the following subsections using the attributes:

- __Title__: a short sentence, describing the role
- __Description__: at least one sentence, describing the role in more detail
- __Classes__: a comma separated list of single words, denoting the classes of the objects that are used in the program code to represent / interact-with that Actor. If an Actor is modeled / represented through multiple objects with different classes, *classes* is a list. If an Actor is not modeled / represented in the code at all, *classes* is omitted.
- __Number__: a mathematical expression describing the amount of actors possessing the role. The expression can consist of integers and variables representing integers. Variables have the format `#<role>` where `<role>` can be any other existing role.

# Example: attributes

Assuming the role *User* has the following properties

* __Title__: App user
* __Description__: A person who wants to user the app
* __Classes__: `reactiveValues`
* __Number__: *#User* = *#New-User* + *#Known-User* + *#Admin-User*

Then this should be interpreted as:

* Each actor with role *User* is a *App user*, i.e., *A person who wants to use the app*
* Each *Users* is represented in code through objects of class `reactiveValues`
* The amount of actors with role *User* is *#User*. This equals *#New-User* + *#Known-User* + *#Admin-User*.
