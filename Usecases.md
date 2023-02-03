## Table of Contents <!-- omit in toc -->

- [Start the web app](#start-the-web-app)
- [Connect to Web App](#connect-to-web-app)
  - [Load Landing page](#load-landing-page)
  - [Login via UID and PW](#login-via-uid-and-pw)
- [Login via UID and PW](#login-via-uid-and-pw-1)
- [Login via OAuth2.0](#login-via-oauth20)
- [Visualize Datasets](#visualize-datasets)
- [Upload new Data](#upload-new-data)
- [Configure User Settings](#configure-user-settings)
- [Configure App Settings](#configure-app-settings)
- [Logout](#logout)

## Start the web app

### Preconditions <!-- omit in toc -->

none

### Required steps <!-- omit in toc -->

* [Root_User] connects to [[Host_machine]]
* [Root_User] creates and/or configures [[Config_file]]
* [Root_User] starts [[R]]
* [Root_User] calls either `devtools::load_all()` or `library(imlui)` from [[R]] to load package `imlui`
* [[R]] calls function `.onLoad`, which initializes [[penv]]
* [Root_User] calls `serve_web_app()`
* [[R]] calls function `shiny::runApp(web_app())`
    * [[R]] stores content of [[Config_file]] in [[penv#config_file]]
    * [[R]] stores connection to [[Database]] in [[penv#db]]
    * [[R]] initializes session counter [[penv#sctr]]
    * [[R]] creates [[SOCKET]]
    * [[R]] starts [[HTTPUV]]
    * CONCURRENT:
      * [[R]] connects to [[SOCKET]] and starts listening for messages
      * [[HTTPUV]] creates [[WEB_SOCKET]] and starts listening for messages
      * [[HTTPUV]] connects to the [[SOCKET]] and starts listening for messages

At this point both, [[R]] and [[HTTPUV]] remain in an endless loop until an event occurs, e.g., a [[BROWSER]] connects to [[WEB_SOCKET]] and pushes a message to [[WEB_SOCKET]].

### Test scenarios <!-- omit in toc -->

Try every combination of A and B, where

* A is one of:
  * Correct existing config file
  * Faulty existing config file
  * Missing config file
* B is one of:
  * correctly pre-filled database
  * faulty pre-filled database
  * empty database
  * missing database

## Connect to Web App

### Preconditions <!-- omit in toc -->

* App is started (as described in usecase [[#Start the web app]])

### Required steps <!-- omit in toc -->

* __USER(i)__ enters the IP adress or the domain name of the imlui website in the adress bar of __BROWSER(i)__
* __BROWSER(i)__ sends HTTP GET request `web_app_html=?` to __HTTPUV__
* __HTTPUV__ pushes message `ui=?` into __SOCKET__
* CONCURRENT 1
  * __HTTPUV__ creates __WEB_SOCKET__
* CONCURRENT 2
  * __R/runApp__ pops message `ui=?` from __SOCKET__
  * __R/runApp__ executes function `ui <- web_app_ui()`
  * __R/runApp__ pushes the result `ui` back onto __SOCKET__
* CONCURRENT 1
  * __HTTPUV__ pops result `ui` from __SOCKET__ and sends back the HTML code of the web app `web_app_html = ui` to the browser
  * __BROWSER(i)__ renders `web_app_html` (which looks currently empty, because it only contains some javascript code)
  * __BROWSER(i)__ executes the javascript code from `web_app_html` , e.g. `shiny.js`, which causes the browser to establish a connection with __WEB_SOCKET__
* CONCURRENT 2
  * __R/runApp__ establishes a connection with __WEB_SOCKET__
  * __R/runApp__ inits objects `input`, `output` and `session`
  * __R/runApp__ executes function `server(input, output, session)`
  * __R/server__ creates session specific environment `ses`
  * __R/server__ reads objects `db` and `sctr` from `penv` and increments `penv$sctr` by one
  * __R/server__ initializes the following vars inside `ses`: `input`, `output`, `session`, `db`, `browser`, `const`, `rv`, `r`, `hndl`

### Load Landing page

* PRECONDITIONS:
  * App is started (as described in usecase [Start the web app](#start-the-web-app)).
  * A user connected to the web app, as described in usecase [Connect to Web App](#connect-to-web-app)
* REQUIRED STEPS:
  * CONCURRENT 1
    * __BROWSER(i)__ pushes value of cookie `login_jscookie` onto __WEB_SOCKET__, i.e. `input$login_jscookie <- <value>`
    * __R/runApp__ checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_login_cookie(ses)` because value `input$login_jscookie` has changed
    * __R/hndl_sc_login_cookie__ checks if the session ID `sid = input$login_jscookie` exists in table `user_session_mapping`
    * ALTERNATIVE 1: `sid` exists
      * __R/hndl_sc_login_cookie__ executes `uid <- db$get_uid_of_sid(sid)` to get the user ID corresponding to `sid` from [Database](#database)
      * __R/hndl_sc_login_cookie__ executes `js$setcookie(session$token)` to update the session id stored in cookie `login_jscookie` of __BROWSER(i)__
      * __R/hndl_sc_login_cookie__ executes `db$insert_cookie(uid, session$token)` to update session id stored in [Database](#database) (incl. expiry date)
      * __R/hndl_sc_login_cookie__ executes `ses$rv$user$id` to update the user ID in the current session environment
    * ALTERNATIVE 2: `sid` does not exist
      * __R/hndl_sc_login_cookie__ executes `js$rmcookie()` to remove the invalid browser cookie
    * __R/hndl_sc_login_cookie__ sets `rv$login_checked$cookie` to TRUE
  * CONCURRENT 2
    * __R/runApp__ executes all startup handlers, initalized during `init_hndl_su`, i.e. `hndl_oauth(ses)`
    * __R/hndl_oauth__ executes `hndl_oauth_github(ses)` to check if user comes back from github [OAuth2.0 Flow](#login-via-oauth20)
    * __R/hndl_oauth__ executes `hndl_oauth_auth_spang_lab(ses)` to check if user comes back from auth.spang-lab OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$auth_spang_lab <- TRUE` to mark that OAuth2.0 route as checked
    * __R/hndl_oauth__ executes `hndl_oauth_google(ses)` to check if user comes back from google OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$google <- TRUE` to mark that OAuth2.0 route as checked
    * __R/hndl_oauth__ executes `hndl_oauth_gitlab(ses)` to check if user comes back from gitlab OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$gitlab <- TRUE` to mark that OAuth2.0 route as checked
    * __R/hndl_oauth__ executes `hndl_oauth_gitlab_spang_lab(ses)` to check if user comes back from gitlab.spang-lab OAuth2.0 Flow
    * __R/hndl_oauth__ executes `rv$login_checked$gitlab_spang_lab <- TRUE` to mark that OAuth2.0 route as checked
  * __R/runApp__ checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_auth_completed(ses)` because all entries of `rv$login_checked` are TRUE
  * __R/hndl_sc_auth_completed__ fills `rv$user` with user information from [Database](#database) based on `ses$rv$user$id`
  * __R/hndl_sc_auth_completed__ executes `insertUI` to display the actual Landing Page
  * PLANNED
    * __R/hndl_sc_auth_completed__ inits `rv$datasets` with dataset information from [Database](#database) to which __USER(i)__ has access to
    * __R/hndl_sc_auth_completed__ inits `rv$models` with model information from [Database](#database) to which __USER(i)__ has access to

TODO

### Login via UID and PW

* PRECONDITIONS:
  * App is started (as described in usecase [Start the web app](#start-the-web-app)).
  * A user connected to the web app, as described in usecase [Connect to Web App](#connect-to-web-app)
  * Landing Page has loaded
* REQUIRED STEPS:

## Login via UID and PW

TODO

## Login via OAuth2.0

TODO

## Visualize Datasets

TODO

## Upload new Data

TODO

## Configure User Settings

TODO

## Configure App Settings

TODO

## Logout

TODO


<!-- Roles -->
[User]: Roles#user
[New_User]: Roles#new_user
[Known_User]: Roles#known_user
[Admin_User]: Roles#admin_user
[Root_User]: Roles#root_user
[Browser]: Roles#browser
[Host_machine]: Roles#host_machine
[Config_File]: Roles#config_file
[R]: Roles#r
[HTTPUV]: Roles#httpuv
[Socket]: Roles#socket
[Web_Socket]: Roles#web_socket
[Database]: Roles#database
