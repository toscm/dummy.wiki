## Preconditions

none

## Required steps

* [[Root_User]]_i connects to [[Host_machine]]
* [[Root_User]]_i creates and/or configures [[Config_file]]
* [[Root_User]]_i starts [[R]]
* [[Root_User]]_i calls either `devtools::load_all()` or `library(imlui)` from [[R]] to load package `imlui`
* [[R]] calls function `.onLoad`, which initializes [[penv]]
* [[Root_User]]_i calls `serve_web_app()`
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

## Test scenarios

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
