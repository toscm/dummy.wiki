## Table of Contents <!-- omit in toc -->

- [Overview](#overview)
- [Example](#example)
- [Roles used by IMLUI](#roles-used-by-imlui)
  - [User](#user)
  - [New-User](#new-user)
  - [Known-User](#known-user)
  - [Admin-User](#admin-user)
  - [Root-User](#root-user)
  - [Browser](#browser)
  - [Host-Machine](#host-machine)
  - [Config-File](#config-file)
  - [R](#r)
  - [HTTPUV](#httpuv)
  - [Socket](#socket)
  - [Web-Socket](#web-socket)
  - [Database](#database)

## Overview

Roles define the capabilities and properties of [[Actors]]. Each role used by IMLUI is described using the following attributes:

- __Title__: a short sentence, describing the role
- __Description__: at least one sentence, describing the role in more detail
- __Classes__: a comma separated list of single words, denoting the classes of the objects that are used in the program code to represent / interact-with that Actor. If an Actor is modeled / represented through multiple objects with different classes, *classes* is a list. If an Actor is not modeled / represented in the code at all, *classes* is omitted.
- __Number__: a mathematical expression describing the amount of actors possessing the role. The expression can consist and integers and variables representing integers. Variables have the format `#<role>` where `<role>` can be any other existing role.

## Example

Assuming the role *User* has the following properties

* __Title__: App user
* __Description__: A person who wants to user the app
* __Classes__: `reactiveValues`
* __Number__: *#User* = *#New-User* + *#Known-User* + *#Admin-User*

Then this should be interpreted as:

* Each actor with role *User* is a *App user*, i.e., *A person who wants to use the app*
* Each *Users* is represented in code through objects of class `reactiveValues`
* The amount of actors with role *User* is *#User*. This equals *#New-User* + *#Known-User* + *#Admin-User*.

## Roles used by IMLUI

### User

* __Title__: App user
* __Description__: A person who wants to user the app
* __Classes__: `reactiveValues`
* __Number__: #[[#User]] = #[[#New-User]] + #[[#Known-User]] + #[[#Admin-User]]

### New-User

1. Title: New/unknown [app user](#user).
2. Description: A User without a corresponding entry in [Database](#database)
3. Classes: `reactiveValues`
4. Number: `#New-User`

### Known-User

1. Title: Known [app user](#user) without admin rights
2. Description: A User with a corresponding entry in [Database](#database) who does not belong to group admin
3. Classes: `reactiveValues`
4. Number: `#Known-User`

### Admin-User

1. Title: Known [app user](#user) with admin rights
2. Description: A User with a corresponding entry in [Database](#database) who belongs to group admin
3. Classes: `reactiveValues`
4. Number: `#Admin-User`

### Root-User

1. Title: Local root user
2. Description: A person with root access to [[#Host-Machine]]
3. Classes: -
4. Number: `#Root-User`

### Browser

1. Title: Browser
2. Description: Each BROWSER instance can be mapped to exactly one instance of User. In words: "Browser(i) is used by User(i)".
3. Classes: -
4. Number: `#Browser`

### Host-Machine

1. Title: Host machine
2. Description: Machine where the imlui app is started
3. Classes: -
4. Number: 1

### Config-File

* __Title__: Config file
* __Description__: IMLUI's config file. Must be located on [[#Host-Machine]], e.g. at `~/.config/imlui/imlui_config.yml`. For details see section [[Configuration#IMLUI_CONFIG_FILE]].
* __Classes__: `list`
* __Number__: 1

### R

- __Title__: Main R Process
- __Description__: The main R Process
- __Classes__: -
- __Number__: 1

### HTTPUV

- __Title__: HTTPUV Webserver process
- __Description__: The HTTPUV Webserver process started by [[R]]. Starting and stopping of HTTPUV is handled internally be shiny. For more details about HTTPUV see [github.com/rstudio/httpuv](https://github.com/rstudio/httpuv).
- __Classes__: -
- __Number__: 1

### Socket

- __Title__: Unix Domain Socket
- __Description__: The Unix domain socket used for communication between the main [[R]] and [[#HTTPUV]]. Creation and deletion of this socket is handled internally be shiny.
- __Classes__: -
- __Number__: 1

### Web-Socket

- __Title__: Web socket
- __Description__: The web socket used for communication between [[#HTTPUV]] and [[Browser]]. Creation and deletion of this web socket is handled internally be [[#HTTPUV]].
- __Classes__: -
- __Number__: #[[Web-Socket]] =  #[[Browser]]

### Database

- __Title__: Database
- __Description__: The Database used by imlui. Specified in [[Config_file]].
- __Classes__: `DB`
- __Number__: 1

