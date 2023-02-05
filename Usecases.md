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

* [[Actors#Root-User-R]] connects to [[Actors#Host-Machine]]
* [[Actors#Root-User-R]] creates and/or configures [[Actors#Config-File]]
* [[Actors#Root-User-R]] starts [[Actors#R]]
* [[Actors#Root-User-R]] calls either `devtools::load_all()` or `library(imlui)` from [[Actors#R]] to load package `imlui`
* [[Actors#R]] calls function `.onLoad`, which initializes [[State#penv]]
* [[Actors#Root-User-R]] calls `serve_web_app()`
* [[Actors#R]] calls function `shiny::runApp(web_app())`
    * [[Actors#R]] stores content of [[Actors#Config-File]] in [[State#penv$imlui_config]]
    * [[Actors#R]] stores connection to [[Actors#Database]] in [[State#penv$db]]
    * [[Actors#R]] initializes session counter [[State#penv$sctr]]
    * [[Actors#R]] creates [[Actors#Socket]]
    * [[Actors#R]] starts [[Actors#HTTPUV]]
    * CONCURRENT:
      * [[Actors#R]] connects to [[Actors#Socket]] and starts listening for messages
      * [[Actors#HTTPUV]] creates [[Actors#Web-Socket]] and starts listening for messages
      * [[Actors#HTTPUV]] connects to the [[Actors#Socket]] and starts listening for messages

At this point both, [[Actors#R]] and [[Actors#HTTPUV]] remain in an endless loop until an event occurs, e.g., a [[Actors#Browser-B]] connects to [[Actors#Web-Socket]] and pushes a message to [[Actors#Web-Socket]].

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

* [[Actors#User-U]] enters the IP address or the domain name of the imlui website in the address bar of [[Actors#Browser-B]]
* [[Actors#Browser-B]] sends HTTP GET request `web_app_html=?` to [[Actors#HTTPUV]]
* [[Actors#HTTPUV]] pushes message `ui=?` into [[Actors#Web-Socket]]
* CONCURRENT 1
  * [[Actors#HTTPUV]] creates __WEB_SOCKET__
* CONCURRENT 2
  * [[Actors#R]] pops message `ui=?` from [[Actors#Web-Socket]] (`runApp`)
  * [[Actors#R]] executes function `ui <- web_app_ui()` (`runApp`)
  * [[Actors#R]] pushes the result `ui` back onto [[Actors#Web-Socket]] (`runApp`)
* CONCURRENT 1
  * [[Actors#HTTPUV]] pops result `ui` from [[Actors#Web-Socket]] and sends back the HTML code of the web app `web_app_html = ui` to the browser
  * [[Actors#Browser-B]] renders `web_app_html` (which looks currently empty, because it only contains some javascript code)
  * [[Actors#Browser-B]] executes the javascript code from `web_app_html` , e.g. `shiny.js`, which causes the browser to establish a connection with __WEB_SOCKET__
* CONCURRENT 2
  * [[Actors#R]] establishes a connection with __WEB_SOCKET__ (`runApp`)
  * [[Actors#R]] inits objects `input`, `output` and `session` (`runApp`)
  * [[Actors#R]] executes function `server(input, output, session)` (`runApp`)
  * [[Actors#R]] creates session specific environment `ses` (`server`)
  * [[Actors#R]] reads objects `db` and `sctr` from `penv` and increments `penv$sctr` by one (`server`)
  * [[Actors#R]] initializes the following vars inside `ses`: `input`, `output`, `session`, `db`, `browser`, `const`, `rv`, `r`, `hndl` (`server`)

## Load Landing page

### Preconditions <!-- omit in toc -->

* App is started (as described in usecase [[#Start the web app]]).
* A user connected to the web app, as described in usecase [[#Connect to Web App]].

### Required Steps <!-- omit in toc -->

* CONCURRENT 1
  * [[Actors#Browser-B]] pushes value of cookie `login_jscookie` onto __WEB_SOCKET__, i.e. `input$login_jscookie <- <value>`
  * [[Actors#R]] checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_login_cookie(ses)` because value `input$login_jscookie` has changed (`runApp`)
  * [[Actors#R]] checks if the session ID `sid = input$login_jscookie` exists in table `user_session_mapping` (`hndl_sc_login_cookie`)
  * ALTERNATIVE 1: `sid` exists
    * [[Actors#R]] executes `uid <- db$get_uid_of_sid(sid)` to get the user ID corresponding to `sid` from [Database](#database) (`hndl_sc_login_cookie`)
    * [[Actors#R]] executes `js$setcookie(session$token)` to update the session id stored in cookie `login_jscookie` of [[Actors#Browser-B]] (`hndl_sc_login_cookie`)
    * [[Actors#R]] executes `db$insert_cookie(uid, session$token)` to update session id stored in [Database](#database) (incl. expiry date) (`hndl_sc_login_cookie`)
    * [[Actors#R]] executes `ses$rv$user$id` to update the user ID in the current session environment (`hndl_sc_login_cookie`)
  * ALTERNATIVE 2: `sid` does not exist
    * [[Actors#R]] executes `js$rmcookie()` to remove the invalid browser cookie (`hndl_sc_login_cookie`)
  * [[Actors#R]] sets `rv$login_checked$cookie` to TRUE (`hndl_sc_login_cookie`)
* CONCURRENT 2
  * [[Actors#R]] executes all startup handlers, initialized during `init_hndl_su`, i.e. `hndl_oauth(ses)` (`runApp`)
  * [[Actors#R]] executes `hndl_oauth_github(ses)` to check if user comes back from github [OAuth2.0 Flow](#login-via-oauth20) (`hndl_oauth`)
  * [[Actors#R]] executes `hndl_oauth_auth_spang_lab(ses)` to check if user comes back from auth.spang-lab OAuth2.0 Flow (`hndl_oauth`)
  * [[Actors#R]] executes `rv$login_checked$auth_spang_lab <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
  * [[Actors#R]] executes `hndl_oauth_google(ses)` to check if user comes back from google OAuth2.0 Flow (`hndl_oauth`)
  * [[Actors#R]] executes `rv$login_checked$google <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
  * [[Actors#R]] executes `hndl_oauth_gitlab(ses)` to check if user comes back from gitlab OAuth2.0 Flow (`hndl_oauth`)
  * [[Actors#R]] executes `rv$login_checked$gitlab <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
  * [[Actors#R]] executes `hndl_oauth_gitlab_spang_lab(ses)` to check if user comes back from gitlab.spang-lab OAuth2.0 Flow (`hndl_oauth`)
  * [[Actors#R]] executes `rv$login_checked$gitlab_spang_lab <- TRUE` to mark that OAuth2.0 route as checked (`hndl_oauth`)
* [[Actors#R]] checks dependencies of `hndl`, `r` and `output` and executes function `hndl_sc_auth_completed(ses)` because all entries of `rv$login_checked` are TRUE (`runApp`)
* [[Actors#R]] fills `rv$user` with user information from [Database](#database) based on `ses$rv$user$id` (`hndl_sc_auth_completed`)
* [[Actors#R]] executes `insertUI` to display the actual Landing Page (`hndl_sc_auth_completed`)

**🛠️TODO**

## Login via UID and PW

### Preconditions <!-- omit in toc -->

* App is started (as described in usecase [Start the web app](#start-the-web-app)).
* A user connected to the web app, as described in usecase [Connect to Web App](#connect-to-web-app)
* Landing Page has loaded

## Login via UID and PW

**🛠️TODO**

## Login via OAuth2.0

**🛠️TODO**

## Visualize Datasets

**🛠️TODO**

## Upload new Data

**🛠️TODO**

## Configure User Settings

**🛠️TODO**

## Configure App Settings

**🛠️TODO**

## Logout

**🛠️TODO**
